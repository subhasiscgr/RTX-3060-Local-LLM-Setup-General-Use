# Swift-1.5-Qwen3.8-27B (IQ3_XXS, GSQ-RCO) — artifact and quality notes

Measured 2026-11-23 on the CachyOS workstation. **Nothing here is installed**; the file is
run in place from `~/Downloads` and the engine is stopped afterwards.

Speed, context, KV-residency and the later llamAmpere experiment are **not** recorded here:
they are general prefill/residency findings, moved to [`prefill.md`](prefill.md). This file
keeps only what is specific to the artifact and the quality harness.

## Artifact

| | |
|---|---|
| file | `~/Downloads/Swift-1.5-Qwen3.8-27B-GSQ-RCO-IQ3_XXS-mtp.gguf` |
| size | 10,442,827,776 B = **9.72 GiB** |
| architecture | `qwen35` (HF `model_type: qwen3_5`, `Qwen3_5ForConditionalGeneration`) |
| shape | 65 blocks + `blk.64.nextn` MTP head (15 tensors, **0.32 GiB**, 3.3% of weights) |
| attention | **hybrid**: gated-DeltaNet/SSM layers throughout, full attention every 4th block (`full_attention_interval = 4`, `recurrent_layers = 65`) |
| KV shape | `head_count_kv = 4`, `key_length = value_length = 256` |
| declared ctx | 262144 |
| quantization | per-tensor mixed precision (GSQ-RCO allocation): IQ3_S/IQ3_XXS/IQ2_S/IQ2_XS/IQ4_XS + BF16 96 tensors + Q2_K/Q4_K/Q6_K |

Two consequences that shape everything below:

1. `qwen35` is llama.cpp's **architecture identifier**, not a version — "Qwen 3.8" is the release
   label on a Qwen3.5-architecture model. A build needs the `qwen35` handler to load it.
2. KV exists only on the ~16 full-attention layers, so context is much cheaper than on a dense
   transformer of the same size. Measured: **~52–62 KiB/token** (see `prefill.md` for the cost
   this creates when the cache is spilled or evicted).

The `-mtp` variant carries the nextn head. It is `--spec-type draft-mtp` on **self**: no separate
draft GGUF is needed. The plain file (10.09 GB) drops 0.32 GiB of weights but disables MTP.

## Host and engine

- i5-11400 (6c/12t), 46 GiB RAM, **RTX 3060 12 GB**, CachyOS, kernel `7.3.5-2-cachyos`
- `/mnt/llm/llama-build/bin/llama-server`, `0.4.1-dev`, commit `a82999f` — has `qwen35` and
  `--spec-type draft-mtp`
- **`--mmap` is not a valid flag in this build.** It is `--load-mode mmap`.

```bash
/mnt/llm/llama-build/bin/llama-server \
  -m ~/Downloads/Swift-1.5-Qwen3.8-27B-GSQ-RCO-IQ3_XXS-mtp.gguf \
  --load-mode mmap -ngl 99 --jinja -fa on \
  -c 16384 --cache-type-k q8_0 --cache-type-v q8_0 \
  --parallel 1 --host 127.0.0.1 --port 8090 --alias swift27b --no-webui \
  --spec-type draft-mtp --spec-draft-n-max 2      # omit these two for MTP off
```

Do **not** pair the stray `~/Downloads/mmproj-F16.gguf` with this model: the card states no
vision projector was verified for this release.

## Quality harness

Harness at `/tmp/opencode/bench/` (`harness.py`, `run_server.sh`). Real agent prompts from
`~/.config/opencode/agents/`, OpenAI tool-calling, graded on pre-verified ground truth.
Sampling: **temp 0.2, top_p 0.9, top_k 20** — lower than the card's 1.0, chosen for
reproducibility. One sample per task: directional, not a suite.

- **tutor** (4 tasks, `~/Documents/ssc/` as primary source): Nobel Physics 2025; Bimbisara's
  dynasty; a Rajasthan entry in `_conflicts.csv`; Kerala capital reconciled against web search.
  Tools: `list_dataset_files`, `search_dataset`, `read_dataset_file`, `web_search`.
- **sysadmin** (3 tasks): kernel + root-fs usage; owner of TCP 8080; free GPU memory + PID 1.
  Tools: `run_command` (read-only allowlist), `web_search`.

### Quality — 7/7 in both modes

| Task | MTP on | MTP off | calls on/off |
|---|---|---|---|
| T1 Nobel Physics 2025 | pass 35.0s | pass 46.4s | 2 / 3 |
| T2 Bimbisara's dynasty | pass 8.9s | pass 13.3s | 2 / 2 |
| T3 Rajasthan data conflict | pass 46.9s | pass 77.3s | 3 / 3 |
| T4 Kerala capital + web | pass 23.5s | pass 36.6s | 4 / 4 |
| S1 kernel + disk usage | pass 16.4s | pass 20.9s | 2 / 2 |
| S2 port 8080 owner | pass 14.1s | pass 27.0s | 2 / 3 |
| S3 GPU free + PID 1 | pass 17.5s | pass 30.0s | 2 / 2 |
| **total** | **162s** | **252s** | 17 / 19 |

**Zero tool-protocol failures across 36 tool calls** — no unknown tool names, no malformed
arguments, no tool call emitted as prose. Every task used a tool before answering. Reasoning
stayed bounded: 360–4291 chars per task (median ~500).

Notable behaviour: on T1 it did not use the obvious `awards-recent-winners.csv`; it found the
Nobel row inside `_conflicts.csv`, noticed the winner field was split across two rows, and
reported all three 2025 laureates (Martinis, Devoret, Clarke) while flagging the split. On T3 it
quoted both conflicting values verbatim and named the column schema.

Caveat: T4 initially failed on MTP-on — 11 tool calls, hit the 8-step cap, no answer. That was a
**harness** bug (one conflict-log file consumed the 40-match search cap before the state table was
reached), not a model defect; with a per-file cap it passes in 23.5s. It does show the model will
grind on junk retrieval rather than reformulate.

## Status

Not installed; server stopped, GPU returned to idle. The model itself is not the problem — the
prefill/context trade-off that made the experiment unattractive is hardware-general and is
documented with the measurements in [`prefill.md`](prefill.md). Rerun with
`bash /tmp/opencode/bench/run_server.sh <on|off> <ctx> <port> <log>` then
`python3 /tmp/opencode/bench/harness.py --label x --out y.json`.

## Appendix — Ternary Bonsai 2.5 (local observation)

In local tests, ternary Bonsai 2.5 produced thinking blocks several times longer than Qwen 3.8 27B
on general reasoning tasks. On that evidence it is deemed viable only for coding tasks, not as a
general reasoning substitute. This observation came from separate tests; the harness above did not
benchmark Bonsai.
