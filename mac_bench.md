# Mac Local-LLM Benchmark Report — Gemma 4 12B, Qwen 27B, MLX/oMLX

**Date:** 2026-12-09 (updated 2026-12-10 — see Addendum §8A; updated 2026-12-13 — see §9, sparse MoE; updated 2026-12-21 — see §9.10, 64 K cap, and §10, Splash Qwen4-35B-A3B)
**Machine:** Apple M4 base (Mac16,10), 16 GB unified memory, 10-core GPU (Metal 4)
**GPU wired cap:** `iogpu.wired_limit_mb = 12288` (raised from the ~10.9 GiB default); idle GPU accelerator memory ≈ 230 MiB
**Nominal memory bandwidth:** ~120 GB/s (shared CPU/GPU pool — there is no separate VRAM)

> **TL;DR verdict**
> 1. On llama.cpp, Gemma 4 12B (Google QAT-Q4_0) is the production winner on this machine: **88–89 tok/s prefill, 16.0–16.3 tok/s decode with MTP, 128K context at 10.4 GiB GPU**, vision working.
> 2. MLX (mlx-lm) **ties prefill (88.0 tok/s) but loses decode (10.1 tok/s)** — and loses MTP and vision entirely. oMLX would not change the kernel numbers.
> 3. The Qwen 3.8 27B IQ3_XXS build "fits on paper" but runs at **4.5 tok/s decode** — a dequantization wall, not a bandwidth wall — and caps out at 32K context.
> 4. The single-digit tok/s seen in the "What is a MOSFET" session is **real but misattributed**: at the ~14–16K-token positions of a live agentic session, decode drops to ~9 tok/s (see §3). The 16 tok/s headline is a *short-context* number.
> 5. oMLX's SSD tiering spills the **KV cache**, not the weights. It does **not** let a model larger than RAM run (see §7).
> 6. **2026-12-10 corollaries (§8A):** (a) 2 parallel slots initially *hurt* — non-unified slots lose prefix affinity (cache=0 full re-prefills) and a long prefill on one slot starves decode on the other (0.07–2 tok/s); fixed with a **unified KV pool** (131072 pool, 65536/slot limit, GPU 10,268 MiB). (b) **opencode-mem auto-capture** was silently issuing 16K-prompt structured-output calls to the local Gemma on session idle (180 s timeouts ×3, orphaned generations) — disabled. (c) Prefill at 15K+ context is **not flat**: incremental prefill falls to ~62–68 tok/s and full 15–16K cache-miss prefills take 170–215 s.
> 7. **2026-12-13 corollary — the structural fix for the prefill ceiling (§9):** Gemma's 88 tok/s is *FLOP-bound*, not bandwidth- or flag-bound (~2.1 TFLOP/s ≈ 46% of FP32 peak, and MLX ties it exactly). The only lever left is **fewer FLOPs per token**, i.e. a **sparse mixture-of-experts model**. Measured: **Qwen4-33B-A3B (33B total, ~3B active) prefills at 224–237 tok/s — 2.6× Gemma — and decodes 2× faster (31.9 vs 16.0 tok/s with its own MTP head)**, fitting in 11.48 GiB wired. Follow-up 2026-12-15 (§9.8): at a 14 GiB wired limit it sustained a **96,926-token prompt at 162 tok/s prefill / 19.5 tok/s decode** — so context is ~100 K, not 8 K, and the CPU-attention decay predicted in §9.5 did not materialise. Remaining costs: swap in active use, no headroom for other apps; vision works via Unsloth's mmproj with the prune but is disabled in the 64 K config (§9.10). **Real-session check (§9.9, 2026-12-15):** wired into OpenCode at 96 K, the engine prefilled a 14,749-token agent prompt at 164.6 tok/s — **89.6 s before the first token** — then decoded at 14–18 tok/s; MTP measured **−7% on prose** (21.15 vs 22.80 tok/s), so it pays only on repetitive code. **Stable operating point (§9.10, 2026-12-21):** with the vision projector disabled (frees 858 MiB disk / ~1.1 GB GPU) the cap is **64 K context** (`CTX=65536`); 96 K thrashed with vision and would still be ~15.2 GB without it.
> 8. **2026-12-21 — Splash Qwen4-35B-A3B (§10):** the full **23.4 GB** Unsloth `UD-IQ2_XXS` checkpoint (PLE table + routed experts streamed from SSD) + DFlash2 draft fits this 16 GB M4 under Splash 1.9.1 at **128 K text-only / 64 K vision** with `--expert-memory 5400M`. Controlled 128 K profile: **344–352 tok/s prefill** at 8.25 K and 49.6 K prompt tokens (TTFT 23.5 s / 144.0 s), prefix reuse TTFT **0.30 s**, steady free-prose decode **26.3 tok/s**. In real LearnHarness chats: warm turns **28.5 vs 17.1 tok/s wall** for the 33B llama.cpp engine (+67%), mean output **259 vs 1,373 tokens**, **0 vs 51,698 thinking chars**, and **no context-limit errors** (the 33B chat spent 1,138 s in eight output-limit failures). Setup, flags, client config and comparison tables in §10.

---

## 1. Methodology

- All llama.cpp numbers: official macOS arm64/Metal build **b11425** (`~/.llama/engines/llama-server/llama-server`), single resident engine, `--parallel 1`, greedy (`temperature 0, top_k 1, seed 7`).
- Benchmark harness (`bench_one.py`): prefill = 1,500-word seeded filler (≈2,005 tokens in the GGUF tokenizer) + "Reply with the single word OK." (8 tokens out); decode = essay prompt, 128 tokens (256 where noted).
- MLX numbers: `mlx_lm.stream_generate` (mlx-lm on MLX 0.32.5), temp 0, same prompts; the harness reports `prompt_tps` / `generation_tps` / `peak_memory` directly. MLX tokenizes the filler to 1,989 tokens (−0.8% vs GGUF) — immaterial.
- GPU memory via `ioreg -rc IOAccelerator` ("In use system memory"); MLX peak memory is MLX's own allocator metric and is not directly comparable to the ioreg figure.
- Only one llama-server is resident at a time (supervised selection between the Gemma :8008 and Qwen :8090 engines on the shared 16 GB pool).

### Models under test

| Model | File | Size | Quantization | Notes |
|---|---|---|---|---|
| Gemma 4 12B IT (llama.cpp) | `gemma-4-12B-it-QAT-Q4_0.gguf` | 6.98 GB | Plain legacy **Q4_0** (`general.file_type = 2`), 328 Q4_0 tensors + 1 Q6_K (tied embedding/LM head) + F32 norms; 11.907 B params, **4.676 bpw** | Google quantization-aware-trained checkpoint (not post-hoc); uniform type everywhere else |
| Gemma 4 12B IT QAT (Unsloth GGUF, current production since 2026-12-10) | `gemma-4-12B-it-qat-UD-Q4_K_XL.gguf` | 6.72 GB | Despite the `UD-Q4_K_XL` name: flat **smart Q4_0** (329 Q4_0 tensors incl. `token_embd` — no Q6_K anywhere — + F32 norms); `general.name = 'Gemma-4 12B IT (smart Q4_0, QAT-lossless)'` | Unsloth's custom conversion aligns llama.cpp's FP16 block scales to Google's BF16 QAT lattice (vendor-claimed 99.96% byte-exact vs 24.77% for naive Q4_0; see §8A.2 note). Paired with a separate smart-Q4_0 MTP drafter `mtp-gemma-4-12B-it.gguf` (254 MB, arch `gemma4-assistant`) and the BF16 mmproj (175 MB) |
| Gemma 4 12B (MLX) | `bambocher/gemma-4-12B-it-qat-mlx` (6 shards + MTP) | 7.90 GB main (+0.81 GB MTP, unused by mlx-lm) | MLX **affine 4-bit, group-size 32**, with many per-layer **8-bit** outliers and a 6-bit embedding | Same QAT source weights, different quant format — ~0.9 GB larger than the GGUF |
| Swift Qwen 3.8 27B (llama.cpp) | `Swift-1.5-Qwen3.8-27B-GSQ-RCO-IQ3_XXS-mtp.gguf` | 10.44 GB | Mixed imatrix zoo: IQ3_XXS (83 tensors), IQ3_S (97), IQ2_S (72), IQ2_XXS (30), IQ2_XS (32), IQ4_XS (33), IQ1_S (4), Q4_K (19), Q6_K (8) + F32/BF16 | Hybrid arch `qwen35`: 65 blocks, 17 full-attention + 48 SSM layers, 4 KV heads |

---

## 2. Gemma 4 12B on llama.cpp — configuration sweep

Baseline flags unless noted: `-ctk q8_0 -ctv q8_0 --flash-attn on -ub 1024 --spec-type draft-mtp --spec-draft-n-max 4`, prefill 2,005 tok, decode 128 tok.

| Config | Prefill tok/s | Decode tok/s | GPU MiB | Verdict |
|---|---:|---:|---:|---|
| 64K ctx, MTP n-max 4 (base) | 87.1–88.9 | **16.25–16.28** | 9,382 | Reference |
| 64K ctx, **no MTP** | 89.3 | 10.87 | — | MTP = **+49% decode** (82/176 accepted ≈ 47%) |
| 64K ctx, MTP n-max 2 / n-max 6 | 89.4 / 89.3 | 14.25 / 14.65 | — | n-max 4 is the sweet spot |
| 64K ctx, `-ub 2048` | 89.0 | 16.25 | — | No gain over ub 1024 |
| 96K ctx, MTP | 85.6–89.6 | 15.05–16.26 | 9,883 | Free capacity |
| **128K ctx, MTP (production at time of writing)** | **88.1** | **15.98** | **10,411** | **Adopted then** — leaves ~1.6 GiB under the wired cap. Superseded 2026-12-10, see below |
| 2 slots × 64K, **non-unified** isolated KV (2026-12-10) | 76–77 (15K cache-miss) | **0.07–2.0 while other slot prefills** | ~10,249 | ❌ Slot-affinity loss: continuation on wrong slot re-prefills 15,120 tok cache=0 (193 s); long prefill starves other slot's decode (§8A.1) |
| 2 slots, **unified pool 131072, per-slot limit 65536** (2026-12-10, current) | 74–80 (15–16K cache-miss); 62–68 incremental at 15K position | 6.0–7.4 at 15K position, both slots busy | 10,268–10,286 | ✅ Prefix survives slot hops (e.g. cache 17,896 / 26,088 tok); MTP acceptance 0.46–0.62 (§8A.2, §8A.4) |
| 128K ctx, mixed KV `q8_0/q4_0` | **33.6** | 13.94 | — | ❌ Mixed K/V types disable the Metal FlashAttention fast path: **2–2.6× prefill regression** |
| 64K ctx, V=f16 (`q8_0/f16`) | **42.2** | 13.83 | 9,301 | ❌ Same fast-path problem |
| 64K ctx, KV f16/f16 | 88.6 | 16.08 | 10,195 | Works, but +0.8 GiB for nothing |
| 192K ctx, MTP, ub 512 | 87.6 | 15.45 | 10,910 | Viable only with browsers closed |
| 256K ctx, MTP, ub 512 | 86.4 | 14.96 | 11,838 | Text-only OK… |
| 256K ctx + vision, ub 1024 | 70.4 | **11.97** | 12,161 | …but with vision it hits the 12,288 MiB cap and decode collapses |
| 128K/192K/256K + vision, **ub 512** | — | — | — | ❌ **Server crash** (`GGML_ASSERT`: non-causal attention requires n_ubatch ≥ image tokens). ub 1024 is mandatory with vision |

