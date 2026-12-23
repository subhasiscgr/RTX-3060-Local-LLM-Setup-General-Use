# Cold prefill, resident experts, and the context-window trap

Recorded 2026-11-30. Machine: i5-11400, 46 GiB RAM, RTX 3060 12 GB (compute capability 8.6),
CachyOS, a dedicated 250 GB NVMe at `/mnt/llm`. This file collects the measurements that made
the context-window decision; [`llmsetup-current.md`](llmsetup-current.md) stays the
implementation manifest and [`qwen27b.md`](qwen27b.md) keeps only the 27B artifact/quality notes.

## 1. The rule this file records

**Engine-level optimisation does not change the cold-prefill math.** A cold prompt has to be
read in chunks; each chunk touches every expert of every layer. The bytes moved are

```
prompt tokens × layers × experts touched per token × bytes per expert that miss VRAM
```

A faster kernel changes how quickly those bytes are consumed, not how many there are. The
only levers that change the math are:

1. **resident experts** — a cache hit stays on the GPU; a miss crosses PCIe;
2. **bytes per expert** — a smaller quant reduces both the resident footprint and the bytes of
   every miss;
3. **context window** — KV is VRAM-resident on the MoE engine, so every GiB given to KV is a GiB
   taken from the expert cache. This is why "max context" is not automatically good.

Consequently: prefer a smaller expert quant and a moderate context over a large context with a
cold expert cache. A context number achieved by spilling or evicting KV is not a win — the
evidence below is explicit on that point.

The trap has **two sides**, and both are measured on the same M4 base / 16 GB host: a window
large enough to avoid compaction puts every turn's prompt on the prefill wall (89.6 s of a 98 s
turn = 91%, §5), and a window small enough to fit puts the session on the compaction wall (878 s
of 3,471 s = 25.3% in six auto-compaction passes at `CTX=32768`, §5). Shrinking the context moves
the wall; it does not remove it.

## 2. Decision

- **Keep Qwen3.8-Flash-Next (qfn, ~125B Gyro-M TQ2_0) at 131,072 context** as the main agent
  model. It already runs on this system, has native 128K context, and its 10/512 active-expert
  shape makes the context affordable.
- **Keep Gemma-4-12B QAT Q4_0** as the unique case that fits in VRAM and therefore gives the
  best prefill (53–57 tok/s at 131,072 context).
- **Remove Qwen3.6-35B-A3B and Inkling-2-Mini.** Neither buys a context advantage here; both
  spend their VRAM on KV/expert overflow and are slower on cold prompts.
- Qwen3.8-27B and the llamAmpere experiment were tests, not installations.

## 3. Qwen3.6-35B-A3B (installed UD-Q4_K_M, to be removed)

### What the system actually measured

| Item | Value | Source |
|---|---|---|
| weights | `Qwen3.6-35B-A3B-UD-Q4_K_M.gguf`, 22,663,387,424 B = 21.11 GiB, MTP in GGUF | local file / HF MTP repo |
| context | 262,144; `--kv q8_0 --kv-whole`; `--vram-reserve-mib 512` | `strata-qwen36-ud-q4_k_m.json` |
| KV geometry | 544 B per row (11 full-attention layers × 2 KV heads × 256-d) ≈ **12.7 KB/token**, ~3.2 GiB at 262K | engine log: `q8_0 KV cache: 544 bytes a row` |
| expert residency | 3,005–3,122 of 10,496 in VRAM (5.3–5.54 GiB); 7,491 outside in 13.5 GiB pinned RAM | engine load banner |
| bytes per resident expert | ~1.8 MiB | 5.3 GiB / 3,005 experts |

### Context versus resident experts (historical measurement)

| context | KV | KV VRAM | experts in VRAM |
|---:|---|---:|---:|
| 131,072 | `q8_0` | 1.46 GiB | 3,788 (36%) |
| 262,144 | `q8_0` | 2.92 GiB | **2,966 (28%)**, 5.3 GiB |
| 262,144 | fp16 | 5.50 GiB | 1,519 (14%) |

