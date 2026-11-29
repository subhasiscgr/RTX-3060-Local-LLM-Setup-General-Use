# Qwen3.8-Flash-Next "Gyro-M" — current implementation

**Host:** `cachyos-subhasis` (Gigabyte Q570M D3H, i5-11400, 48 GB, RTX 3060 12 GB)
**Document written:** 2026-11-22, from the live process, its config, and its startup log.
**Live config:** `~/.local/state/strata/launch/gyro-m-128k.json`
**Live log:** `~/.local/state/strata/launch/gyro-m-128k.engine.log`
**Start/stop wrapper:** `/mnt/llm/run-gyro-m.sh`

Everything below was read from the running engine (`/v1/models`, `/v1/status`,
`/proc/<pid>/environ`, the engine log) or from the files named. Values that were
measured in an A/B are marked with the measurement; values that are engine defaults
are marked as such. Nothing here is inferred from documentation alone.

---

## 1. Hardware and OS

| Item | Value |
|---|---|
| OS | CachyOS, kernel `7.3.5-2-cachyos`, x86-64 |
| CPU | 11th Gen Intel Core i5-11400, 6 cores / 12 threads, 2.6 GHz base, 4.4 GHz max |
| RAM | 46.8 GiB usable (48 GB), **upgraded from 31.1 GiB on 2026-11-22** |
| Swap | 8 GiB zram (`/dev/zram0`, prio 100) + 8 GiB `/mnt/llm/swapfile` (prio 40) |
| GPU | NVIDIA GeForce RTX 3060, 12,288 MiB, driver 620.73.04, compute capability 8.6 (sm_86) |
| GPU clocks | 210 MHz idle (P8) → 1,912 MHz boost (P2), 7,301 MT/s memory, 170 W limit |
| GPU link | PCIe 4.0 ×16 (probe measured 7.1 GB/s host→device) |
| Firmware | F12d, `BootCurrent: 0003`, `BootOrder: 0003,0005,0004,0006,0000` |
| Model storage | `/mnt/llm` (NVMe), GGUF 91,965,774,272 B ≈ 86 GiB, pack 32 GiB |

Note on the boot order: `0003` (CachyOS rEFInd) is first. The nv-uefi-unlocker loader
(`0004`) was demoted to manual on 2026-11-22 — see §9.

---

## 2. Model

**File:** `/mnt/llm/strata-data/models/Gyro-M/Qwen3.8-Flash-Next-Gyro-M-TQ2_0.gguf`
(86 GiB, sha256 `7aa36d15…20feb5f`, verified by `run-gyro-m.sh hash`)
**Pack:** `/mnt/llm/strata-data/packs/gyro-gyro-m` (32 GiB, expert blobs, largest 1.31 MB)
**Served name:** `qwen3.8-flash-next-gyro-gyro-m`
**Parameters:** ~125B total, sparse MoE — ~10 of 512 experts active per token.

GGUF metadata, read directly from the file header:

```
qwen4exp.block_count                         = 48
qwen4exp.context_length                      = 262144     (trained window)
qwen4exp.embedding_length                    = 2560
qwen4exp.embedding_length_per_layer_input    = 160        (PLE)
qwen4exp.attention.head_count                = 24
qwen4exp.attention.head_count_kv             = 2          (GQA, 12:1)
qwen4exp.attention.indexer.head_count        = 4
qwen4exp.rope.dimension_count                = 64
qwen4exp.rope.dimension_sections             = [11, 11, 10, 0]
qwen4exp.rope.freq_base                      = 10000000.0
qwen4exp.expert_count                        = 512
qwen4exp.expert_used_count                   = 10
qwen4exp.expert_feed_forward_length          = 640
qwen4exp.expert_shared_feed_forward_length   = 640
```