**Production config** (`~/.llama/serve-gemma12b.sh` at time of writing): QAT-Q4_0 + BF16 mmproj + MTP drafter, `--ctx-size 131072`, `-ctk q8_0 -ctv q8_0` (identical types!), `-ub 1024`, `--spec-type draft-mtp --spec-draft-n-max 4`, flash-attn on, batch 2048, `--cache-reuse 256`.

**Production config (2026-12-10, supersedes the above):** Unsloth UD-Q4_K_XL (flat smart Q4_0, §1) + BF16 mmproj + smart-Q4_0 MTP drafter, `--parallel 2 --kv-unified --kv-unified-per-slot 65536 --ctx-size 131072 --cache-ram 1024` (shared 128K-token KV pool, 64K limit per slot), `-ctk q8_0 -ctv q8_0`, `-ub 1024`, `--spec-type draft-mtp --spec-draft-n-max 4`, flash-attn on, batch 2048, threads = P-cores (4). Verified after restart: `kv_unified='true'`, `n_slots=2`, `n_ctx_slot=65536`, GPU in-use 10,268–10,286 MiB of the 12,288 MiB cap. Rationale and the failure mode it fixes: §8A.1–8A.2.

Key structural facts:

- Gemma 4 **aliases KV across layer groups** (~21 KiB/token at q8_0, ≈0.95 GiB per 64K), so context is cheap; the binding constraint at 256K is the *compute/activation buffers + vision tokens* against the 12,288 MiB wired cap, not KV.
- Prefill is **flat vs prompt length** (274 tok → 80.7 tok/s; 1,020 → 86.1; 2,011 → 86.2; 3,953 → 85.3; 15,992 → 80.7): attention is not the cost, FFN matmuls are (see §6). *(2026-12-10 refinement: that curve was short-prompt averages — incremental prefill at a 15K position drops to 62–68 tok/s on llama.cpp; see §8A.4.)*
- Decode (no MTP) streams 6.96 GB of weights per token: 10.87 tok/s ≈ **76 GB/s effective** — well under the 120 GB/s theoretical peak (small-matmul inefficiency, KV reads, kernel launch overhead), i.e. decode is bandwidth-bound with MTP amortizing the target-model weight reads across ~4 verified tokens per graph.

---

## 3. Case study: why "What is a MOSFET" showed single-digit tok/s

The server log (`~/.llama/logs/gemma12b.log`, 59 completed prompt/eval timing pairs) shows the benchmark number is **not what an agentic session experiences**. Prompt *text* is not logged, so the exact task ID of that session cannot be attributed — but the pattern is unambiguous:

### 3.1 The position effect (the main cause)

A fresh OpenCode/agentic session is **not** a 5-token prompt: system prompt + tool definitions + memory already total **~14,300 tokens** before the user types anything. Every token generated after that attends over (and reads KV for) all of it.

Real timed pairs from the log (MTP on in all cases):

| Prompt tokens | Generated | Decode tok/s | Draft acceptance |
|---:|---:|---:|---:|
| 14,303 | 50 | **8.13** | 26/92 = **28%** |
| 14,947 | 608 | **9.52** | 371/944 = 39% |
| 14,598 | 375 | 14.12 | — |
| 14,302 (128K ctx era) | 838 | **9.41** | 508/1,316 = 39% |
| 15,065 (128K ctx era) | 307 | **9.03** | — |
| 15,749 (128K ctx era) | 1,227 | **9.27** | — |
| 1-token prompt (full cache hit, 16,071 tok resident) | 1,323 | **9.33** | 786/2,144 = 37% |

Grouped: paired decode at prompt ≥ 8,000 tokens → median **10.8 tok/s (64K era)** / **9.3 tok/s (128K era)**. Most long generations in the log are single-digit. Two compounding reasons:

1. **KV reads grow with position.** The 16.25 tok/s benchmark decodes at position ≈ 0 (12-token prompt). At position ~15K, each step additionally streams the (aliased, q8_0) KV and pays full attention over the prefix — and note the 1-token-prompt row: prompt *eval* was cached, but total resident context was 16K and decode was still 9.33 tok/s. Decode speed tracks **total context present**, not freshly processed tokens.
2. **MTP acceptance drops on agentic text.** Benchmark essay prose: ~47% acceptance (82/176). Agent/tool-structured output in the log: **28–39%**, mean accepted length 2.1–2.6 vs ~3.1. Lower acceptance = more wasted draft+verify work per accepted token, directly eating the +49% MTP gain. Overall log acceptance: 45.6% (64K era), 42.6% (128K era), with 6/43 tasks at **0%** in the old era.

Context size (64K vs 128K allocation) is **not** the cause — the 128K-era long-context rows are just as slow. It is position, not allocation.

### 3.2 The short-answer artifact (secondary cause)

llama.cpp's per-request `eval time` divides wall time by tokens generated. For 2-token generations the log repeatedly shows **5.08–5.59 tok/s** (e.g. task 14: 18-token prompt → 2 tokens at 5.53 tok/s) — fixed graph-launch/draft-verify overhead amortized over almost nothing. Any UI that averages or displays the last request's rate will show single digits after a short answer like a MOSFET explanation (~50 tokens: the task-2 row above is exactly this shape, at 8.13 tok/s including warmup overheads).

### 3.3 Era effect (minor)

The session ran under the earlier config (64K ctx, `-ub 512`, several restarts visible in the log before the 131072 settings were adopted). That config's benchmark decode was the same 16.25 tok/s at short position, so the era explains little — but ub 512 additionally caps image-token budget and the early restarts show MTP at 0% acceptance on some short tasks.

**Conclusion:** the user-visible single-digit rate was genuine decode throughput *at agentic-relevant context lengths*, not a degraded engine. Benchmarks measured at position ~0 overstate agentic decode by ~1.7×. Judge the engine by task wall-time, not by the instantaneous tok/s readout after short replies.

---

## 4. Swift Qwen 3.8 27B (IQ3_XXS) — fits on paper, hits the dequant wall

Same harness, port 8010, `-ctk q8_0 -ctv q8_0`, ub 512 (no vision projector exists for this build).

| Config | Ctx | GPU MiB | Prefill tok/s | Decode tok/s | Notes |
|---|---:|---:|---:|---:|---|
| Base | 16K | 11,369 | 34.6 → 37.3 | 4.41–4.57 | 256- and 512-token decodes agree |
| Base | 32K | 11,987 | 34.4 → 37.1 | 4.31–4.47 | ~300 MiB from the 12,288 cap (**97.5% committed**) |
| Base | 64K | — | — | — | ❌ **OOM**: `Insufficient Memory (kIOGPUCommandBufferCallbackErrorOutOfMemory)` |
| + MTP n-max 4 | 16K | 11,792 | 31.6 | **2.24** | 311/795 draft accepted (39%) — MTP **regresses** decode 2× |

- **Decode is 4.5 tok/s = 10.44 GB × 4.5 ≈ 47 GB/s streamed — only ~39% of the 120 GB/s ceiling.** The model is not bandwidth-bound; it is **dequantization-bound** (§6). No flag combination fixes this on Metal.
- Prefill 34–37 tok/s is flat 16K→32K: FFN dequant again, attention is a rounding error (4 KV heads, 17/65 layers full-attention).
- Max viable context is **32K** (36.1 KiB/token of KV at q8_0 → 1.13 GiB; weights 9.72 GiB + buffers sit at 97.5% of the wired cap with a browser open). 16K is the safe setting.
- No vision/audio server-side (no verified mmproj for this repo).

### Head-to-head vs Gemma 4 12B on this machine

| | Gemma 12B QAT-Q4_0 | Qwen 27B IQ3_XXS |
|---|---|---|
| Weights | 6.98 GB uniform Q4_0 | 10.44 GB mixed IQ zoo |
| Max ctx in 16 GB | **128K** (10.4 GiB) | **32K** (12.0 GiB) |
| Prefill (at max ctx) | **88 tok/s** | 34–37 tok/s |
| Decode (at max ctx) | **16.0 tok/s w/ MTP** (10.9 w/o) | 4.5 tok/s (2.2 w/ MTP) |
| Vision | ✅ | ❌ |

---

## 5. Gemma 4 12B on MLX (mlx-lm) — and what oMLX would/wouldn't change

Model: `bambocher/gemma-4-12B-it-qat-mlx` (8.77 GB download: 7.90 GB main shards + 0.85 GB `model-mtp.safetensors`), MLX 0.32.5 + mlx-lm. Measured with `stream_generate` (temp 0), same prompts as §2.

| Config | Prompt tok | Prefill tok/s | Decode tok/s | Peak mem |
|---|---:|---:|---:|---:|
| Short (warmup) | 2 | 4.1 (cold) | 11.7 (8 tok) | 7.92 GB |
| Standard prefill | 1,989 | **87.9 / 88.1 → 88.0** | 11.0 (8 tok) | 9.23 GB |
| Standard decode (essay, 256 tok ×2) | 12 | — | **10.09 / 10.07 → 10.08** | 9.23 GB |
| + 8-bit KV cache (`kv_bits=8`) | 1,989 | 87.9 | 10.11 | 9.23 GB |
| Long context prefill | 15,992 | 80.7 | (stopped at EOS, 2 tok) | 9.93 GB |
| Long context decode @16K pos | 16,005 | 81.0 | **9.05** (128 tok) | 9.93 GB |