Doubling context from 128K to 256K cost ~1.46 GiB of KV and **822 resident experts**. Moving
from `q8_0` to fp16 KV at 256K cost another ~2.6 GiB and **1,447 residents**. Neither change
made the model faster; both made cold prefill depend more on PCIe. This is the reason the
reference context in `llmsetup-current.md` is now **131,072 (128K)**.

### k8v4: useful, but only a ~0.7 GiB lever

The ChezRD fork (`~/chezrd.md`) put real K8V4 kernels on this model. Same fork binary, same
model/flags/context, only `--kv` changed:

| KV | Resident experts | VRAM for experts | Decode (fork) |
|---|---:|---:|---:|
| `q8_0` | 3,081 | 5.5 GiB | 88.7 tok/s |
| `k8v4` | **3,467** | **6.2 GiB** | 89.3 tok/s |

k8v4 buys **+386 residents (+12.5%, +0.7 GiB)** at 262K, and no measurable decode speedup.
The fork itself was ~12–14% slower than the installed PolyStrata 0.2.20 engine with the same
KV format (88.7 vs 101.1 tok/s). At 64K context the gain was only +96 experts — the trick pays
in proportion to the context you keep. Engine switching to get k8v4 therefore trades speed for
residency; it does not change the prefill byte count.

### Smaller quant instead of a bigger context