Quantisation: experts in **TQ2_0** (APR pack, Hadamard-folded, block 128); token
embedding **Q8_0**; attention/output head **Q5_K** ("experimental native Q5_K head,
675,430,400 bytes"); hyper-connection projections **Q8_0** (0.63 GiB).

Because the model declares `context_length = 262144`, the 131,072-token window in use
is inside the trained range — no rope scaling beyond spec.

---

## 3. Software stack

| Component | Version |
|---|---|
| Strata CLI / terminal | `strata 0.2.15` (build 0.1.61, Python 3.12.15) |
| Strata engine | `0.1.60-linux-x86_64-cuda-cuda13` |
| Launch profile | `launch-gyro-m-128k` (`STRATA_RUNTIME_PROFILE`) |
| Expert routing profile | `~/.local/share/strata/terminal/0.1.61/data/expert-profile.bin` (24,576 ranked pairs) |
| Client | OpenCode, provider `strata` → `http://127.0.0.1:8085/v1` |

---

## 4. Launch configuration (exact)

`/mnt/llm/run-gyro-m.sh start` runs, with `set -euo pipefail`:

```sh
STRATA_ROUTE_TAIL_SKIP=7 strata launch \
  --model-path "$MODEL" --model gyro-m --family gyro \
  --data-dir "$DATA" \
  --context 128k --kv int8 \
  --vision cpu --drafting off --mtp off \
  --tune skip --access local --port 8085 \
  --yes --no-tui
```

`--context 128k` creates the launch identity `gyro-m-128k`, which persists the resolved
engine command line in `gyro-m-128k.json`. That file, not the script, is the authoritative
record — `strata launch` re-uses it, and only `user_args` survives an arbitrary relaunch.

**Resolved engine argv (live process):**

```
--pack /mnt/llm/strata-data/packs/gyro-gyro-m
--native /mnt/llm/strata-data/models/Gyro-M/Qwen3.8-Flash-Next-Gyro-M-TQ2_0.gguf
--ple-gguf /mnt/llm/strata-data/models/Gyro-M/Qwen3.8-Flash-Next-Gyro-M-TQ2_0.gguf
--expert-profile ~/.local/share/strata/terminal/0.1.61/data/expert-profile.bin
--expert-cache auto
--prefill auto
--spec 4
--max-context 131072
--kv int8
--kv-resident 32768
--conversation-cache-mib 4096      # user_args
--conversation-cache-slots 2       # user_args
```

`user_args` (the only part that survives a re-plan):

```json
["--conversation-cache-mib", "4096", "--conversation-cache-slots", "2"]
```

**Environment of the live engine process** (from `/proc/<pid>/environ`):

```
STRATA_ROUTE_TAIL_SKIP=7
STRATA_RUNTIME_PROFILE=launch-gyro-m-128k
STRATA_NO_ACQUIRE=1
CUDA_DEVICE_ORDER=PCI_BUS_ID
CUDA_VISIBLE_DEVICES=0
CUDA_DISABLE_PERF_BOOST=1
CUDA_PATH=/opt/cuda
GGML_NO_BACKTRACE=1
VIRTUAL_ENV_DISABLE_PROMPT=1
```

`STRATA_PREFILL_CPU_SHARE` is deliberately **unset** — see §7.4.

---

## 5. Runtime decisions the engine made at startup

Taken from the startup block of `gyro-m-128k.engine.log` (session started 2026-11-22
18:55:24). These are the engine's own choices from `auto` flags and the hardware.

### 5.1 Memory guard

```
memory guard: limit 46.8 GiB (source: meminfo), current 4.0 GiB,
              available 42.7 GiB, floor 2560 MiB
```

The guard scales with installed RAM, not a constant. The 2,560 MiB floor is the
reserve the engine will not spend on caches.

### 5.2 Expert arena — host-resident

```
expert arena read through the file cache
expert arena: cudaHostRegister PORTABLE ok;
              MAP_HUGETLB unavailable (needed 15301 2 MiB pages, vm.nr_hugepages=0);
              transparent huge pages on for every mapping (THP always)
loaded 29.88 GiB at 1.81 GiB/s
```

The entire 29.88 GiB expert set now fits in host RAM (it did not on the 31 GiB box,
where prefill was NVMe-bound: 961 GB read in 53 min, ~30 major faults/token). This is
the single largest change of 2026-11-22 and the reason the "file set does not fit the
page cache → 77.7 GB read per 32768-token prompt" warning no longer appears.

`vm.nr_hugepages=0` — huge pages are **not** explicitly reserved; THP is relied on.
Reserving ~15,301 × 2 MiB pages (30 GiB) is the obvious untried optimisation.

### 5.3 Expert cache — GPU residency

```
expert cache auto: 5.74 GiB free, 700 MiB reserved (+0 MiB draft head,
                   +256 MiB post-cache allocations) -> 3955 slots
expert cache 3955 slots, 4.81 GiB of VRAM; policy PROFILE, ranked by routing
frequency, no eviction
pre-filled 3955 of 3955 slots from the profile in 0.3 s (18173 MB/s); slot 0 verified
R4 hit path ON - resident experts are computed on the GPU
token graph hit path: 3955 resident experts, decided on the device
```

- Policy is **PROFILE** (frequency-ranked from the 24,576-pair profile), not LRU, and
  **no eviction** — a slot once filled stays.
- The GPU computes resident experts; the engine warns this rounds differently from the
  CPU path, so replies can differ slightly from a cache-less run (parity suite:
  `bench/results/2026-09-27-cache-parity`).
- Effective decode expert-cache hit rate observed: **46–50%** (e.g. 181 hits / 366
  lookups), with ~3% more read over PCIe.

### 5.4 K/V — streamed, pinned in host RAM

```
KV streaming: 32768 of 131072 cells per QSA layer in VRAM, the K/V in 1.55 GiB of pinned RAM
KV streaming: 96.30% of 4536 block reads hit VRAM, 0.7 MiB read from RAM
```

- KV cache is **int8** (`--kv int8`).
- 32,768 of 131,072 cells per layer are resident in VRAM; the rest live in 1.55 GiB of
  **pinned host RAM** and cross PCIe on demand.
- This replaced `--kv-grow` at 128k (the two are mutually exclusive; the planner chose
  streaming). Consequence: contexts past ~32k pay a growing per-token PCIe cost.
- Measured hit rate so far is 96.3%, i.e. most reads stay in VRAM; the RAM tier is a
  spill, not the common path.

### 5.5 Prefill kernels and chunking

```
NVIDIA: --prefill auto may take chunks up to 32768 (STRATA_NV_CHUNK=0 keeps 8192, =16 keeps 16384)
prompt kernels: chunks of 3584 tokens or more run 48 of 48 layers on the fused kernels;
                shorter chunks run 48 on the FP16 path
prompt chunk auto: 11520 tokens, a 512-slot ring
the prompt path borrows 3749 CUDA0 cache slots (4.56 GiB)
```

- 3,584 tokens is the fused-kernel threshold; `STRATA_PREFILL_STREAM_MIN=N` overrides it.
- Chunk size 11,520 with a 512-slot ring; the prompt path temporarily borrows 3,749 of
  the 3,955 expert-cache slots (4.56 GiB) as scratch, then returns them.

### 5.6 CPU pool

```
CPU pool: 5 workers by default (6 physical cores, 12 logical; bounded by every
          physical core but the host's)
5 pool workers on logical processors 1,2,3,4,5, the host thread on 0 (draining too)
CPU pool tasks/phase: 18 (automatic), participating threads: 6
aux cpus: threads that are neither pool workers nor the host go to CPUs 6
```

SMT siblings 6–11 are left alone by default; the `aux_cpus` tier is off at start.

### 5.7 sm_86 speed switches (all default ON)

```
sm_86 (Ampere): 8 exact speed switches on by default
(STRATA_SM86_PERF=0 turns them off; a switch you set is kept):
ADAPT_LAG CPU_IQ_ALL_EXACT1 SIDE_MIXER ATTN_DAILY GR_UP75 GU_SWIGLU QSA_ROWS B6_MMVQ_ROWS
```

### 5.8 Other startup features

| Feature | State | Log line |
|---|---|---|
| APR pack | on | `Hadamard-folded experts (block 128)` |
| PCIe share | 0.19–0.20 (auto from 7.1 GB/s probe; default 0.55) | `pcie_frac 0.19` |
| PLE (per-layer embedding) | on, direct read | `PLE direct read probe: 23917 rows/s (fine)`, table 320,001,536 rows |
| Hyper-connection Q8 | on, 0.63 GiB | `STRATA_HC_Q8=1` |
| HC split read | staged, verified bit-for-bit | `STRATA_HC_SPLIT=1` disables |
| QSA layer fusion | norm+rope on, attn-gate epilogue off | `strata prefill: QSA layers: …` |
| SSD keepalive | on | one page after 100 ms idle, 60 s after last request (`STRATA_SSD_KEEPALIVE=0` off) |
| Adaptive overlap | off | `not with STRATA_ADAPT_LAG / STRATA_ADAPT_NOWAIT` |
| Adaptive tier | blocking; async tier tried later | `--adapt-async 0` / `STRATA_ADAPT_ASYNC=0` to forbid |
| Route tail skip | **ON at 7** | `STRATA_ROUTE_TAIL_SKIP=7 is ON` |
| Suffix drafts | on (engine-side) | `suffix drafts: 441 windows, 486 of 821 drafts accepted` |
| MTP / draft head | off | `--drafting off --mtp off` |
| Concurrency | 1 serving | `/v1/status` `concurrency: {serving: 1, requested: 1}` |
| VRAM headroom | 701–702 MiB free with everything loaded | `701 MiB of VRAM free` |

Verify windows captured at start-up: 1,2,3,4,5,6,12 tokens, 88.9 MiB of device buffers,
`--lookup-max-t 12`.

---

### 5.9 Vision reader (CPU) — enabled 2026-11-23

The model GGUF has no vision tensors; pictures come from a separate clip/mmproj
projector read by the `strata-vision` companion process. Strata's pinned file for
this family is `mmproj-Qwen3.8-Flash-Next-BF16.gguf` (907,543,008 bytes,
SHA `b1a82259…`). The supplied file is a same-family **F16** build — GGUF v3,
`general.base_model.0.name = Qwen3.8 Flash Next`, `clip.projector_type =
qwen3vl_merger`, projection dim 2560 (matches the model's 2560 embedding), 27
vision layers, width 1152 — but 904,004,128 bytes / SHA `f456cd79…`, so it
matches neither the pinned build nor Strata's unverified-alt pin. It was installed
under the pinned name with a `.done` mark recording its real hash; `gyro` has no
`mmproj_sha256` gate, `resolve_reader()` accepts an existing pinned-path file, and
a hard link also sits beside the model GGUF as a fallback.

Live config (`gyro-m-128k.json`): `vision.gpu = false`, `threads = 6`,
`max_tokens = 300`; engine log confirms
`strata-vision: own tower (qwen3vl_merger, 27 layers, width 1152) loaded in 0.8 s,
on the CPU, 6 threads`. `/v1/status` reports `vision: {enabled: true,
available: true, error: null}`; `/v1/models` now advertises image input, and the
OpenCode client declares `input: ["text", "image"]`.

Measured end-to-end: a 900×300 PNG containing two text lines was read back
verbatim (`VISION TEST 7391 / STRATA CPU READER`) in **7.4 s** wall-clock with
323 prompt tokens (~300 image + 23 text). This is consistent with Strata's own
CPU figure (~3 s at 300 tokens on 8 cores; 6–13 s on 4 threads) given 6 threads
here. VRAM at load was 881 MiB free with 3,790 expert slots — no GPU reader
resident, as intended for a 12 GB card (`GPU_MIN_VRAM_GB = 23.5`).

---

## 6. Optimisations in effect, and what each is worth

| # | Optimisation | Setting | Measured / stated value |
|---|---|---|---|
| 1 | Expert arena in host RAM | implicit (48 GB box) | 29.88 GiB at 1.81 GiB/s; removed the disk-bound prefill regime (280 → 1,290 tok/s prefill for a 26k prompt) |
| 2 | GPU expert cache, profile policy | `--expert-cache auto` → 3,955 slots | 46–50% decode hit rate; 4.81 GiB VRAM |
| 3 | Route tail skip | `STRATA_ROUTE_TAIL_SKIP=7` | +10–20% decode claimed; answers differ slightly; 4,576 skips accumulated |
| 4 | KV streaming to pinned RAM | `--kv-resident 32768` | enables 128k on 12 GB; 96.3% of block reads still hit VRAM |
| 5 | Conversation (parking) cache | 4096 MiB / 2 slots | 74.2% of prompt tokens reused overall; parking ≈ 30.8 KiB/token |
| 6 | Suffix speculative decoding | engine default, `--spec 4` | 486/821 and 99/134 drafts accepted → 36 tok/s decode vs ~24 without |
| 7 | Fused prefill kernels | chunks ≥ 3,584 tokens | 48/48 layers on fused kernels for long prompts |
| 8 | Prompt chunk 11,520 + 512-slot ring | `--prefill auto` | reduces kernel launches per chunk |
| 9 | PCIe share | 0.19 (auto) | tuned from the measured 7.1 GB/s link |
| 10 | Q8 hyper-connections | `STRATA_HC_Q8=1` | 0.63 GiB, staged cp.async read |
| 11 | PLE direct read | on | 23,917 rows/s probe |
| 12 | sm_86 switch set | 8 switches | engine defaults, exact variants |
| 13 | nv-uefi-unlocker (PLM unlock) | **manual boot only** | +14.4% prefill (0.773 vs 0.884 ms/token) |
| 14 | CPU prefill share | default (short chunks only) | inert for long prompts; see §7.4 |
| 15 | THP | on (`always`) | `MAP_HUGETLB` unavailable — explicit hugepages untried |

---

## 7. Measurements (all on this host)

Harness: `/tmp/opencode/bench_prefill.py` — 800-line synthetic prompt, unique prefix per
run, `max_tokens=1`, timings read from `/v1/status.last_timings`, first run discarded as
warm-up. Prompt size 26,28x tokens, `cache_n: 0` on every run (genuine full prefill).

### 7.1 nv-uefi-unlocker A/B (2026-11-22, two boots)

**Source:** OpenCode session `ses_e0c7ccbfbffesm43ersyyipeoR` ("Strata session
expert-streaming delays"), 2026-11-22 18:36–18:44 IST. Harness
`/tmp/opencode/bench_prefill.py`: 800-line synthetic prompt with a unique prefix per
run, `max_tokens=1`, timings from `/v1/status.last_timings`, first run of each arm
discarded as warm-up. Both arms used the identical engine script/config
(`--max-context 131072 --kv int8 --kv-resident 32768`, expert cache auto, 29.88 GiB
host arena at ~1.78 GiB/s, 1,912 MHz boost) and a ~26,28x-token prompt with
`cache_n: 0` on every run (genuine full prefill). The only changed variable was the
boot path: A booted through the loader (`BootCurrent 0004`), B bypassed it for one
boot via `efibootmgr -n 0003` (`BootCurrent 0003`, `BootOrder` unchanged).

| Arm | Boot | median ms/token | prefill tok/s | decode tok/s |
|---|---|---|---|---|
| A — unlock ON | `BootCurrent 0004` | **0.773** (0.769–0.777) | 1,290 | 23.1–27.2 |
| B — unlock bypassed | `BootCurrent 0003` | **0.884** (0.879–0.887) | 1,131 | 23.8–26.8 |

Raw runs (run 0 = warm-up, excluded from the medians):

| Arm | run | prompt tokens | cache | prompt ms | ms/token | prefill tok/s | decode tok/s |
|---|---|---|---|---|---|---|---|
| A | 0 (warm-up) | 26,282 | 0 | 20,379 | 0.775 | 1,290 | 23.1 |
| A | 1 | 26,280 | 0 | 20,218 | 0.769 | 1,300 | 24.6 |
| A | 2 | 26,281 | 0 | 20,311 | 0.773 | 1,294 | 23.9 |
| A | 3 | 26,282 | 0 | 20,418 | 0.777 | 1,287 | 27.2 |
| B | 0 (warm-up) | 26,285 | 0 | 23,230 | 0.884 | 1,132 | 24.2 |
| B | 1 | 26,283 | 0 | 23,106 | 0.879 | 1,138 | 23.8 |
| B | 2 | 26,281 | 0 | 23,228 | 0.884 | 1,131 | 23.8 |
| B | 3 | 26,281 | 0 | 23,304 | 0.887 | 1,128 | 26.8 |

Delta **+14.4%** prefill without the unlock (−12.4% prefill throughput); 20.3 s vs
23.2 s per 26k-token prompt (**+2.9 s**). Within-run spread ±0.5% and the two arms'
ranges do not overlap, so the effect is real, not noise. Decode tok/s was unchanged
(the control), as expected for a bandwidth-bound phase. Expert slots were effectively
the same (3,928 in A vs 3,919 in B). Power at the end of the runs: 123 W unlocked vs
153 W locked at the same 1,912 MHz / 7,301 MT/s — same work, more joules on the
locked path.

Far below the 1.8× the GEMM microbench advertises (`verify.sh`: FP16 26.9 → 46–51
TFLOPS), which is consistent with the expert path being quantized MMVQ rather than
FP16-FP32-accumulate tensor GEMM: the unlock reaches only the dense-tensor fraction
of prefill. At 28% of request wall time spent in prefill in the earlier census, 14%
of prefill is roughly 4–5% of end-to-end time on long-context work — real but small,
which is why the loader was demoted to manual boot rather than removed (§9).

### 7.2 `STRATA_PREFILL_CPU_SHARE` A/B (2026-11-22, same boot)

| Arm | Setting | median ms/token |
|---|---|---|
| locked, unset | — | 0.884 |
| locked, explicit | `0.2` | 0.886 |

No effect. The engine printed no arming line at startup for either `auto` or `0.2`.
**Explanation found later in the log:** the CPU share is *already on by default for
prompt chunks up to 3,584 tokens*; the benchmark's 26k prompt runs 11,520-token chunks
on the fused kernels, where the share does not apply. So the variable was never the
lever for this workload — it is a short-chunk feature.

### 7.3 Conversation cache sizing

| Conversation | Parked cost |
|---|---|
| 32k tokens | ~1.0 GiB |
| 49,789 tokens (real sample) | **1.53 GB measured** |
| 65k tokens | ~2.0 GiB |
| 128k tokens | **~4.0–4.3 GiB** |

Fit over 39 parks >2k tokens: `base ≈ 1,813 MB + 25.5 KiB/token`; allocations land in
~256 MiB blocks. Before the change, the auto default was 2,560 MiB / 4 slots, which
cannot hold a 128k conversation: **26 of 56 parks hit evictions** and **26 of 100
prompts over 2k tokens got 0% reuse** (overall reuse was still 74.2%). Now 4,096 MiB /
2 slots — one full 128k conversation, or two ~65k ones.

### 7.4 Observed request timings (live log, post-RAM-upgrade)

```
prompt    53 tokens = 0 reused + 53 read in  1084 ms ( 48.9 tok/s), 1 gen (24.5 tok/s)
prompt   463 tokens = 0 reused + 463 read in 2215 ms (209.0 tok/s), 3 gen (23.5 tok/s)
prompt  1793 tokens = 0 reused + 1793 read in 3392 ms (528.5 tok/s), 3980 gen (35.9 tok/s), drafts 486/821
prompt  5776 tokens = 0 reused + 5776 read in 5707 ms (1012.2 tok/s), 2199 gen (36.4 tok/s), drafts 306/439
prompt 26281 tokens = 0 reused + 26281 read in 20218 ms (1299.8 tok/s)   [benchmark, unlocked]
```

Short prompts are launch-bound (48.9 tok/s for 53 tokens); throughput climbs with size
and plateaus near 1,300 tok/s at 26k. Decode is 23–24 tok/s unspeculated, ~36 tok/s with
suffix drafts accepting ~60–70%.

### 7.5 Historical context (disk-bound era, before 2026-11-22)

Census of 121 requests: 4.29 TB read from NVMe, 88% of wall time in cold prefill, 8% in
fixed per-request prefetch (13.6 GB even for a 53-token call), 12% decode. A 51k-token
request prefilled at 280 tok/s. That regime ended with the RAM upgrade.

---

## 8. Client configuration (OpenCode)

`~/.config/opencode/opencode.json`, `providers.strata`:

```json
{
  "name": "Strata (local, 125B)",
  "package": "@opencode/ai/providers/openai-compatible",
  "settings": { "baseURL": "http://127.0.0.1:8085/v1" },
  "models": {
    "qwen3.8-flash-next-gyro-gyro-m": {
      "name": "Qwen3.8 Flash Next 125B (Gyro-M TQ2_0, 128K)",
      "modelID": "qwen3.8-flash-next-gyro-gyro-m",
      "capabilities": { "tools": true, "input": ["text", "image"], "output": ["text"],
                        "reasoning": { "supported": true, "toggle": true } },
      "limit": { "context": 131072, "output": 8192 },
      "compatibility": { "maxTokensField": "max_tokens",
                         "reasoningField": "reasoning_content" }
    }
  }
}
```

`limit.context` was 65,536 until 2026-11-22 — that, not the engine, was the source of
the "39.4K (60%)" reading. Backup: `opencode.json.bak-2026-11-22-190847`.
`limit.output` is still 8,192; input + output can therefore exceed the 131,072 window on
very long prompts, and the engine will reject rather than silently truncate.

---

## 9. Boot path and the nv-uefi-unlocker

The unlocker is a UEFI loader on `/dev/sda3` (`Boot0004`, `EFI/nvunlock/BOOTX64.EFI`)
that writes GPU firmware registers (SEC2 scrub, falcon reset, GSP boot descriptor) to
clear the PLM lock before rEFInd runs.

- **Value:** +14.4% prefill (§7.1), nothing for decode.
- **Risk:** documented in `~/nvunlock_freeze.md` — it hung once at 3,645 ms inside the
  SEC2 scrub, *before* rEFInd, producing a blank screen and an apparently dead machine
  (recovery: power-cycle, F12). It also loads GA102 assets on a GA106 card.
- **Decision (2026-11-22):** demoted to manual. `BootOrder: 0003,0005,0004,0006,0000`.
  To use it for one boot: `pkexec efibootmgr -n 0004`. Nothing was deleted.
- Acceptance test: `~/nv-unlock-verify/verify.sh` (FP16 26.9 → 46–51 TFLOPS).
- Unlock is per-boot (a firmware write), so this boot is in the **locked** state.

---

## 10. Operations

```sh
bash /mnt/llm/run-gyro-m.sh start     # start (128k, tail skip 7)
bash /mnt/llm/run-gyro-m.sh stop
bash /mnt/llm/run-gyro-m.sh status    # -> gyro-m-128k: ready at http://127.0.0.1:8085
bash /mnt/llm/run-gyro-m.sh log       # tail -f the live engine log
bash /mnt/llm/run-gyro-m.sh hash      # sha256 of the GGUF vs expected
```

Health checks:

```sh
curl -s 127.0.0.1:8085/v1/models | python3 -c "import sys,json;m=json.load(sys.stdin)['data'][0];print(m['status'],m['meta'])"
# {'value': 'loaded'} {'n_ctx': 131072}
curl -s 127.0.0.1:8085/v1/status | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['cache_max_tokens'],d['context'])"
# 131072 {'native': 131072, 'max_positions': 131072}
```

Restart cost: the launcher re-verifies the 92 GB bundle (~4–18 min depending on page
cache) before the engine starts; `engine_ready_s: 1076` is recorded in the config.

---

## 11. Known limits and open items

1. **KV past 32k streams over PCIe.** `--kv-resident 32768` is what makes 128k fit in
   12 GB, but per-token cost grows beyond ~32k context. Current hit rate is 96.3%, so the
   penalty is not yet visible in normal use.
2. **Two simultaneous 128k conversations do not fit.** ~8.6 GiB of parked state plus the
   29.88 GiB arena exceeds 46.8 GiB. The honest fix is more RAM, not a bigger cache.
3. **`limit.output` 8192 vs 131072 input** — see §8.
4. **Hugepages untried.** `vm.nr_hugepages=0`; the arena relies on THP. Reserving ~15,301
   × 2 MiB pages is the obvious next experiment for the 29.88 GiB arena.
5. **`MAP_HUGETLB` unavailable** — reported by the engine, consistent with item 4.
6. **Unlocker remains a boot-time risk** if ever re-promoted to default; the freeze is
   documented and unreproduced.
7. **CPU prefill share is a short-chunk feature** (§7.2); do not expect it to help long
   prompts, and do not re-litigate it without a sub-3.5k-token workload.
8. **`--spec 4` / suffix drafts** are on despite `--drafting off --mtp off`; the
   acceptance rate varies (60–70%) and is the main lever on decode speed. Not yet tuned.
9. **The vision encoder is a supplied F16 build, not Strata's pinned BF16 file.**
   It loads and reads images correctly (§5.9), but its SHA/size do not match either
   Strata pin. If an engine upgrade starts enforcing the checksum, reinstall the
   pinned file (or the verified alt) rather than re-using this one. Image input is
   capped at 300 tokens in CPU mode; a 1080p screenshot may be downscaled, so read
   small text via the remote Nemotron VL route when exactness matters.

---

## 12. Change log (this configuration)

| Date | Change | Evidence |
|---|---|---|
| 2026-11-18 | Initial 64k launch, `--kv-grow`, expert cache auto | `gyro-m-64k.json`, `gyro-m-64k.engine.log` |
| 2026-11-19 | Tail skip 7 enabled; conversation cache 2048/2 | log `route tail skip: … is ON` |
| 2026-11-22 | Host RAM 31 → 48 GB; expert arena becomes host-resident | `loaded 29.88 GiB at 1.81 GiB/s` |
| 2026-11-22 | Context 64k → 128k; `--kv-grow` superseded by `--kv-resident 32768` | `n_ctx 131072`, `KV streaming: 32768 of 131072` |
| 2026-11-22 | nvunlock A/B → demoted to manual boot | `BootOrder: 0003,0005,0004,0006,0000` |
| 2026-11-22 | CPU prefill share A/B → left unset, documented | 0.884 vs 0.886 ms/token |
| 2026-11-22 | Conversation cache 2560/4 → 4096/2 | cmdline `--conversation-cache-mib 4096` |
| 2026-11-22 | `run-gyro-m.sh log` repointed to the 128k log | script line 32 |
| 2026-11-22 | Client `limit.context` 65536 → 131072, label 64K → 128K | `opencode.json` |
| 2026-11-23 | Vision enabled on CPU with supplied F16 mmproj | `vision.gpu=false`, `strata-vision … on the CPU, 6 threads`; 7.4 s image readback |

Backups kept alongside each file: `run-gyro-m.sh.*.bak`, `gyro-m-128k.json.bak-*`,
`opencode.json.bak-*`.