vs llama.cpp (128K ctx): prefill 88.0 vs 88.1 — **a tie**. Decode 10.08 vs 15.98 with MTP (−37%), vs 10.87 without MTP (−7%). The small decode gap vs no-MTP llama.cpp is explained by the larger MLX weights (7.90 GB × 10.08 ≈ 80 GB/s effective — the same practical streaming ceiling). 8-bit KV changes nothing (±0.3%): at these lengths decode is weight-streaming-bound, not KV-bound.

**Capability gaps (verified in the loaded model tree): 0 vision tensors, 0 audio tensors, 0 MTP tensors.**

- mlx_lm's `gemma4` text class silently drops the vision/audio towers of the Unified checkpoint. Vision would require the separate mlx-vlm stack (not benchmarked).
- With `model-mtp.safetensors` present, both `mlx_lm.server` and `load()` fail: `ValueError: Received 48 parameters not in model: language_model.mtp.*`. The benchmark above ran with the MTP file moved aside. **mlx-lm has no integrated-MTP path for this checkpoint** — so the single biggest llama.cpp decode advantage (+49%) is unavailable.
- Peak memory grew 9.23 → 9.93 GB from 2K→16K tokens (~50 KB/token slope). A linear extrapolation puts 128K above the wired cap; MLX long-context at 128K was not tested and should not be assumed.

**About oMLX specifically:** oMLX is a server product built *on* mlx-lm (same MLX kernels, plus continuous batching via mlx-lm's `BatchGenerator` and the tiered KV cache of §7). The oMLX binary itself was **not** installed or benchmarked here — the numbers above are upstream mlx-lm, which is what oMLX's per-token compute would execute. Expect: identical prefill/decode tok/s for a single request; differences only in (a) multi-request batching throughput, (b) prefix-restore latency from the SSD tier, (c) cold-start TTFT (reported 2–3× worse than plain mlx-lm in third-party reviews).

---

## 6. The dequantization penalty (why quant *type* beats quant *size*)

Every quantized matmul on this GPU must **dequantize weights on the fly** — Apple GPUs have no integer tensor-core path for these formats, so each weight byte is expanded to FP32/BF16 inside the kernel before the FMA. That cost shows up in both phases, differently:

### 6.1 Prefill is compute-bound (~45% of FP32 peak)

- Gemma prefill: ~88 tok/s × 2 × 11.9 B params ≈ **2.1 TFLOP/s** against an M4-GPU FP32 peak of roughly 4.5 TFLOPS. Weight streaming during prefill is trivial (weights reused across 1,024-token ubatches: ~0.6 GB/s at 88 tok/s), so this is pure compute: Q4_0 unpack + scale, non-power-of-two head_dim (3840/16 = 240, poor simdgroup shapes for FlashAttention), and q8_0 KV dequant inside the attention loop.
- This explains the flat prefill-vs-length curve and why **mixed KV types are catastrophic**: q8_0/q4_0 or q8_0/f16 fall off the Metal FA fast path (33.6 / 42.2 tok/s). Identical K/V types are not a preference, they are a 2–2.6× cliff.
- MLX's fused affine-quantized matmul pays the same toll — hence the exact prefill tie (88.0 vs 88.1) despite a totally different runtime. Both are stuck at the same dequant+FP32 ceiling.

### 6.2 Decode is bandwidth-bound — unless dequant eats the margin (Qwen)

- Decode reads every weight once per token, so the ceiling is `bandwidth ÷ weight_bytes`: Gemma 120 GB/s ÷ 6.96 GB ≈ 17 tok/s theoretical, 10.9 achieved without MTP (practical small-matmul streaming ≈ 76–80 GB/s). MTP verification amortizes one target pass over ~4 tokens → 16.0.
- Qwen IQ3_XXS should stream at 120 ÷ 10.44 ≈ 11.5 tok/s ceiling, ~7–8 at the practical rate — but delivers **4.5**. The missing half is the **mixed-quant zoo**: 869 tensors across nine incompatible IQ/K formats, each matmul dispatching through different dequant paths (imatrix scales, IQ2/IQ3 codebooks, Q4_K/Q6_K outliers), with poor cache/code efficiency in llama.cpp's Metal kernels. Same effect, worse, with MTP: the IQ-quantized drafter adds latency per step while only 39% of its tokens are accepted → 2.24 tok/s.
- **Lesson:** bpw is not the metric — *uniformity* is. Google's QAT-Q4_0 (one kernel shape, trained for the format) extracts ~2× the decode throughput of a nominally-similar-bpw post-hoc imatrix mix (IQ3_XXS) on the same silicon. Choosing a quant for file size alone, without a uniform fast kernel path on Metal, can cost more than picking the next size up. (Conversely, a Q4_K_M Qwen at ~5.6 bpw would be ~19 GB — it simply doesn't fit in 16 GB.)

---

## 7. oMLX SSD streaming: bigger *context*, not bigger *models*

oMLX's headline feature is a **two-tier KV cache** (per its README): hot blocks stay in RAM; when the hot tier fills, blocks are offloaded to SSD as safetensors files and restored on a later matching-prefix request — even after a server restart. That is genuinely useful for agentic workloads that re-send a long prefix every turn (restore-from-NVMe in ~1–3 s vs 30–90 s of recompute prefill).

What it does **not** do is run models larger than unified memory:

- **Weights never spill.** Only KV-cache blocks (attention state for already-processed tokens) move to disk; model weights must fit in RAM in full. Multiple independent reviews state this explicitly: *"SSD caching does not mean running models larger than your unified memory. The model weights still load into RAM in full — only the KV cache spills to disk"* (runaihome.com, oMLX review FAQ: "Does oMLX let me run models bigger than my Mac's RAM? No."); *"The SSD tier does not let you run a larger model than your unified memory supports. Model weights still have to fit in RAM in full"* (contracollective.com). The tiered-KV design itself is documented the same way in the [jundot/omlx](https://github.com/jundot/omlx) README.
- Some marketing coverage gets this wrong (e.g. Stork.AI claims oMLX "run[s] significantly larger models than a Mac's physical RAM would typically permit") — that conflates *effective cache size* with *model size*.
- **Why weights can't practically stream on Apple Silicon here:** decode re-reads *all* weights every token. At ~80 GB/s effective streaming, a 7.9 GB model needs its weights resident in the unified pool the GPU reads at full bandwidth; paging them from SSD (~3–7 GB/s sequential from NVMe) would cap decode at well under 1 tok/s even before latency. (Desktop-GPU engines that stream cold MoE experts from disk are a different architecture — they exploit expert sparsity, which dense Gemma/Qwen don't have.)
- **What the SSD tier buys on this machine:** llama.cpp already holds Gemma's 128K q8_0 KV in ~1.9–2.6 GiB of RAM, so KV capacity is not our binding constraint — weights + activation buffers are. oMLX tiering would solve a problem we don't have, while giving up MTP/vision (§5) and the proven 128K fit. It *would* be interesting for workloads that (a) re-send identical 30K+ prefixes across restarts, or (b) serve many concurrent sessions — but neither changes tok/s for a single request, and neither rescues the 27B's dequant wall or its 32K ceiling (both are weight-side limits, §4/§6).

---

## 8. Recommendations

1. **Production: stay on llama.cpp Gemma 4 12B** — originally with the §2 flags (128K ctx × 1 slot); **superseded 2026-12-10** by the unified 2-slot configuration in §8A.2/§8A.5 (shared 131072 pool, 65536/slot, q8_0/q8_0, ub 1024, MTP n-max 4, cache-ram 1024). It is Pareto-optimal on this hardware: fastest prefill tie, fastest decode, 4× the context of the alternatives, vision + MTP working — provided background plugins are kept off the local engine (§8A.3).
2. **Set expectations for agentic use:** ~9–10 tok/s decode at 14K+ positions, ~16 tok/s only near position 0. Short replies will *display* ~5 tok/s due to fixed overheads — judge sessions by wall-clock, not the readout.
3. **Qwen 27B IQ3_XXS: keep off, or cap at 32K ctx with MTP off** if a specific task needs it. Expect 4.5 tok/s; never MTP.
4. **Do not migrate to MLX/oMLX for speed or model-size reasons.** Revisit oMLX only for its SSD prefix persistence / continuous batching, and benchmark that restore path separately. Note mlx-lm currently cannot use this checkpoint's MTP or vision towers at all.
5. **Quantization guidance for future models on Metal:** prefer uniform, kernel-friendly formats (Q4_0-class, QAT when available) over mixed imatrix soups at similar bpw; keep K/V cache types identical; keep ubatch ≥ 1024 if vision is used.

## 8A. Addendum (2026-12-10) — parallel sessions, unified KV, the opencode-mem incident, long-context prefill

Production changed after §2 was written: OpenCode and little-coder both needed Gemma concurrently, a phantom workload appeared on the server, and long-context prefill data accumulated. All numbers below are from the production server log (`~/.llama/logs/gemma12b.log`, per-task `print_timing` blocks), the OpenCode DB (`session_message` turn timestamps/tokens), and `~/.opencode-mem/opencode-mem.log`. Task→session attribution is by slot params signature (`repeat_penalty 1.1` = OpenCode body defaults) and prompt-shape matching, as in §3.

### 8A.1 Two parallel slots, non-unified: slot-affinity loss and prefill-starves-decode

Raising slots from 1 to 2 with isolated per-slot KV (`--parallel 2 --ctx-size 131072`, no `--kv-unified`) created two failure modes that a single slot does not have:

1. **Slot-affinity loss → cache=0 full re-prefills.** The server assigns a new task to a free slot (LRU / longest-common-prefix heuristic). If the slot holding a session's 15K prefix is busy, the continuation starts on the other slot with **zero** cached tokens and re-prefills everything. Measured case (task 173, the post-search continuation of the "car price" session): 15,120-token prompt, `cache=0`, prefill 193.3 s — versus 365 new tokens when the prefix was resident on its home slot (task 175: input 365 + cache-read 14,952). Restarting the server has the same effect: post-restart first turns measured 13.7–15.8K-token cache=0 prefills of 178–220 s (tasks 0/4/22).
2. **A long prefill on one slot starves decode on the other, almost to zero.** llama.cpp's scheduler feeds 1024-token prompt ubatches ahead of the other slot's decode token, so a decoding slot advances ~1 token per prefill ubatch (~13 s). Measured: task 173 after its prefill generated 413→422 tokens over ~74 s (`tg` 2.56→1.79 tok/s, `tg_3s` 0.07 tok/s) while slot 1 prefilled 13,671 tokens in 190.7 s at 77 tok/s; task 175 similarly decoded at 5.3 tok/s (321 tok / 60.1 s) with prompt eval collapsed to 9.1 tok/s (365 tok / 40.1 s) under the other slot's prefill. Aggregate prefill throughput is conserved (~80–95 tok/s across both slots, §6.1 compute bound) — parallelism adds no prefill capacity, only this interleaving harm. User-visible effect: multi-minute "stuck" turns with no streamed tokens (the decode that *is* happening is hidden reasoning, §3).