`UD-IQ4_XS` from Unsloth's **MTP-GGUF** repo is `Qwen3.6-35B-A3B-UD-IQ4_XS.gguf`,
18,209,036,576 B (16.96 GiB) — 4.15 GiB smaller than the installed file while keeping the
in-GGUF MTP head. (The non-MTP repo's file is 17.73 GB and drops MTP.) At ~0.80–0.87× expert
bytes it should hold roughly **3,700–4,100 residents (+20–35%)** at 128K/`q8_0`, and combining
it with k8v4 would add another ~450–550 experts — but that combination is untested in
`xyehya`'s q36 fork and would cost the fork's speed penalty. The MTP repo's IQ4_XS on the
current engine is the lower-risk move. Quality reports show no statistically significant
difference among Unsloth's Q4 variants of this model.

The loop behaviour that previously made this model unreliable is addressed by the current
research-ledger plugin (see `llmsetup-current.md` §4.14), so loop proneness is no longer a
reason to keep or drop the model. The reason to drop it is the prefill/residency math above.

## 4. Inkling-2-Mini (installed UD-Q4_K_XL, to be removed)

| Item | Value | Source |
|---|---|---|
| weights | `Inkling-2-Mini-UD-Q4_K_XL.gguf`, 17,629,760,736 B = 16.42 GiB | local file |
| context | 262,144; `--kv fp8 --vram-pool --loop-bf16 --lock-experts --threads 12` | `strata-inkling-2-mini-ud-q4_k_xl.json` |
| VRAM pool | 8,212 MiB claimed of 8,724 MiB free; 512 MiB reserve outside it | engine log |
| expert residency | 1,677–1,841 of 3,072 in VRAM (8.0 GiB); 1,231–1,395 outside in ~7.0 GiB pinned RAM | engine log |
| cold prefill sample | 6,026 prompt tokens read in 5,660 ms (**1,063 tok/s**); a later 39-token follow-up reused 38 tokens in 25 ms | engine log |

Candidate replacement: ISTA-DASLab `Inkling-2-Mini-GSQ-RCO-IQ3_S.gguf`,
11,425,259,648 B (10.64 GiB), 3.50 bpw, non-uniform per-tensor GGUF, published at 99.2% of
the base model's task average. At ~2.7–3.2 MiB per expert the same 8 GiB slot budget should
hold roughly **2,500–2,900 residents (+35–60%)**, and host pinned memory falls to ~4–5 GiB.
That is the better lever: a 5.8 GiB smaller expert set, not a longer context. Caveats: the card
requires llama.cpp b12611+ (and b12720+ for its separate DSpark draft); the local `strata-poly`
binary contains every quant type the file uses but exposes no version string, so load it with
`strata-poly --model <file> --tokens 1,2,3 --max-new 8` before adopting it. The file has no
in-GGUF MTP; the current profile uses `--lookup 3` instead.

Inkling's looped architecture (middle 12 of 24 layers run three times) makes prefill especially
sensitive to expert residency: a miss is paid once per pass, not once.

Sampling note: Inkling 2 must run at **temperature 1**. At lower temperatures it gets stuck in
reasoning loops (endless re-derivation without converging). That is a sampling behaviour,
distinct from the looped architecture above — the architecture only inflates prefill cost; it
does not cause the loops.

## 5. Qwen3.8-27B benchmarks (moved from `qwen27b.md`)

Artifact: `~/Downloads/Swift-1.5-Qwen3.8-27B-GSQ-RCO-IQ3_XXS-mtp.gguf`, 9.72 GiB, `qwen35`
architecture, 65 blocks + in-GGUF MTP head, hybrid gated-DeltaNet with full attention every
4th layer, `head_count_kv = 4`, 256-d KV. Quality: 7/7 on the agent harness, zero tool-protocol
failures across 36 calls (full table stays in `qwen27b.md`).

### Speed and context on the hand-rolled llama.cpp build

| Config | Max stable ctx | VRAM used / free | Decode |
|---|---|---|---|
| KV on GPU, **MTP on** | **16K** | 11066 / 865 MiB | **31.9 t/s** (66.6% draft acceptance) |
| KV on GPU, **MTP off** | **32K** | 10892 / 1039 MiB | **20.6 t/s** |
| KV on host (`--no-kv-offload`), MTP on | 64K | 10658 / 1273 MiB | **2.2–2.6 t/s** |

- MTP costs ~800 MiB and buys 1.54× decode.
- MTP-on at 32K *loads* but dies mid-generation with `CUDA error: out of memory`.
- `--no-kv-offload` is a ~14× regression. The penalty is roughly constant from 16K to 64K, so
  it is per-token PCIe latency, not throughput. KV lives in anonymous system RAM (3.27 GiB at
  64K, `Swap: 0`, `VmSwap: 0`) — llama.cpp has no KV-to-disk spill path at all.

Against Gemma-4-12B's 53–57 t/s at 131K on the same card, this model traded ~40% decode speed
for context. On a 12 GB card, 16K/32K is its honest operating range — not a context advantage.

### llamAmpere (2026-11-28/29): large context, unusable in practice

Separate engine and model: `/mnt/llm/llamAmpere/llamampere-v0.7.5.1-.../llama-server`,
`qwen3.8-27b-Swift1.5-Uncensored-ATX-AI3.gguf` (11.24 GB), a 300 MiB LSA sidecar, launched
with `--preset 12dense` on `:8010`. KV was compressed to `sjkvarn4` with lossy LSA sparse
attention (`keep_frac=0.195`):

| Mode | Context | VRAM | Note |
|---|---:|---|---|
| headed (1024 MiB margin) | 196,608 (192K) | ~11.0/12 GB | benchmark mode |
| headless (500 MiB margin) | 262,144 (256K) | ~11.0/12 GB | headline number |

Benchmarks (83 complete tasks, headed 192K, temp 0.3):

| Metric | Median | Range |
|---|---:|---:|
| Decode (per-token eval, MTP on) | **~48 t/s** | 35–60 t/s |
| Prefill (prompt eval) | **~381 t/s** | 27–705 t/s |
| MTP draft acceptance | **~0.65** | 0.44–0.92 |

Representative long prompts: 60,444 tokens prefilled at 555 t/s; 31,187 at 636; 13,911 at 691;
8,848 at 381. The context number was real but the cache was not resident:

1. The preset disabled the prompt cache (`--cache-ram 0 --no-cache-disk`), so every request
   re-prefilled its whole prompt — observed 7,739 tokens/20 s, 94,911/217 s, 118,597/268 s.
2. `sjkvarn4` + LSA kept only a small GPU-resident window and sealed older KV into pinned host
   RAM; long prompts logged ~32,096 resolves per layer and ~1.5–1.8 MiB fetched plus ~2 MiB
   read from host *per resolve*.
3. Later launcher patches (`--cache-ram 8192`, `--cache-reuse 512`) were recorded, not validated.

**Lesson:** 192K–256K on a 12 GB card is achievable only by compressing and spilling KV off the
GPU. Repeated re-prefill and host eviction cost more than the context is worth. This is the
general case of the rule in §1 — it is not a defect of one model.

### Apple Silicon (M4 base, 16 GB unified) — measured 2026-12-09/10

This replaces the earlier untested estimate for a 16 GB Mac (an 8–16K, swap-bound guess
before any Mac measurement existed). Full report: [`mac_bench.md`](mac_bench.md) §4/§6.
Machine: M4 base (`Mac16,10`), 16 GB unified memory, `iogpu.wired_limit_mb = 12288`
(raised from the ~10.9 GiB default), ~120 GB/s shared CPU/GPU bandwidth with no separate
VRAM; llama.cpp b11425/Metal, `-ctk q8_0 -ctv q8_0`, ub 512. Same artifact (10.44 GB /
9.72 GiB):

| Config | Ctx | GPU MiB | Prefill t/s | Decode t/s |
|---|---|---:|---:|---:|
| Base | 16K | 11,369 | 34.6–37.3 | 4.41–4.57 |
| Base | 32K | 11,987 | 34.4–37.1 | 4.31–4.47 |
| Base | 64K | — | — | ❌ OOM (`kIOGPUCommandBufferCallbackErrorOutOfMemory`) |
| + MTP n-max 4 | 16K | 11,792 | 31.6 | **2.24** (39% draft acceptance) |

- **Budget Apple hardware is far less forgiving than budget PC hardware.** Against the PC
  table above (31.9 t/s MTP-on at 16K, 20.6 t/s MTP-off at 32K), the M4 is ~7× slower at
  decode, and **MTP flips sign**: it bought 1.54× on the 3060 but *halves* decode here
  (4.5 → 2.24 t/s), because the IQ-quantized drafter adds latency per step while only 39%
  of its tokens are accepted. Do not carry the PC numbers across.
- **It is a dequantization wall, not a bandwidth or context wall.** 4.5 t/s × 10.44 GB
  streams only ~47 GB/s — ~39% of the 120 GB/s ceiling (theoretical ~11.5 t/s, practical
  ~7–8 t/s). The mixed-quant zoo (869 tensors across nine IQ/K formats) forces disparate
  Metal dequant paths, and Apple GPUs have no integer tensor-core path for these formats:
  each weight byte is expanded to FP32/BF16 in-kernel. Prefill is flat at 34–37 t/s from
  16K→32K for the same reason (FFN dequant; attention is a rounding error with 4 KV heads
  and 17/65 full-attention layers). No flag combination fixes this on Metal.
- **Memory headroom is the binding constraint, and it is shared.** At 32K the model sits
  at 11,987 MiB — 97.5% of the 12,288 MiB wired cap, ~300 MiB spare with a browser open —
  and 64K OOMs. Raising `iogpu.wired_limit_mb` only moves the residency ceiling inside the
  same 16 GB pool (trading OS/client headroom); it does not create RAM, and there is no
  46 GiB system-RAM slack or separate VRAM to fall back on as on the PC (where host KV
  was at least available, at a ~14× penalty). `--no-kv-offload` remains pointless on
  unified memory. Honest operating range here: **16K safe, 32K absolute max, MTP off**.
- **It is quant uniformity, not "the Mac is slow."** On the same machine, Gemma 4 12B in
  uniform QAT-Q4_0 runs 88 t/s prefill and 16.0 t/s decode with MTP (10.9 without) at
  128K context within 10.4 GiB, with vision (`mac_bench.md` §2/§4 head-to-head). A mixed
  imatrix quant that is merely slow on CUDA can hit a wall on Metal: on a small
  unified-memory target, price the quant's kernel path and the wired cap before context
  size — and before file size/bpw.

### The trap's other wall: 32K context makes compaction dominate (2026-12-21, real session on the M4 Mac)

Measured from an OpenCode session export rather than a benchmark:
`~/Downloads/qwen-27b-uninstall.md` (`ses_d6937c888ffeAROURClNYfa0DS`, `/Users/sagnik`). Same
M4 base / 16 GB host, the same `llamacpp/qwen4-33b-a3b` engine at the serve script's
`CTX=32768`, with OpenCode `compaction.auto` (`keep.tokens: 8000`) and
`experimental.background_compaction: true`. The job was trivial: confirm the 27B is installed,
then delete it and edit five config targets.

| Measure | Value |
|---|---|
| session wall clock | 09:37:13 → 10:35:04 = **57.9 min** (3,471 s) across 21 assistant turns — one step per 2.7 min |
| compaction passes | **6**, fired every 7m45s – 12m47s (spacing 767, 465, 500, 523, 762, 454 s) |
| pass durations (header → next assistant turn) | 20 s (interrupted: `compaction.interrupted`), 63, 259, 146, 200, 190 s |
| compaction total | **878 s = 14.6 min = 25.3% of wall clock**; mean pass 146 s, longest 259 s |
| useful output of those passes | **none** — the Objective/Requirements text of the 09:57:45, 10:06:05, 10:14:48 and 10:27:30 summaries is byte-identical: the same state re-summarised four times, the last two passes costing 390 s to restate text already in context |

Each pass is a full generation run over the kept window (8,000-token keep, provider
`limit.context` 96,000) at the §5 decode rate (~23 t/s at `CTX=32768`, 14.2 GB alloc), so a
pass costs minutes, not milliseconds — and the first one killed the opening turn outright
(model switched away at 09:37:56). The wall clock not spent in compaction (2,593 s) went to 21
agent steps, i.e. the engine was slow in both regimes.

The two walls, on one machine and one model:

| Context | What eats the wall clock | Evidence |
|---|---|---|
| 32,768 (low) | **compaction**: 878 s of 3,471 s = **25.3%**, six passes, ~0 net output | this session |
| 96,000 (high) | **prefill**: 89.6 s of a 98 s turn = **91%** — a 14,749-token agent prompt, "hello" costing 98 s end to end | `mac_bench.md` §9.9 |

Shrinking the window therefore does not remove the wall; it moves it. Auto-compaction is a
**second prefill pass wearing a different hat**: a summary generation over the kept context, on
the same FLOP-bound ceiling as §5's dense result. A window small enough to fit is a window small
enough to force, so the cure is never the window — it is fewer prompt tokens (system prompt, tool
schemas, history), fewer FLOPs per token (the sparse MoE below), or enough resident context that
the auto-compaction threshold is never reached.

### Sparse MoE: the lever that does move prefill (2026-12-13, measured on the M4 Mac)

This reinforces §1 from the other side: engine optimisation cannot move dense prefill
because it is FLOP-bound. Gemma 4 12B's 88 tok/s ≈ 2.1 TFLOP/s ≈ 46% of the M4 GPU's FP32
peak, with MLX landing on exactly the same 88.0 — so the ceiling is dequantized matmul on
Apple GPUs, not llama.cpp, and no flag moves it (`mac_bench.md` §9.1). The lever that
works is **fewer FLOPs per token**: a sparse mixture-of-experts model. Measured
(`mac_bench.md` §9):

- `Qwen4-33B-A3B` (Qwen4-35B-A3B expert-pruned 256 → 230 experts, ~3 B of 33 B params
  active per token), IQ2_XXS backbone plus a Q2_0 "engram" (`per_layer_token_embd`,
  5.77 GB, mmapped and indexed by token id — the `mac_bench.md` §7 exception: a lookup
  table can spill to SSD/page-cache because it is read by index; a weight matrix cannot):
  **prefill 224–237 tok/s, 2.6× dense Gemma**, flat from 15 tok to 2.7 K prompts and
  unchanged by speculation; decode 22.8 tok/s unassisted, **31.9 tok/s with its own MTP
  head** (n-max 3, 82% acceptance) — 2× Gemma. Fits at 11.48 GiB wired.
- Costs, all measured: **8 K context only** (nothing above tested; weights alone allocate
  ~12 GiB, so 128 K is out at any quant that fits), no vision projector, memory at 96% of
  the wired cap plus 0.91 GB swap, and the **attention/KV path runs on the CPU** — Metal
  FlashAttention is unsupported for this architecture, so the O(position) prefill decay
  of the §8A.4 kind should bite *earlier* than Gemma's (prediction, not measurement).
  Numbers are single timed `/completion` runs (±5%, prefill reproduced across 6 configs)
  on llama.cpp b13171; the b11425 used elsewhere in `mac_bench.md` cannot load an
  external engram at all (`--ple`/`--shard` missing).
- Division of labour on that machine: dense Gemma 12B keeps the general-purpose role
  (128 K ctx, vision, mature MTP); the MoE takes prefill-heavy work — long-document
  ingest, repo-wide refactors, RAG extraction, bulk summarisation — at the cost of
  context and ~1.2 GiB RAM. 33 B total / 3 B active at IQ2_XXS with a Q2_0 engram is
  approximately the largest sparse model a 16 GiB M4 fits, and only because the engram
  is index-spilled, not resident.

Takeaway for this file: the bytes-moved/FLOP math of §1 is unchanged; what is new is that
"do fewer FLOPs per token" is now a **measured** option on small Apple hardware, not just
a context-vs-speed trade on CUDA.

## 6. Rules of thumb carried forward

- Quantize KV **before** shrinking context — but price the expert cache, not just the KV bytes.
- A quant that makes experts smaller is worth more than a flag that makes context bigger: it
  improves both residency and the bytes per miss.
- Keep the context at the model's comfortable point (131,072 here) and keep both the engine
  `--max-context` and the OpenCode provider `limit.context` in sync.
- Treat any context number that depends on KV eviction or a host-only cache as non-resident and
  therefore not a benefit for agent traffic.
- Do not cure cold prefill by shrinking the context. On the M4 Mac at `CTX=32768` the wall moved
  to auto-compaction: **878 s of 3,471 s (25.3% of a 57.9-min session)** in six passes spaced
  7m45s – 12m47s apart, four of which re-summarised byte-identical state (§5). Compaction is
  prefill under another name — shrink the prompt, not the window.
- Judge cold prefill on a real prompt from the engine log (tokens read / seconds), never by
  extrapolating from KV size or a benchmark with reused prefixes.
- When flags and quants are exhausted, the remaining prefill lever is **fewer FLOPs per
  token**: sparsity. A pruned sparse MoE was the only thing measured to break the dense
  prefill ceiling (~2.6× on the M4 Mac, §5) — bought with context, vision and RAM headroom.
- Sources: local engine logs and configs under `/mnt/llm/polystrata/`, `~/chezrd.md`,
  `qwen27b.md`, `mac_bench.md` (Apple Silicon measurements, the sparse-MoE prefill result and the
  91%-prefill real session, §5), `flash_next.md` §7.1/§7.5 (request census: prefill share of wall
  time), `~/Downloads/qwen-27b-uninstall.md` (OpenCode session export, the 32K compaction census,
  §5), Unsloth and ISTA-DASLab model cards, HF file listings.