Session-level cost in the incident case: turns of 236 s (seq 19), 481 s (seq 28, input 15,742 cache-read 0, output 485) and 370 s (seq 44, input 16,000 cache-read 0) on the car session, versus ~4 s incremental prefill when the prefix was resident.

### 8A.2 Unified KV pool: implementation and verification

Fix adopted 2026-12-10 (loader `~/.llama/serve-gemma12b.sh`, still `--parallel 2`):

```
--ctx-size 131072 --parallel 2 --kv-unified --kv-unified-per-slot 65536 --cache-ram 1024
```

- `--ctx-size` is now the **shared pool total** (131,072 tokens); `--kv-unified-per-slot 65536` caps each slot. `/v1/models` and `/slots` therefore still report `n_ctx 65536`, matching the client configs (OpenCode limit and little-coder `contextWindow` both 65536). The pool is one physical KV allocation (~1.9 GiB at q8_0 for 128K tokens), so per-slot memory cost is unchanged from §2.
- `--cache-ram 1024` bounds the idle-slot prompt cache (llama.cpp default 8192 MiB — too much on a 16 GB machine sharing memory with a browser). Evicted slot prefixes are retained in RAM (bounded) instead of being recomputed.
- Verified after restart: log `kv_unified='true'`, `n_slots=2`, `n_ctx_slot=65536`; GPU in-use **10,268–10,286 MiB** of the 12,288 MiB wired cap; the smart-Q4_0 MTP drafter loads and accepts under unified KV (recent completed tasks: 0.46 task 231, 0.556 tasks 229/230, 0.62 task 36).
- Cache behaviour after the fix: prefixes survive slot hops — e.g. cache 13,872 / 15,168 tokens (task 231), 17,896 cached on a 26,088-token prompt (later car-session turn; DB `cache_read 17,896`). Incremental turns return to 5-token or ~1K-token prompt evals (tasks 228/229: 5 tok; task 230: 827 tok but at the long-context rate, §8A.4).
- Caveats: (a) a *new* session's first full prefill still costs ~170–215 s (§8A.4) and can still starve the other slot's decode while it runs; (b) restarting the server wipes the pool + prompt cache, so restart only in a genuinely idle window — the 2026-12-10 restarts each cost both live sessions a full re-prefill.

### 8A.3 The opencode-mem incident: a phantom 16K workload on the local engine

**Symptom:** one slot continuously busy with a 16,142-token, cache=0 prompt that belonged to no user session (no matching row in the OpenCode DB; an ephemeral generation session), starving real turns (§8A.1).

**Root cause:** `opencode-mem` was configured with `opencodeProvider: "llamacpp"`, `opencodeModel: "inherit"`, `autoCaptureEnabled: true` (`~/.config/opencode/opencode-mem.jsonc`). On every session-idle event the plugin spawns an internal generation session and sends a full structured-output summarization prompt to the **local Gemma**. Gemma loops on the forced JSON schema (the plugin's own error hint says as much), so each attempt burned a full 16K prefill — task 648: prompt eval 215.2 s / 16,000 tok at 74.4 tok/s — then hit the plugin's 180 s structured-output timeout, retried up to 3 attempts (mem-log final errors 13:30:51, 13:39:58, 13:49:05; warnings at 13:33:51, 13:36:54, 13:42:58, 13:46:00), and — critically — **the server-side generation was not cancelled when the plugin gave up** (llama.cpp's slot-cancel API returned 404: it is gated on `--slot-save-path`, which the loader does not set). Orphaned decodes kept the slot for minutes after the plugin had moved on, and retries respawned the workload. `userProfileAnalysisInterval: 10` added occasional smaller calls (~5,627 tok, ~12 s) on the same provider.

**Fix:** `autoCaptureEnabled: false` (backup `opencode-mem.jsonc.bak-20261210-135622`), effective on OpenCode restart. Verified post-restart: mem log shows only `internal capture session check … matched: false` lines (14:01:16 car session, 14:03:17), no capture generations; the plugin itself still runs (recall/profile hooks, embedding model lines). If memory capture is wanted, point mem's provider/model at a **cloud** model — never the resident local engine. Detection recipe for next time: slot busy + no DB session + mem log `Auto-capture` warnings; signature-check via `/slots` params.

### 8A.4 Prefill is not flat at long context (llama.cpp)

§2's flat-prefill curve was measured on short prompts (≤4K) plus one 16K MLX point. Production logs at 15K+ positions refine it:

| Scenario (llama.cpp, q8_0 KV) | Tokens | Rate | Source |
|---|---:|---:|---|
| Short-prompt bench (~0 position, §2) | 2,005 | 88 tok/s | §2 sweep |
| Full cache-miss prefill, 15–16K prompt (average) | 14.7–16.0K | 74–80 tok/s, 170–215 s total | tasks 648 (16,000 tok / 215.2 s = 74.4), 22 (14,759 / 183.1 s = 80.6), 173 (14,695 / 193.3 s = 76.0), 183 (14,695 / 190.7 s = 77.0) |
| ↳ instantaneous rate *during* a long prefill | 8,192 → 14,695 tok processed | 94.9 → 76.0 tok/s (decaying) | task 173 progress lines |
| **Incremental** prefill at 15K position (prefix cached, new tokens only) | 827–999 | **62–68 tok/s** | task 36 (943 tok / 13.9 s = 67.9), task 230 (827 / 13.1 s = 63.4), task 231 (999 / 16.0 s = 62.4) |
| Incremental prefill while other slot prefills | 365 | **9.1 tok/s** | task 175 (365 tok / 40.1 s) |
| Decode at 15K position (context, for TTFT math) | — | 5.0–7.4 tok/s both slots busy; ~9 solo (§3) | tasks 22/36/229/230/648 |

Interpretation: each new token attends over the whole prefix, so incremental prefill carries an O(prefix) attention term on top of the position-independent FFN cost — worth ~25% by 15K tokens, growing with position. Full-prompt averages look flatter only because early chunks run at low position. Practical consequence for TTFT: at a 26K-token session prompt with ~8K uncached tokens, first-token latency is ~110–130 s of prefill *before* any reasoning decode — prompt growth, not contention, becomes the dominant TTFT term. (This does not rescue the §6 conclusion that prefill is compute-bound; it adds the attention term the short-prompt sweep couldn't see.)

### 8A.5 Operational recommendations (supersede §8 item 1)

1. **Production loader:** the unified configuration in §8A.2. Restart only when both slots are idle — a restart costs every live session a 170–215 s cache-miss re-prefill.
2. **One Gemma session at a time where possible.** A second OpenCode session is another 13–16K first prefill plus contention; little-coder + one OpenCode session is the intended concurrency the unified pool serves.
3. **Never point opencode-mem (capture or profile-learning) at the local engine.** Use a cloud provider/model for mem, or leave `autoCaptureEnabled: false` (§8A.3).
4. **Watch prompt growth.** The car session reached 26–33K prompt tokens; TTFT scales with uncached tokens + reasoning at ~6 tok/s. Compact or start fresh sessions for quick questions; use a low/no-reasoning variant for latency-sensitive asks.
5. **Diagnose by phase, not by spinner:** `/slots` (`processed` vs `cache` vs decode `n_gen` in the log) distinguishes queueing, prefill, and hidden-reasoning decode — the three states all look identical in the UI (§3, §8A.1).

## 9. Sparse MoE: the structural fix for the prefill bottleneck (2026-12-13)

§2 and §6.1 left one number under-examined: Gemma's prefill sits at **88 tok/s and no flag moves it**. This section reports what does move it, measured on the same machine two days later: not a flag, not a quant, but an architecture — a sparse mixture-of-experts model.

### 9.1 The bottleneck restated in FLOPs

Prefill cost is `2 × N_params × N_tokens` FLOPs. For Gemma 4 12B: `2 × 11.907 B × 88 tok/s ≈ **2.1 TFLOP/s**`, about **46% of the M4 GPU's ~4.5 TFLOPS FP32 peak**. The missing 54% is Q4_0 unpack, non-power-of-two head_dim simdgroup shapes, and q8_0 KV dequant inside the attention loop (§6.1) — and because MLX lands on exactly the same 88.0 tok/s with a completely different runtime, that ceiling is a property of **dequantized matmul on Apple GPUs**, not of llama.cpp.

So there are exactly two levers:

1. **Make the kernels more efficient.** No movement in 2026; even the Metal FA fast path is currently unavailable for the newest architectures (§9.5).
2. **Do fewer FLOPs per token.** That is what sparsity buys: an MoE reads a small active subset of its parameters per token, so tokens per second rises while total FLOP/s *falls*.

### 9.2 Model and setup under test

| | |
|---|---|
| Model | `Qwen4-33B-A3B-Pruned-IQ2_XXS.gguf` — 10,876,100,640 B, sha256 `912e5144…71b9f` (verified) |
| Base | `Qwen/Qwen4-35B-A3B`, expert-pruned 256 → 230 experts (33B of 35B), imatrix-derived IQ2_XXS (911 tensors) |
| Sparsity | **~3 B active parameters per token** out of 33 B total |
| Engram (PLE) | `Qwen4-35B-A3B-engram-Q2_0.gguf_file` — 5,771,077,088 B, sha256 `e38081eb…0012a` (verified), one tensor `per_layer_token_embd.weight` `[128 × 160003584]`, Q2_0 |
| Engine | llama.cpp **b13171** (1.1.1-dev, commit 88405c1af) — required: the previous build 11425 has no `--ple`/`--shard`, so it cannot load an external engram at all |
| Flags | `-ngl 99 -c 8192 -fa on -t 8 --jinja -np 1`, plus `--spec-type draft-mtp --spec-draft-n-max 3` for the MTP rows |
| Method | `llama-bench` cannot test this configuration (it accepts neither `--ple` nor `--spec-type`), so every number below is a timed `/completion` request read from the response's `timings` block |

### 9.3 Measured, head-to-head

| Metric | Gemma 4 12B QAT-Q4_0 (§2) | Qwen4-33B-A3B IQ2_XXS + Q2 engram | Ratio |
|---|---:|---:|---:|
| Total / active params | 11.9 B dense | 33 B total / **~3 B active** | — |
| Weight bytes on disk | 6.72 GB | 10.88 GB + 5.77 GB engram | 2.5× |
| **Prefill (2.7 K prompt, warm)** | **88.1 tok/s** | **223.7 / 236.7 tok/s** | **2.6×** |
| Decode, no speculation | 10.87 tok/s | 22.83 tok/s | 2.1× |
| **Decode, MTP** | **16.25 tok/s** (n-max 4) | **31.93 tok/s** (n-max 3, 82% accept) | **2.0×** |
| Attention / KV path | Metal FlashAttention fast path | **CPU fallback** — FA unsupported for this arch (§9.5) | — |
| Load to ready | — | 22 s cold, **6 s** warm cache | — |
| GPU wired | 10,268–10,286 MiB | **11.48 GiB** (752,673 pages) | +1.2 GiB |
| Swap in use | ~0 | **0.91 GB**, `memory_pressure` 10% free | — |
| Context | **128 K** | **≈100 K** — 96,926 tokens verified (§9.8) | −1.3× |
| Vision | ✅ mmproj + image tokens | ✅ Unsloth `mmproj-F16` works with the pruned GGUF (858 MiB; disabled since 2026-12-21, §9.10) | — |

Prefill was flat across the prompt lengths tested (15 tokens to 2.7 K) and unchanged by speculation (210–237 tok/s in every configuration). Whether it stays flat past 8 K is untested — see §9.5 and the §8A.4 contrast.

### 9.4 Why it is faster: arithmetic, not kernels

The honest accounting, because the intuitive explanation is wrong:

- FLOPs per token: Gemma `2 × 11.9 B ≈ 23.8 GFLOP`; MoE `2 × 3 B ≈ 6 GFLOP` → **4× fewer**.
- Achieved throughput: `236 tok/s × 6 GFLOP ≈ **1.42 TFLOP/s**` — that is only **~31% of peak**, *worse* efficiency than Gemma's 46%.
- Net: 4× fewer FLOPs ÷ 1.5× worse kernel efficiency = **2.6× faster**.

So the MoE does not execute matmuls better — it executes far fewer of them, and wins anyway. Two consequences follow:

1. **The efficiency gap is now visible and quantified.** If a Metal FlashAttention path for this architecture ever lands (currently disabled, §9.5), prefill should climb well past 236 tok/s without touching the model.
2. **A dense model cannot follow.** Gemma at 46% efficiency would need ~350 tok/s to match this FLOP rate, which is above the GPU's compute ceiling for a dense 12B. On this hardware, dense prefill is stuck at ~88.

Decode follows the same logic from the other side. Gemma streams 6.96 GB of weights per token (10.87 tok/s ≈ 76 GB/s effective, near the practical ceiling). The MoE streams only its active experts — roughly **1–1.5 GB per token** at 2.6 bpw, i.e. 23–34 GB/s at 22.8 tok/s — well under the 120 GB/s ceiling, so its decode is still kernel-bound rather than bandwidth-bound (§6.2), which is exactly why its own MTP head adds +40%.

### 9.5 The attention (KV) path runs on the CPU — this is a second bottleneck, not just a missing optimisation

The load log does not merely report FlashAttention as "off". It reports a **device split**:

```
W resolve_fused_ops: layer 3 is assigned to device MTL0 but Flash Attention over K/V rows
  is assigned to device CPU (usually due to missing support)
Flash Attention over K/V rows not supported, set to disabled
```

Read precisely: the layer's weight matmuls sit on `MTL0` (the GPU), but the **attention computation over the K/V rows** was placed on **CPU**, and the fused-op resolver then disabled the fast path rather than cross-device split it. So on this architecture the per-token attention reduction — reading the KV cache, `softmax(QKᵀ)V`, the part that grows with context — executes on CPU threads and crosses the shared unified-memory bus, while the same silicon runs the projections and FFN.

This is measurable in the shape of the results and explains all four anomalies in §9.3–9.4 at once:

1. **Prefill is fast and flat** (224–237 tok/s, unchanged by speculation): prefill throughput is dominated by the FFN/attention *projections*, which are on the GPU, and by 1,024-token ubatches where the CPU-side attention term amortises over a large batch.
2. **Decode sits at only ~31% of FLOP peak** while prefill-equivalent work suggests better: at batch 1 there is no batching to hide the CPU attention pass, so every token pays a CPU round trip plus graph-launch overhead. The GPU finishes the projections and then waits.
3. **`-fa on` is accepted and silently ignored**, and the KV-type cliffs of §2 (q8_0/q4_0 → 33.6 tok/s) did **not** reproduce: there is no Metal FA fast path in play here for the mixed-type penalty to fall off. The setting is inert on this model, not merely ineffective.
4. **`-ctk/-ctv` quantisation now buys memory only, not speed** — the dequant savings that a GPU FA kernel would realise are being paid on CPU threads regardless.

**Consequences for this machine:**

- **Context growth is cheap here — the §9.5 prediction was wrong (measured 2026-12-15, §9.8).** The CPU-side attention term was expected to decay steeply with position. It did not: prefill fell only 183.0 → 171.8 → 162.4 tok/s at 9.6 K → 38.5 K → 96.9 K, and decode 22.2 → 21.6 → 19.5 tok/s. The reason is architectural, not kernel luck: only **11 of 41 layers are full-attention** (`recurrent_layers` marks the other 29 recurrent, `full_attention_interval = 4`), so KV grows at ~33 KiB/token rather than the ~1 MiB/token a dense model of this width would need, and the `indexer.top_k = 2048` cap bounds attention work per token.
- **No RAM or flag change fixes the CPU attention path.** Raising `iogpu.wired_limit_mb` adds space for weights and KV, not for this; `--flash-attn`, `-ctk/-ctv`, `-ub` and thread count do not move the op back to the GPU. Only a ggml/Metal kernel that supports this architecture's attention (the `indexer`/hybrid path) closes it.
- **It reframes the headroom.** The 1.42 TFLOP/s figure in §9.4 is a *combined* GPU+CPU number. The GPU is not the binding constraint at 236 tok/s; the CPU attention pass and the host↔device handoff are. Any future b13171-class build that enables FA for this arch should improve both prefill and decode without touching the model — that is the cheapest remaining win on this hardware, and it is upstream's to ship.
- **Practical setting while it lasts:** leave `-fa on` harmlessly, expect single-slot-only serving (the CPU attention pass is not parallel across slots), and size context to available wired RAM — 8 K at the old 12 GiB cap, up to ~100 K once `iogpu.wired_limit_mb` is 14 GiB (§9.8).

### 9.6 The mechanism worth stealing from §7, and the costs

**The engram is not resident in RAM.** 10.88 GB backbone + 5.77 GB engram = 16.65 GB on a 16 GiB machine, yet wired sits at 11.48 GiB (backbone 10.13 GiB + KV/buffers). The 5.77 GB `per_layer_token_embd` is mmapped and indexed **by token id**, one row per layer per token (~10 KB read per token), so it lives in page cache or streams from NVMe at negligible cost. This is the exception that proves §7's rule: a *lookup table* can spill to SSD because it is accessed by index; a weight matrix cannot, because every element is needed every token. It is also why the Q2_0 engram (5.77 GB) is the right choice over the IQ4_NL default (11.52 GB) on a 16 GiB box.

Costs, all measured or observed on this run:

- **Memory is at the wall.** 11.48 GiB of a 12,288 MiB wired cap (96%), plus 912 MB of swap and 10% memory_pressure. Stable across 10+ load/unload cycles with no OOM, but there is no headroom: a browser open during a run would push it over.
- **Context is ~100 K, not 8 K — but it costs the whole machine.** The 8 K figure came from the first run at the 12,288 MiB wired cap. At 14,336 MiB a 102,400-token allocation loads and a 96,926-token prompt completes (§9.8); KV grows at only ~33 KiB/token because 29 of 41 layers are recurrent. The price is that wired memory sits at 14.3 GiB of a 14 GiB cap, free RAM drops to ~60 MB, and swap is 1.3–2.0 GB in active use — this configuration cannot coexist with a browser.
- **The KV/attention path executes on CPU** (§9.5), so every number above is pre-FA and CPU-attention-bound — the gap to Gemma is a floor, not a ceiling.
- **Speculation is model-specific in both directions.** MTP n-max 3: +40% (82% acceptance). `ngram-simple`/`ngram-map-k`: **−13%** (14% acceptance). Draftless n-gram lookup, which looks attractive on paper for code, is a net loss on this model. The MTP tensors ship inside the GGUF (~7 MB at IQ2) but are wired in only when `--spec-type draft-mtp` is passed — otherwise llama.cpp logs all 30-odd `blk.40.*` tensors as "unused tensor … ignoring".
- **It is a thinking model.** Output arrives as `reasoning_content` before `content`; with a small `max_tokens` the budget is consumed by reasoning and `content` returns empty. Budget accordingly.
- **Vision projector:** the pruned repo ships no mmproj, but Unsloth's `mmproj-F16.gguf` (from the upstream Qwen4-35B-A3B repo, 858 MiB / ~1.1 GB GPU) **works with the pruned checkpoint** and was loaded by the serve script until 2026-12-21. It is now **disabled** to buy 64 K context (§9.10).

### 9.7 What this changes

- **Dense Gemma keeps the general-purpose role** — 128 K context, vision, mature MTP, 10.3 GiB — but its prefill is structurally capped. No configuration change reaches 120 tok/s.
- **The MoE takes prefill-heavy work**: long-document ingest, repo-wide refactors, RAG extraction, bulk summarisation — 2.6× faster to process input, 2× faster to finish, at the cost of context and 1.2 GiB of RAM.
- **Calibration point for "how big can this machine go":** 33 B total / 3 B active at IQ2_XXS with a Q2_0 engram is approximately the largest sparse model that fits a 16 GiB M4 — and it only fits because the engram is index-spilled, not resident.

### 9.8 Long context at 14 GiB: 100 K is possible (2026-12-15)

The §9 run used the default 12,288 MiB `iogpu.wired_limit_mb`, which forced 8 K. Raising it to **14,336 MiB (14 GiB)** via `sysctl iogpu.wired_limit_mb=14336` changed the picture entirely.

Setup: same model and engram, `-ngl 99 -c 102400 -fa on -t 8 --jinja -np 1 --spec-type draft-mtp --spec-draft-n-max 3`, f16 KV (no `-ctk/-ctv` quantisation). Load to `/health` 200: **22 s**. `load_model: n_slots = 1, n_ctx_slot = 102400`.

| prompt tokens | prefill tok/s | prefill wall time | decode tok/s |
|---|---:|---:|---:|
| 15 | — | ~1 s | 22.9 |
| 9,625 | **183.0** | 52.6 s | 22.23 |
| 38,498 | **171.8** | 224 s | 21.55 |
| 96,926 | **162.4** | 597 s | 19.53 |

No truncation, no error, server alive at the end. Prefill decays **11%** across a 10× prompt-length increase, decode **12%** — the opposite of the steep CPU-attention decay §9.5 predicted.

Why the prediction failed: this is a hybrid architecture. `recurrent_layers` marks only 11 of 41 layers as full attention (`full_attention_interval = 4`, plus the MTP layer); the other 29 carry a constant-size recurrent state. With `head_count_kv = 2`, `key_length = value_length = 256`, KV costs `2 × 2 × 256 × 2 B = 2 KiB` per token per full-attention layer → **22 KiB/token**, plus ~11 KiB/token of `indexer` state (`indexer.head_count = 4`, `key_length = 128`) ≈ **33 KiB/token**. At 96.9 K that is ~3.1 GiB, which matches the measured wired growth from 11.48 → 14.31 GiB. `indexer.top_k = 2048` also caps per-token attention work regardless of position.

Memory at 96.9 K: wired **960,352 pages = 14.31 GiB** (against the 14,336 MiB cap — 99.7% of it), free pages ~3,900 (**62 MB**), compressor ~4.6 GiB, swap 1.3–2.0 GB of a 2–3 GB file. Stable through three sequential requests totalling 145 K prompt tokens.

Practical reading:

- **100 K context works on a 16 GiB M4** with this model at IQ2_XXS + Q2_0 engram, provided the wired limit is 14 GiB and nothing else of size is running. It is not a comfortable configuration: free RAM is measured in megabytes and swap is permanently in use.
- **`-ctk q8_0 -ctv q8_0` would buy ~1.5 GiB** of headroom at 100 K (halving the 3.1 GiB KV) and, per §9.5 point 4, costs nothing in speed on this build because the FA kernel is not in play anyway. Untested here, but it is the obvious next lever if 128 K is the goal.
- **128 K is arithmetically close but not demonstrated**: 131,072 tokens needs ~4.2 GiB of KV versus the ~3.1 GiB that fits, so it would require KV quantisation plus accepting zero headroom.

### 9.9 Real agent session at 96 K: where the time actually goes (2026-12-15)

Configuration in force: engine `~/.llama/engines/llama-server-b13171/` (b13171, `88405c1af`), launched by `~/.llama/serve-qwen4-33b.sh` as

```
-m Qwen4-33B-A3B-Pruned-IQ2_XXS.gguf --ple engram/Qwen4-35B-A3B-engram-Q2_0.gguf_file
-ngl 99 -c 102400 -ctk f16 -ctv f16 -fa on -t <P-cores> -b 2048 -ub 512 -np 1
--jinja --spec-type draft-mtp --spec-draft-n-max 3 --alias qwen4-33b-a3b
```

with `iogpu.wired_limit_mb = 14336`. Clients (`~/.config/opencode/opencode.json`, `~/.config/little-coder/models.json`) cap context at 96,000 and output at 16,384.

The session is an OpenCode "Greeting" session, 23:00:20–23:22:00, four user turns and five assistant turns, model `llamacpp/qwen4-33b-a3b`. Every figure below is a llama-server `print_timing` line from `~/.llama/logs/qwen4-33b.log` — server-side, not client wall clock.

| turn | prompt tokens | prefill | prefill time | decode tokens | decode rate | MTP acceptance |
|---|---:|---:|---:|---:|---:|---:|
| "hello" | 14,749 | 164.6 t/s | 89.6 s | 65 | 16.3 t/s | 35.5% |
| "how does a MOSFET work?" | 27 | 39.1 t/s | 0.7 s | 3,225 | 15.9 t/s | 35.5% |
| "do mosfets suffer from leak?" | 27 | 43.2 t/s | 0.6 s | 1,429 | 14.2 t/s | 27.4% |
| "what happens above breakdown voltage?" | 159 | 93.2 t/s | 1.7 s | 10,880 | 15.9 t/s | 28.8% |
| follow-up after tool call | 11,570 | 161.6 t/s | 71.6 s | 745 | 17.7 t/s | 38.8% |

Three findings the controlled benchmarks did not show.

**1. The agent's own system prompt dominates first-token latency.** The 14,749-token prompt (tool schemas + instructions) took **89.6 s** to prefill; the reply that followed was 65 tokens in 4.0 s. End to end, saying "hello" cost 98 s. In agentic use the binding cost is prefill, not decode — which is precisely the axis §9.4's 2.6× advantage improves.

**2. Real decode is 14–18 t/s, not the 19.5–22.8 t/s of the isolated tests.** Two causes: contexts of 3–11 K put more work through the CPU attention path every step (§9.5), and MTP acceptance collapses on prose — 82% on repetitive code, **27–39%** here.

**3. MTP is a net loss on prose.** Same prompt both ways (free-form MOSFET explanation, 256 tokens, temp 0.7, `cache_prompt: false`):

| speculation | decode | wall |
|---|---:|---:|
| `--spec-type draft-mtp --spec-draft-n-max 3` | 21.15 t/s | 17.8 s |
| none | **22.80 t/s** | **11.5 s** |

−7% decode and +55% wall time. The MTP head earns its keep only where output repeats its input (code edits, refactors: 82% acceptance, +40%). For chat and agent work the flag should be dropped from the serve script.

Memory while the engine was resident and had just processed a 14.7 K prompt:

```
wired   14.64 GiB of a 14,336 MiB cap
free    55 MB
swap    4.9 GB in use (macOS grew the swap file past its initial 2 GB)
```

After unload: wired 1.40 GiB, free 2.79 GB, swap 909 MB. The engine costs the whole machine while it runs — 96 K is an analysis configuration, not a background resident.

Client-side session totals: 27,006 input tokens, 16,347 output tokens across 21.7 minutes.

### 9.10 64 K is the cap with vision disabled (2026-12-21)

The §9.8–§9.9 configuration ran with the Unsloth vision projector always loaded and a 96–102 K context allocation, which thrashed the 16 GiB host. Two changes on 2026-12-21 give a stable operating point: drop the projector and cap the engine at 64 K.

- **Projector cost:** `~/.llama/models/qwen4-33b-pruned/mmproj-F16.gguf` — **Unsloth's `mmproj-F16` from the upstream Qwen4-35B-A3B repo; it works with the pruned checkpoint** (the prune only removed routed experts) — is **858 MiB on disk** (899 MB decimal) and **~1.1 GB of GPU memory** once loaded (script estimate; the wired budget is Metal, so this comes straight out of KV/context headroom).
- **KV budget:** at ~33 KiB/token (§9.8), 32,768 ctx costs ~1.06 GiB and 65,536 ctx costs ~2.06 GiB. Removing the projector frees ~1.1 GB, which buys roughly **~32 K extra tokens of KV headroom** — enough to move from 32 K to **64 K** in the same 14,336 MiB wired budget.
- **96 K/102 K is still not viable without the projector:** the 96 K attempt with mmproj allocated 16.3 GB and 3.8 GB swap and decoded at ~5 tok/s. Without mmproj it would still be ~15.2 GB, over the 14 GiB wired cap — so removing vision does not make 96 K safe. **64 K (65,536) is the cap.**
- **Verified boot (2026-12-21):** `~/.llama/serve-qwen4-33b.sh` with `CTX=65536` and mmproj omitted → pid 2848, `/props` `n_ctx = 65536`, `/health` ok, model loaded in ~16 s, process cmdline has no `--mmproj`, log has no "loaded multimodal model" line for the run, RSS 3.2 GB (Metal wired not in RSS). Host at idle after load: memory_pressure free 5%, swap 1.15 GB used. **Throughput at 64 K was not benchmarked** — only the boot/fit is verified.
- **Configuration now in force:**
  - `~/.llama/serve-qwen4-33b.sh`: `CTX="${CTX:-65536}"`; mmproj not passed by default; `MMPROJ=1` re-enables `--mmproj` + `--image-min-tokens 1024` (use `CTX=32768` with it). Image input is therefore unavailable in LearnHarness visualMaker/pdfReader and opencode while disabled.
  - `~/.config/opencode/opencode.json`: `qwen4-33b-a3b` `limit.context` 96000 → **65536** (output stays 16384).
  - `~/Library/Application Support/LearnHarness/data/settings.json`: model/override `context` 32768 → **65536**; `compaction.thresholdTokens` 32000 → **55705** (85% of 65536); `maxTokens` 8192.
  - `~/.config/opencode/dcp.jsonc`: comment only (20%/60% resolve against the 64 K limit).
- **Incident note (why client config must match the engine):** when the engine was reverted to 32,768 while `opencode.json` still declared 96,000, OpenCode compacted at ~33% "used" (32 K of the claimed 96 K) after llama.cpp rejected a 35,959-token request with `request (35959 tokens) exceeds the available context size (32768 tokens)`. Any future `CTX` change must update `opencode.json`, LearnHarness `context`/`thresholdTokens`, and the DCP comment together.

## 10. Splash Qwen4-35B-A3B — full 23.4 GB MoE on 16 GB via SSD streaming (2026-12-21)

The previous Qwen4 route (§9) used a **pruned 33B backbone + external Q2_0 engram** on llama.cpp b13171, capped at 64 K without vision. The replacement is the **unpruned Unsloth Qwen4-35B-A3B `UD-IQ2_XXS`** served by **Splash 1.9.1** (`incoai/splash`), which streams the per-layer token embedding (PLE) table and the routed MoE expert store from SSD while keeping the active subset and KV in memory. In client use the user reports it works considerably better than the 33B: same/higher usable context and much less overthinking. The GitHub setup guide that supplied the hero flags is credited below.

### 10.1 Configuration in force

| Component | Value |
|---|---|
| Engine | Splash **1.9.1** arm64-macos26 at `~/.local/opt/splash/splash-1.9.1-arm64-macos26` (native `engine/splash`, Python launcher `install/launcher.py serve`), OpenAI-compatible on **:8082**. Managed by `~/.llama/serve-splash-qwen4-35b.sh` / `local-engines` supervisor; never started by hand. |
| **macOS floor** | Splash is a **macOS 26.4-or-newer, Apple-silicon-only** engine. Upstream README: the desktop app is "for an Apple M3 or newer on macOS 26.4 or later"; `docs/package.md`: "The installer requires an Apple Silicon Mac on macOS 26.4 or newer", and the published runtime archive is `splash-<version>-arm64-macos26.tar.gz`. Our install dir `splash-1.9.1-arm64-macos26` is exactly that macOS-26 build — there is **no artifact for older macOS**, so a Mac on macOS 15.x (Sequoia) or 26.0–26.3 cannot run Splash at all: the installer refuses, and there is nothing older to fall back to. Check `sw_vers -productVersion` (and the chip generation, `system_profiler SPHardwareDataType`) before recommending Splash on an unknown Mac; on a host below the floor the §9 llama.cpp route is the only option. |
| Model | Unsloth **Qwen4-35B-A3B-UD-IQ2_XXS**, two split GGUFs in `~/.llama/models/qwen4-35b-iq2xxs/`: `...-00001-of-00002.gguf` **11,876,524,128 B** + `...-00002-of-00002.gguf` **11,520,258,240 B** = **23,396,782,368 B (23.40 GB decimal / 21.79 GiB)**. Shard 2 holds `per_layer_token_embd.weight` `[128, 160003584]`, type 20 `IQ4_NL` — the PLE n-gram table is **included**, unlike the pruned 33B setup that needed an external engram. |
| Draft | `incoai/Qwen4-35B-A3B-DFlash2` from HF cache `.../models--incoai--Qwen4-35B-A3B-DFlash2/snapshots/c5a9152602aa9af9165e518f1df3aa09688217fe` (`model.safetensors` 790,326,328 B + `config.json`). |
| Vision | Reuses `~/.llama/models/qwen4-33b-pruned/mmproj-F16.gguf` (899,283,200 B, ~858 MiB; Unsloth `mmproj-F16`). Vision profile only. |
| Offload / memory log | "Weights loaded in 2.45 s" (mapped/streamed, not all resident). PLE: **10,986 MiB stays on SSD**, row cache **524,288 rows in 61 MiB**, 32 readers. Routed experts: **5,902 of 10,240 slots (57%) in 5,118 MiB**, store 5,398 MiB in 3 chunks; `--expert-memory 5400M` sets the whole store and gives none back. KV kept in memory; SSD cache off. Runtime precision from log: weights original, KV **nvfp4**, cached states int8, activations **bf16**. |
| Memory requirement | Automatic expert memory (~8.4 GB store) fails Splash's preflight: `not enough free memory to start (1512 MiB reclaimable, 1638 MiB protected for macOS, system pressure warning)` (also failed mid-prefill with 968 MiB reclaimable). With `--expert-memory 5400M` it reaches `Ready` in ~10 s from process launch. Host after the benchmarks below: `memory_pressure` **19% free**, swap **599 MB / 2048 MB** used. |
| Profiles (one at a time on :8082) | **standard** `splash/qwen4-35b-iq2xxs` / served `local/qwen4-35b-iq2xxs`: `--max-context 131072 --language-only` (text only). **vision** `splash/qwen4-35b-iq2xxs-vision` / served `local/qwen4-35b-iq2xxs-vision`: `--max-context 65536 --mmproj ~/.llama/models/qwen4-33b-pruned/mmproj-F16.gguf`. `/v1/models` reports `context_length` 131072/65536; standard shows `vision:false`, `input_modalities:["text"]`; vision test returned `red` for a 64×64 red PNG (prompt 101 tokens, completion 2) and advertised `input_modalities:["text","image","pdf"]`. |

Launch parameters (standard profile; from the repo's guide, adapted to local files):

```sh
cd ~/.local/opt/splash/splash-1.9.1-arm64-macos26
./python/bin/python3 install/launcher.py serve \
  --model local/qwen4-35b-iq2xxs \
  --model-dir "$HOME/.llama/models/qwen4-35b-iq2xxs" \
  --draft-model "$HOME/.cache/huggingface/hub/models--incoai--Qwen4-35B-A3B-DFlash2/snapshots/c5a9152602aa9af9165e518f1df3aa09688217fe" \
  --language-only \
  --served-model-name local/qwen4-35b-iq2xxs --announce-served-name \
  --max-concurrent-requests 1 --reasoning-effort none \
  --kv-format nvfp4 --state-format bf16 --ple-memory 64M --max-cache-disk 0 \
  --expert-memory 5400M --max-context 131072 --port 8082
```

Vision profile swaps `--language-only` for `--mmproj "$HOME/.llama/models/qwen4-33b-pruned/mmproj-F16.gguf"`, uses `--max-context 65536` and `--served-model-name local/qwen4-35b-iq2xxs-vision`; both wrappers are `~/.llama/serve-splash-qwen4-35b.sh` (`SPLASH_PROFILE=vision` for the second) and share port 8082 so the supervisor stops one before starting the other.

Client configuration:

- **OpenCode 2.1.4** — `~/.config/opencode/opencode.json` default `model: "splash/qwen4-35b-iq2xxs"`; provider `splash` base URL `http://127.0.0.1:8082/v1`; model `qwen4-35b-iq2xxs` (modelID `local/qwen4-35b-iq2xxs`) context **131072**, output **16384**, text only; model `qwen4-35b-iq2xxs-vision` (modelID `local/qwen4-35b-iq2xxs-vision`) context **65536**, output **16384**, input text+image; both advertise tools/reasoning. `llamacpp/qwen4-33b-a3b` remains on :8081 at context 65536/output 16384. Global `compaction: {auto:true, keep:{tokens:8000}}` and `experimental.background_compaction: true`; DCP `compress.minContextLimit: "20%"`, `maxContextLimit: "60%"` resolve against the selected model's `limit.context`. `~/.config/opencode/plugins/local-engines/index.ts` supervises the three engines (one resident at a time) and distinguishes the two shared-port Splash profiles by `/v1/models` served ID plus process `--max-context=131072` / `=65536` / llamacpp `--alias`.
- **LearnHarness** — `~/Library/Application Support/LearnHarness/data/settings.json`: custom provider base URL `http://127.0.0.1:8082/v1`, keyless; models `local/qwen4-35b-iq2xxs` (context 131072) and `local/qwen4-35b-iq2xxs-vision` (context 65536); overrides for both: `maxTokens: 8192`, `context` as above, `reasoning: true`. `models.strong` and `models.cheap` both use `local/qwen4-35b-iq2xxs` with `thinkingLevel: low`; `models.vision` uses `local/qwen4-35b-iq2xxs-vision`. `compaction.thresholdTokens: 111411` (85% of 131072). The engine is launched with `--reasoning-effort none`; Splash logs "thinking off" regardless of the client's low/true label.

### 10.2 Controlled benchmark — 128 K standard profile

Method: streamed `POST /v1/chat/completions` on the resident standard profile, `temperature 0`, `max_tokens 128`. Prompt = unique nonce + repeated `" the"` filler + "write about 100 words of plain prose about the ocean". TTFT is request start to first non-empty content; decode = output tokens / (wall − TTFT). Splash's own server log agreed with TTFT (23.4 s, 0.3 s, 143.9 s).

| prompt tokens | cached tokens | TTFT | prefill tok/s | output tokens | total wall | steady decode tok/s |
|---:|---:|---:|---:|---:|---:|---:|
| 8,250 | 0 | 23.46 s | **351.7** | 118 | 28.42 s | **23.8** |
| 8,250 (same prompt repeated) | 8,224 | 0.30 s | effective cached | 105 | 4.25 s | **26.6** |
| 49,557 | 0 | 143.99 s | **344.2** | 124 | 148.71 s | **26.3** |

- **Prefill is the good number and it barely decays:** 351.7 tok/s at 8.25 K vs 344.2 at 49.6 K (**−2% for 6× the prompt**). A cold 49.6 K prompt is 95% of the 148.7 s wall time — first-token latency, not decode, is the cost of long prompts.
- **Older 96 K-profile validation (same model/flags):** 49,531 cold tokens TTFT 149.0 s (**332 tok/s**); 89,687 tokens with 49,504 cached TTFT 128.8 s (**~312 tok/s** over the remaining ~40 K); 49,537-token repeat with 49,504 cached TTFT 0.7 s. So 89.7 K prompt tokens have been exercised end-to-end; **full 128 K prompt was not tested**.
- **Decode depends strongly on output predictability:** steady free prose is **~26 tok/s**; short/repetitive outputs run higher (Splash log: 50.6 tok/s on 10 tokens, 77.5 tok/s on 21; earlier 51–80-token repetitive outputs 73.6–75.9 tok/s). Live LearnHarness warm turns report 31–38 tok/s server-side decode on mixed prose+tools. Do not quote 70+ as a normal decode rate for prose.

### 10.3 LearnHarness chat telemetry — 33B vs 35B

Source: `~/Library/Application Support/LearnHarness/data/chats/*.json` (Dec 15–21, 2026), local-custom assistant turns only. 33B = `qwen4-33b-a3b` in chats "hello" and "Basics of trade…" (Dec 15/20); 35B = `local/qwen4-35b-iq2xxs` in that chat's last turn and chat "teach me these topics…" (Dec 21). Success = `stopReason` `stop`/`toolUse`; "warm" = prefix-cache reuse >50% of prompt. This is a small, non-controlled sample (2 chats per model, different topics), so read it as a direction plus concrete failure evidence, not a benchmark mean.

| metric | Qwen4-33B-A3B (llama.cpp) | Qwen4-35B-A3B (Splash) |
|---|---:|---:|
| local assistant calls | 23 | 9 |
| successful (`stop`/`toolUse`) | 11 | 7 |
| failures / aborted | 11 errors + 1 aborted | 2 errors, 0 aborted |
| error breakdown | **8 output-limit errors** (`The model hit an output limit…`), 2 HTTP 400 `reasoning_effort "medium" is not supported…`, 1 ECONNREFUSED :8081 | 2 ECONNREFUSED :8082 (0.0 s, before the engine was launched); **0 model/context errors** |
| warm prefix-cache turns | 7 | 5 |
| warm wall output rate, median | 17.1 tok/s | **28.5 tok/s (+67%)** |
| warm aggregate output rate | 16.4 tok/s | **28.5 tok/s (+74%)** |
| output tokens per successful turn, mean (median) | 1,373 (548) | **259 (307)** |
| output tokens range | 73 – **10,109** | 131 – 356 |
| thinking text across successful turns | **51,698 chars**; max **42,481** in one turn | **0** |

The 33B "overthinking" is literal in these records: one turn (Dec 20) emitted **10,109 output tokens** (42,481 chars of thinking) over **640.2 s**, driving the prompt to ~30 K; the next attempts then produced **eight consecutive 1-token/8192-token output-limit errors** while the claimed context was 96 K, spending **1,137.6 s** in those eight failed calls before the client/config was fixed (§9.10). The 35B has no thinking blocks at all in these chats and no context-limit errors.

35B "teach me…" session, per turn (LearnHarness wall time includes prefill; TTFT/decode from Splash log; wall output rate = output/wall):

| prompt tokens | cached | output | LearnHarness wall | Splash TTFT | server decode tok/s | wall output tok/s |
|---:|---:|---:|---:|---:|---:|---:|
| 9,037 | 0 | 131 | 33.1 s | 28.8 s | 30.9 | 4.0 |
| 9,224 | 9,024 | 152 | 5.0 s | 1.0 s | 37.8 | 30.1 |
| 9,438 | 9,216 | 181 | 6.5 s | 1.1 s | 33.4 | 27.9 |
| 9,691 | 9,408 | 307 | 10.1 s | 1.3 s | 34.9 | 30.4 |
| 10,068 | 9,664 | 356 | 12.5 s | 1.8 s | 33.3 | 28.5 |
| 10,494 | 10,048 | 344 | 12.9 s | 1.9 s | 31.1 | 26.7 |

Cold-start pattern: the first prompt (9,037 tokens) costs 28.8 s TTFT / 33.1 s wall; every later turn reuses 9.0–10.0 K cached tokens, brings TTFT down to **1.0–1.9 s**, and finishes in 5–13 s. The other 35B cold turn (19,725-token prompt in the trade chat) took 74.8 s wall, TTFT **63.7 s** (310 tok/s prefill), 343 output tokens, 31.2 tok/s decode. That matches §9.9's lesson: **prompt prefill, not generation, dominates cold turns**; Splash's ~2× prefill over the 33B is what makes agentic use feel fast, though this session's small warm sample is not a full distribution.

### 10.4 Notes and limits of §10

- **macOS floor:** Splash does not run on macOS versions that are too old — the engine requires **macOS 26.4 or newer** on Apple silicon (Apple M3 or newer for the desktop app), and the archive we installed (`splash-1.9.1-arm64-macos26`) is built for that target. There is no macOS-15 / macOS-26.0–26.3 build to install, so on an older Mac this whole section is unreachable and §9's llama.cpp route is what remains. The M4 host this report was written on is above the floor; the report does not test the boundary itself.
- Config-wise this engine is **Splash**, not llama.cpp; the report's earlier llama.cpp b11425/b13171 comparisons are not engine-identical.
- The guide used is for a **16 GB M6 Mac mini**; this is a **16 GB M4** and the same flags are used with the smaller 5400M expert budget. The 128 K profile is configured but only up to **49,557 prompt tokens** was benchmarked on it; 89,687 tokens was validated on the earlier 96 K profile. Full 128 K and long-running stability (> one session) are unverified.
- Vision is boot-verified only at 64 K with a tiny red-image probe; no image-quality or long-context-vision benchmark.
- Splash's memory reserve check is sensitive to host reclaimable memory: with the automatic expert store it failed both at bootstrap and mid-`maximum_prefill`; after boot the host is left with ~19% memory-pressure headroom and ~0.6 GB swap in use after the benchmarks. Unload it before other large apps; the supervisor owns switching.

## 11. Caveats

- Single machine, batch-1, greedy decoding; all figures are medians of 2 runs unless the log provides a distribution.
- `peak_memory` (MLX allocator) and ioreg GPU MiB are different metrics; cross-runtime memory comparisons are approximate.
- Token counts differ slightly by tokenizer (2,005 GGUF vs 1,989 MLX for the same filler prompt).
- The oMLX *binary* was not benchmarked; §5/§7 extrapolate from mlx-lm (its engine) + published oMLX documentation/reviews.
- Log-based session analysis (§3) covers 59 timed request pairs; prompt text is not recorded by llama-server, so individual sessions are matched by shape (prompt size, generation length, position), not by content.
- §8A data is production-log telemetry (2026-12-10), not a controlled sweep: long-context prefill/decode rates are quoted with their slot/cache state because contention (other slot prefilling, mem captures) moves them by up to an order of magnitude; task→session matching uses slot-params signatures and DB timestamps as in §3.
- §9's MoE numbers are single timed `/completion` requests rather than medians of 2, on a machine at 96% of its wired cap with swap active — treat them as ±5%. Prefill was reproduced across 6 configurations (210–237 tok/s), decode across 7 (§9.4 table), so the 2.6× / 2× ratios are robust even though individual figures are single-run.
- §9 context behaviour above 8 K was verified on 2026-12-15 (§9.8, up to 96,926 tokens at a 14 GiB wired limit), so the earlier "untested above 8 K" caveat is superseded; §9.5's predicted steep decay did not occur. What remains unverified is 128 K, and whether the 14 GiB configuration stays stable over hours rather than three requests.
- §9.8's memory figures come from `vm_stat` sampling after each request, not a continuous poller; transient peaks during prefill are not captured.
- §9 used llama.cpp b13171 (`~/.llama/engines/llama-server-b13171/`), not the b11425 used for §1–§8A; b11425 has no `--ple`/`--shard` and cannot load this model at all, so the two halves of this report are not engine-identical.
- §9.9 is a single real session (4 user turns, 5 assistant messages, one user, one workload mix). The prefill/decode rates are server-side `print_timing` values and therefore exact for those requests, but the mix is not a distribution and should not be read as an average agentic workload.
- §9.10 (2026-12-21) is a boot/fit verification only: 64 K text-only loads cleanly, but no prefill/decode benchmark was run at 64 K, and the "96 K would still be ~15.2 GB without mmproj" figure is arithmetic from the 16.3 GB measured with mmproj minus 1.1 GB, not a re-run.
- The §9.9 memory sample (14.64 GiB wired, 55 MB free, 4.9 GB swap) was taken with the engine resident after a 14.7 K-token prefill, not during a continuous poll; the post-unload figures (1.40 GiB wired, 909 MB swap) are the same machine minutes later.

## Appendix — artifacts

- Sweep dir: `/private/var/folders/r8/v_82j38n57q1h93yjmcwb8bh0000gn/T/opencode/sweep/` (`results.txt`…`results5.txt`, `results_mlx.txt`, `results_mlx2.txt`, `results_mlx_longdec.txt`, `bench_one.py`, `bench_mlx.py`)
- MLX model copy (8.2 GB): `…/sweep/gemma4-12b-qat-mlx/` — note this is in a temp directory macOS may purge; move it to keep it. `model-mtp.safetensors` name restored after benchmarking (mlx-lm refuses to start with it present under that name).
- Engines: `~/.llama/serve-gemma12b.sh` (:8008), `~/.llama/serve-qwen27b.sh` (:8090); logs in `~/.llama/logs/`.
- §9 artifacts: model + engram + loader in `~/.llama/models/qwen4-33b-pruned/` (`Qwen4-33B-A3B-Pruned-IQ2_XXS.gguf`, `engram/Qwen4-35B-A3B-engram-Q2_0.gguf_file`, `serve.sh`, `BENCH.md`, `STATE.md`, `serve-mtp3-final.log`); engine `~/.llama/engines/llama-server-b13171/` (b13171, side-by-side with the b11425 engine); server on :8081.
- §10 artifacts: Splash `~/.local/opt/splash/splash-1.9.1-arm64-macos26/`; `~/.llama/serve-splash-qwen4-35b.sh` + `~/.llama/serve-splash-qwen4-35b-vision.sh`; model dir `~/.llama/models/qwen4-35b-iq2xxs/` (symlinks to the two `Qwen4-35B-A3B-UD-IQ2_XXS-0000{1,2}-of-00002.gguf` files in `~/Downloads/`); logs `~/.llama/logs/splash-qwen4-35b.log` and `splash-qwen4-35b-vision.log`; fresh benchmark script `/tmp/bench_splash.py` (recreated 2026-12-21; output in this report §10.2); LearnHarness chat JSONs under `~/Library/Application Support/LearnHarness/data/chats/`; engine manager `~/.config/opencode/plugins/local-engines/index.ts`; config backups `~/.llama/*.bak-20261221-*` and LearnHarness `settings.json.bak-20261221-185347`.

## Sources (§10 — Splash setup and guide)

- **Barty-Bart, local-ai-resources — "Qwen 4 16GB Mac mini" guide (2026-12-20)**: https://github.com/Barty-Bart/local-ai-resources/tree/main/youtube/2026-12-20-qwen-4-16gb-mac-mini — source of the Splash profile flags (`--language-only --max-concurrent-requests 1 --reasoning-effort none --kv-format nvfp4 --state-format bf16 --ple-memory 64M --max-cache-disk 0`), the expert-memory tuning profile, and the Unsloth Qwen4-35B-A3B + DFlash2 recipe adapted here. The guide's measured profiles (on a 16 GB M6 Mac mini with the 29.84 GB `UD-IQ4_XS` model) are not our numbers; our bench uses `UD-IQ2_XXS` at 5400M expert memory on a 16 GB M4.
- Incoai Splash project/releases (engine 1.9.1 used here): https://github.com/incoai/splash — the **macOS floor** cited in §10.1/§10.4 comes from that repo's `README.md` ("for an Apple M3 or newer on macOS 26.4 or later") and `docs/package.md` ("The installer requires an Apple Silicon Mac on macOS 26.4 or newer"; runtime archive named `splash-<version>-arm64-macos26.tar.gz`), fetched 2026-12-23.

## Sources (oMLX SSD-tier claims, §7)

- oMLX project README (two-tier hot RAM / cold SSD KV, safetensors blocks, restore after restart): https://github.com/jundot/omlx
- "Hot RAM, Cold SSD: How oMLX's Tiered KV Cache Makes an 8 GB Mac Act Bigger" — https://www.hellodk.io/omlx-tiered-ssd-cache
- "oMLX on Apple Silicon in 2026" (FAQ: weights must fit in unified memory in full): https://runaihome.com/blog/omlx-apple-silicon-llm-inference-review-2026
- "oMLX on Apple Silicon: What the SSD KV Cache Actually Buys Coding Agents" (same correction): https://contracollective.com/blog/omlx-apple-silicon-ssd-kv-cache-local-inference-2026
