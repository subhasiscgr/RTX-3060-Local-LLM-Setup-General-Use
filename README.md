# Documentation index — local LLM + agent workstation

This directory is the **recovery and implementation documentation** for a single-user,
offline-first agentic workstation: a CachyOS machine where an OpenCode V2 client talks to
local OpenAI-compatible inference engines, a durable memory plugin, zero-token session
history search, custom MCP tools, and a set of agents/skills.

The docs were written from the live system (processes, ports, service state, on-disk configs,
engine logs and A/B measurements) and from the build/decision history in the OpenCode session
store. They are written so that another LLM or a competent operator can **rebuild an
equivalent system from scratch on different hardware** — not to be copied verbatim.

> **Golden rule:** the architecture, invariants and mechanisms are portable; **every number
> (ports, VRAM budgets, context sizes, quant choices, thread counts, timeouts) is
> machine-specific**. Re-derive those values on the target host. Never treat reference
> performance numbers as requirements.

This directory is the **local working copy** of
[`subhasiscgr/RTX-3060-Local-LLM-Setup-General-Use`](https://github.com/subhasiscgr/RTX-3060-Local-LLM-Setup-General-Use)
and is a git checkout of it: commit per iteration, push only final versions, and recover any older
revision from history (`git log --follow -- <file>`) instead of a `.bak` copy — see
[`GITNOTE.md`](GITNOTE.md).

---

## Authority and precedence

The files do not all carry the same weight. When they disagree, use this order:

| Question | Authoritative file |
|---|---|
| How the system is built and what must be preserved | [`llmsetup-current.md`](llmsetup-current.md) |
| Quick rebuild / checklist only | [`llmsetup-onepage.md`](llmsetup-onepage.md) (explicitly derived from the manifest) |
| Verbatim text of prompts, agents and skills | [`llmsetup-agent-prompts.md`](llmsetup-agent-prompts.md) (wins for prompt content) |
| Full source of custom code and tuned parameters | [`llmsetup-custom-code.md`](llmsetup-custom-code.md) |
| Exact live configuration of the 125B MoE engine | [`flash_next.md`](flash_next.md) |
| Why the context/expert-cache decisions were made | [`prefill.md`](prefill.md) |
| Artifact/quality details for the 27B test model | [`qwen27b.md`](qwen27b.md) |
| Local LLM on budget Apple Silicon (M4, 16 GB unified) | [`mac_bench.md`](mac_bench.md) |
| Security review of autonomous AI agents | [`agent_security_risks_general.md`](agent_security_risks_general.md) |
| The GTX 970 VM appliance (Dory2.0-4B `last_loop` KV; formerly Sharp-MiniCPM5-2B) | [`minicpm.md`](minicpm.md) |
| Historical small-model failure analysis (MiniCPM5-2B selection evidence, retired) | [`small_model_failure.md`](small_model_failure.md) |
| The 2026-11-16 freeze and boot-loader incident | [`nvunlock_freeze.md`](nvunlock_freeze.md) |
| Meaning of Unsloth Dynamic / GGUF quant names | [`unsloth.md`](unsloth.md) |

An older Windows-oriented `llmsetup.md` in Downloads is **superseded** by
`llmsetup-current.md`; only its agent/skill content was carried over.

---

## File-by-file catalog

### 1. `llmsetup-current.md` — Implementation manifest *(start here)*

**Purpose / utility:** the primary, portable specification. Describes what the system is, the
invariants to preserve, a reference deployment, and a rebuild procedure stated as
*what to do and why* rather than verbatim commands.

**Contents:** system topology; invariants (one engine resident, model identity as a table
entry, etc.); reference deployment; rebuild procedure (dedicated no-atime volume, engines,
model acquisition, per-model launch configs, server lifecycle, provider registration,
lifecycle plugin, memory, session search, MCP wiring, agents/skills, loop-prevention and
sampler guards, system optimizations); automation contracts; verification checklist; failure
modes and lessons; portable file map; recovery-code index; appendices with the concrete
machine instance, minimal rebuild order, limitations, engine leads, and adapter precision
notes.

**Use it when:** rebuilding the stack, auditing whether an invariant still holds, or looking
up why a design choice was made.

### 2. `llmsetup-onepage.md` — One-page rebuild sheet

**Purpose / utility:** a condensed, printable version of the manifest for the build order and
minimum verification. It explicitly defers to `llmsetup-current.md`.

**Contents:** system summary; research guards; the agent step-cap warning; 13-step build
order; minimum verification checks; configuration surface; a cross-platform note pointing
to `mac_bench.md` for budget Apple Silicon; out-of-scope note.

**Use it when:** you need the sequence and the acceptance checks, not the reasoning.

### 3. `llmsetup-custom-code.md` — Recovery archive of source and tuned parameters

**Purpose / utility:** keeps the **full source** of locally written tools and the exact
parameters of tuned components, so a lost setup does not require reinventing them. Each block
records the live path, byte count and SHA-256 at capture time.

**Contents (9 archived artifacts):** the `research-ledger` loop-prevention plugin
(goal/candidate/attempt checkpoints, result fingerprints, escalation); the `polystrata`
engine lifecycle supervisor (routing, start, swap, evict); the custom Python `web-search`
MCP server (search backends, HTML extraction, credibility, ambiguity detection); the
`pwfetch` Playwright/Firefox blocked-page fallback; model start scripts (`start-server.sh`,
`run-gyro-m.sh`, `serve-gemma12b.sh`); shell/desktop plumbing (fish config, polkit agent,
sway scripts, LAN forwarder units); tuned configs (`opencode.json`, `cli.json`, effective
memory config); pins and parameters for off-the-shelf components; and a list of removed
artifacts.

**Note:** no credential values are stored — secrets appear only as `{file:...}` references.

**Use it when:** restoring a custom tool, comparing a live file against its recorded hash, or
re-deriving a tuned parameter on similar hardware.

### 4. `llmsetup-agent-prompts.md` — Verbatim prompt archive *(Appendix C)*

**Purpose / utility:** the verbatim text of the prompt artifacts on disk, with a re-verification
history. Companion to the manifest; for prompt content this file wins.

**Contents:** how the effective system prompt is composed (built-in base prompt → `AGENTS.md`
→ agent body → skill body → plugin-injected context); registry status (registered vs
advertised skills); global instructions (`AGENTS.md`: memory, tools, file-size discipline,
search mandate, evidence, loops, blocked pages, research ledger, delegation, long-running work,
privilege escalation via `pkexec`, context management, communication/safety, OpenUI output —
the git-checkpoint, license-check and automated-UI-test rules moved to `coding-sysadmin` on
2026-12-24); agent bodies (`corpus-reader`, `general-purpose`, `coding-sysadmin`,
`precise-explainer`,
`rigorous-socratic-tutor`, `thoughtful-discussion-partner`, `tutor`); skill bodies
(`library-corpus`, `library-corpus-ocr`); built-in `opencode` / `report` skill notes.

**Use it when:** reconstructing an agent or skill, auditing a prompt rule, or understanding
why a skill is registered but not advertised.

### 5. `flash_next.md` — 125B MoE engine, current implementation

**Purpose / utility:** an exact snapshot of the resident `Qwen3.8-Flash-Next "Gyro-M"` engine
as read from the running process, its config and startup log. Nothing here is inferred from
documentation alone.

**Contents:** host/OS and hardware table; model shape and quantization; software stack; exact
launch configuration; runtime decisions (memory guard, host-resident expert arena, GPU expert
cache, streamed/pinned KV, prefill chunking, CPU pool, sm_86 switches, CPU vision reader);
optimisations and their measured worth; A/B measurements (nv-uefi-unlocker, CPU prefill
share, conversation cache sizing, live timings); OpenCode client config; boot path and the
nv-uefi-unlocker; operations and status endpoints; known limits; change log.

**Use it when:** reproducing this engine's tuning, interpreting `/v1/status` output, or
understanding the cost of a context/expert-cache setting.

### 6. `prefill.md` — Cold-prefill measurements and the context-window decision

**Purpose / utility:** the evidence behind the context-window and model-retention decisions.
Records the rule that engine-level optimisation does not change cold-prefill math.

**Contents:** the bytes-moved rule (prompt tokens × layers × experts touched × bytes per
expert that miss VRAM); the three real levers (resident experts, bytes per expert, context
size); the keep/remove decision; measurements for Qwen3.6-35B-A3B, Inkling-2-Mini, Qwen3.8-27B
on the hand-rolled llama.cpp build, llamAmpere, and the measured Apple Silicon (M4,
16 GB) result for the same 27B artifact, plus the sparse-MoE prefill fix measured on that
Mac in 2026-12-13 (Qwen4-33B-A3B, ~3 B active: 2.6× Gemma's prefill; details in
`mac_bench.md` §9); the two-sided context-window trap measured on that same Mac — at 96K context
prefill takes 89.6 s of a 98 s turn (91%), at `CTX=32768` auto-compaction takes 878 s of a
57.9-min session (25.3%, six passes, four re-summarising identical state), from the
`~/Downloads/qwen-27b-uninstall.md` session export; rules of thumb.

**Use it when:** choosing a context size or quant, asking why a model was removed, or asking
whether a smaller context would cure cold prefill (it does not — §5 moves the wall to compaction).

### 7. `qwen27b.md` — 27B test artifact, quality notes

**Purpose / utility:** artifact-specific and quality-harness notes for
`Swift-1.5-Qwen3.8-27B (IQ3_XXS, GSQ-RCO)`. Explicitly **not installed** — run in place from
`~/Downloads`. General speed/context findings were moved to `prefill.md`.

**Contents:** GGUF artifact table and architecture notes (`qwen35` identifier, hybrid
attention, MTP head); host/engine; quality harness and 7/7 results in both modes; a brief
Apple Silicon section (same artifact on an M4 16 GB: 4.5 tok/s decode, 32K cap, MTP
regression — see `mac_bench.md`); status; Ternary Bonsai 2.5 observation.

**Use it when:** evaluating that artifact or reproducing its quality test, or checking why
its PC speeds must not be extrapolated to a 16 GB Mac.

### 8. `minicpm.md` — GTX 970 VFIO VM appliance (Dory2.0-4B; formerly Sharp-MiniCPM5-2B)

**Purpose / utility:** documents the GTX 970 appliance after the 2026-12-26 retirement of
Sharp-MiniCPM5-2B: one looped **Dory2.0-4B `BF16-SB-Q3_K_XL`** model behind the host adapter.
No drafting, vision or web UI. Serving `/mnt/models/Dory2.0-4B-last_loop.gguf` (`dory2`,
3 loops, `recurrent_kv_cache_mode=last_loop`) with the fork
`/root/llama-fork/build-cuda/bin/llama-server` at `-c 65536`, q8 KV; stock `/opt/llama`
cannot load `dory2`. Changing the GGUF's KV cache mode requires rebuilding/re-packing the GGUF
with correct alignment — do not hand-edit its metadata in place. The filename is retained for continuity.

**Contents:** why the GTX 970 needs a VM (open kernel modules reject GM204; legacy driver
would disturb the host; nouveau has no reclocking); architecture diagram; hardware/IOMMU
allocation; model and server; current Dory context/performance plus historical Q5 rows;
GPU binding and privileges; little-coder/opencode-mem integration (not OpenCode's main
session); quick reference commands; gotchas and maintenance; Appendix on nvdriver possibly
removing the VM need; Appendix with little-coder system prompt pointer.

**Use it when:** maintaining or restoring the Dory2.0-4B guest, or revisiting the VFIO binding steps.

### 9. `small_model_failure.md` — historical MiniCPM5-2B selection evidence (retired)

**Purpose / utility:** empirical comparison of small local models (<8B) on little-coder that
led to the **former** Sharp-MiniCPM5-2B selection. MiniCPM5-2B was retired on 2026-12-26 and
replaced in the GTX 970 VM by Dory2.0-4B with `last_loop` KV; current configuration is in
`llmsetup-current.md` §4.10.3 and `minicpm.md`. This file is historical Dec 2026 evidence.
It documents cross-model failure patterns and session-by-session tool-call behavior for
LFM2-distill, LFM2.5-8B, Gemma-4-E4B, Spark-X2.5-4B, Ling-3.0-tiny, and MiniCPM5-2B.

**Contents:** 12 cross-model failure patterns; per-model failure modes with session IDs;
session evidence comparison table (7 sessions, Dec 8, 2026); key differentiators for
MiniCPM5-2B (native tool calling, OS-appropriate package manager, pkexec policy
internalization, no capability denial, honest failure reporting, no hallucinated results);
caveat: MiniCPM5-2B cannot drive interactive CLI menus (yay cleanBuild prompt).

**Use it when:** understanding the historical small-model evaluation, or evaluating
small-model agentic capability on similar hardware.

### 10. `nvunlock_freeze.md` — Incident report (2026-11-16)

**Purpose / utility:** a forensic record of two independent failures — a hard freeze during a
newly enabled vision request, and subsequent unbootability caused by the nvunlock firmware
loader hanging upstream of rEFInd — with the applied changes and the later boot-path decision.

**Contents:** summary; inventory and disk-health checks; boot topology; timeline; analysis of
the crash and of the loader log; root cause; built-in abort path; changes applied; proposals
not applied; bypass options; open questions; recommendations; rollback; re-arming procedure
and verified result; 2026-11-22 A/B test of the unlocker's benefit; appendices with partition
inventories and engine config at freeze time.

**Use it when:** diagnosing a similar freeze/unbootable state, or before any GPU stress test
on a host with a firmware-unlock loader.

> **Warning carried by the manifest and the one-pager:** before any stress or optimization
> test, disarm a vendor firmware-unlock loader (OS entry first in `BootOrder`, auto-run marker
> off, console unsuppressed) and know the one-time boot key.

### 11. `unsloth.md` — Quantization glossary

**Purpose / utility:** standalone reference for reading Unsloth Dynamic (UD) GGUF quantization
IDs used throughout the other documents (`UD-Q4_K_XL`, `IQ3_XXS`, `TQ2_0`, etc.).

**Contents:** UD/Q/IQ/TQ/K prefixes; S/M/L/XL/NL/XXS/XS/0/1 suffixes; quantization levels
(Q2–Q8, IQ1–IQ4, TQ1/TQ2) with approximate bits per weight; GGUF terminology; a worked
example of `UD-Q4_K_XL`; distinctions and references.

**Use it when:** decoding a quant name or choosing between quant families.

### 12. `mac_bench.md` — Apple Silicon (M4, 16 GB) local-LLM benchmarks

**Purpose / utility:** measured evidence for running local LLMs on a budget Apple machine —
an M4 base (`Mac16,10`) with 16 GB unified memory and the GPU wired cap raised to
12,288 MiB (14,336 MiB for the sparse MoE). Its central lesson: **budget Apple hardware is far less forgiving than budget
PC hardware** for local LLM inference. The PC reference host (RTX 3060 12 GB, 46 GiB RAM)
tolerates the mixed-quant Swift Qwen 27B IQ3_XXS at 31.9 tok/s decode (MTP on, 16K); the
16 GB M4, with one shared pool and a hard wired cap, runs the same artifact at 4.5 tok/s,
caps it at 32K context, and OOMs at 64K.

**Contents:** methodology and models under test; Gemma 4 12B QAT-Q4_0 config sweep on
llama.cpp (production winner: 88–89 tok/s prefill, 16.0–16.3 tok/s short-context decode
with MTP, 128K context, vision) including the mixed-K/V-type FlashAttention cliff and the
unified-KV-pool fix for two parallel slots; the long-position effect (~9 tok/s at ~15K
agentic positions vs 16 tok/s at position 0); Swift Qwen 3.8 27B IQ3_XXS hitting a Metal
dequantization wall (4.5 tok/s, MTP regressing to 2.24 tok/s); MLX/mlx-lm tying prefill
but losing decode/MTP/vision, and why oMLX's SSD tier spills KV cache, not weights;
the dequantization-penalty analysis (quant uniformity beats file size on Metal); the
2026-12-10 addendum (slot-affinity/prefill-starves-decode, unified KV verification, the
opencode-mem phantom-workload incident, non-flat long-context prefill); and the
2026-12-13 sparse-MoE section (§9) — dense Gemma's 88 tok/s prefill is FLOP-bound
(~46% of FP32 peak, MLX ties it exactly), and the lever that works is fewer FLOPs per
token: a pruned sparse MoE, `Qwen4-33B-A3B` (~3 B of 33 B params active, IQ2_XXS) with an
index-spilled Q2_0 engram, prefills at 224–237 tok/s (2.6× Gemma) and decodes at
31.9 tok/s with its own MTP head (2×). §9.10 fixes the llama.cpp stable point — vision
projector off frees 858 MiB disk / ~1.1 GB GPU, so the cap moves to **64 K** (96 K needs
~15.2 GB, above the 14 GiB wired cap) — and §10 documents the **replacement engine**:
Splash 1.9.1 (`incoai/splash`) streaming the full unpruned Unsloth
`Qwen4-35B-A3B-UD-IQ2_XXS` (23.4 GB, PLE n-gram table + routed experts from SSD) with an
`incoai/Qwen4-35B-A3B-DFlash2` draft on the same 16 GB M4 at `--expert-memory 5400M`,
128 K text-only / 64 K vision: **344–352 tok/s prefill**, prefix-reuse TTFT **0.30 s**,
~**26 tok/s** free-prose decode. Splash is **macOS 26.4-or-newer / Apple-silicon only**
(M3+ for the app; archive `splash-<version>-arm64-macos26`), so it is unavailable on
older macOS — check `sw_vers` before proposing it.

**Critical updates from 2026-12-15 (§9.8–9.9):**
- The sparse MoE **sustains ~100 K context** (96,926 tokens verified at 162 tok/s prefill / 19.5 tok/s decode) when `iogpu.wired_limit_mb = 14,336` (14 GiB). Context is ~100 K, not 8 K.
- CPU-attention decay predicted in §9.5 **did not materialize**: prefill falls only 11% across a 10× prompt increase (183 → 162 tok/s), decode 12% (22.2 → 19.5 tok/s). Only 11 of 41 layers are full-attention; `indexer.top_k = 2048` caps per-token work.
- **Real agent session at 96 K (§9.9):** OpenCode "Greeting" session with 14,749-token system prompt prefilled at 164.6 tok/s — **89.6 s before first token** — then decoded at 14–18 tok/s. MTP measured **−7% on prose** (21.15 vs 22.80 tok/s), so it pays only on repetitive code (82% acceptance).
- **Cost:** wired 14.64 GiB of 14 GiB cap, free RAM ~55 MB, swap 4.9 GB active. This configuration **evicts every other app** — it cannot coexist with a browser.

**Update 2026-12-21 (§9.10, §10) — two assumptions of the 2026-12-20 revision are disproved:**
- **The pruned 33B is not the best Qwen4 option on the base M4.** The full unpruned Unsloth
  `Qwen4-35B-A3B-UD-IQ2_XXS` (23.4 GB) runs on 16 GB under Splash by streaming the PLE table
  (**10,986 MiB stays on SSD**, 524,288-row cache in 61 MiB) and keeping **5,902 of 10,240 expert
  slots (57%)** resident with `--expert-memory 5400M`; Splash's automatic ~8.4 GB expert store fails
  this host's preflight (`1512 MiB reclaimable, 1638 MiB protected for macOS`).
- **An engine change does help.** Real LearnHarness chats (§10.3): 35B/Splash warm wall median
  **28.5 tok/s** vs 33B/llama.cpp **17.1** (+67%), mean output **259 tokens** vs **1,373**, thinking
  text **0 chars** vs **51,698**, and **0** model/context errors — the 33B chat burned **1,137.6 s**
  in eight consecutive output-limit failures after one turn emitted 10,109 tokens (42,481 chars of
  thinking). The rambling, not the window size, is what ate the context.
- **llama.cpp 33B stable point is 64 K without vision (§9.10)**, and the client's declared
  `limit.context` must match the engine: an engine at 32,768 with `opencode.json` claiming 96,000
  made OpenCode compact at ~33% "used" and llama.cpp reject a 35,959-token request.
- **Splash does not run on macOS versions that are too old:** macOS **26.4+** on Apple silicon
  (Apple M3+ for the desktop app), per the upstream README and `docs/package.md`; the artifact is
  `splash-1.9.1-arm64-macos26` and there is no build for macOS 15.x or 26.0–26.3. Below that floor,
  §9's llama.cpp route is all that exists.
- The 2026-12-20 **§9A** M6 Mac mini cross-reference (credit:
  [`Barty-Bart/local-ai-resources`](https://github.com/Barty-Bart/local-ai-resources/tree/main/youtube/2026-12-20-qwen-4-16gb-mac-mini),
  measured on a 16 GB M6 with the 29.84 GB `UD-IQ4_XS` — not our numbers) and the **"why GGUF over
  MLX on this machine"** subsection were dropped by the 2026-12-21 revision. The guide is still
  credited in §10 as the source of the Splash flags and the Unsloth + DFlash2 recipe. Both removed
  passages are recoverable from history (`git log --follow -- mac_bench.md`, `git show <sha>:mac_bench.md`).

**Use it when:** choosing a model/quant/runtime for a 16 GB Mac — including the
llama.cpp-vs-Splash decision, which has a hard OS gate (Splash needs macOS 26.4+ on Apple
silicon, M3+ for the app) — setting `iogpu.wired_limit_mb` and context expectations there,
keeping the client's declared context in sync with the engine's, judging why budget Apple
Silicon needs kernel-friendly uniform quants where a budget PC does not, or deciding
whether a sparse MoE is worth its context/vision/memory costs for prefill-heavy work.
A short Qwen-27B brief is in [`qwen27b.md`](qwen27b.md); the authoritative
prefill/context context for the PC remains `prefill.md`.

### 13. `agent_security_risks_general.md` — Security review of autonomous AI agents

**Purpose / utility:** a structured threat assessment for autonomous AI agents that use
tools, persistent memory, generated skills/plugins, and third-party tool servers. Covers
credential/data exfiltration, supply-chain compromise, memory poisoning, privilege
escalation, and agent-mediated attacks — with tiered imminence ratings and architectural
defenses.

**Contents:** executive summary with 4-tier threat table (Tier 1 = present: indirect prompt
injection, credential exfiltration, supply-chain; Tier 2 = present where persistent memory
meets untrusted input: external memory poisoning, destructive damage; Tier 3 = near-term:
persistence via agent config, firmware persistence; Tier 4 = not imminent: neural
consolidation poisoning, exponential detection difficulty); experimentally demonstrated
memory poisoning (AGENTPOISON, MINJA, MemoryGraft, AMIA, ER-MIA); spyware-class data
exposure from unprivileged agents; supply-chain vectors (packages, skills, plugins, tool
servers); privilege/destruction/firmware risks; research hypothesis on neural consolidation
(Sleep paradigm); agent-mediated malware conceptual model; defensive architecture (9
principles: minimize stealable assets, isolate environment, control network, govern memory,
secure supply chain, why approval prompts are not a boundary, reserve human approval for
rare high-consequence actions, audit/test, consolidation auditing if adopted); imminence
assessment table; research gaps; evidence assessment table.

**Use it when:** designing or reviewing an agent deployment, setting memory/trust boundaries,
choosing isolation strategy, evaluating tool-server risk, or writing security requirements
for an agentic system.

---

## Conventions used across the set

- **Authority markers:** the manifest's `[inferred]` tag marks conclusions rather than
  observations. Appendices carry capture dates and re-verification history.
- **Portability:** reference hardware is i5-11400 / 46–48 GB RAM / RTX 3060 12 GB (sm_86) /
  CachyOS, with a dedicated NVMe at `/mnt/llm`; `mac_bench.md` adds a second reference host
  (M4 base, 16 GB unified memory). These are reference values, not requirements — and
  performance/quant choices do not transfer between the PC and the 16 GB Mac (see the
  `mac_bench.md` conclusion above).
- **Secrets:** credentials are referenced as `{file:~/.config/opencode/secrets/<name>}` with
  mode-600 files; no key or password values appear in this documentation.
- **Architecture invariants:** exactly one generation engine resident; model identity is a
  table entry; cloud selection releases local engines; memory plugin owns the in-process
  embedder; web search has no embedding or reranking step; session search is zero-token and
  in-process.
- **Agent step cap:** per-agent `steps` limits are this machine's choices, not requirements —
  an implementer must ask the user which agents to cap and at what value, or remove the cap.
- **Out of scope:** the document-processing pipeline is being rebuilt and is intentionally
  absent from `llmsetup-current.md` and `llmsetup-onepage.md`; it will get its own file here
  when workable.

---

## Suggested reading paths

- **Rebuild the stack:** `llmsetup-onepage.md` → `llmsetup-current.md` →
  `llmsetup-custom-code.md` → `llmsetup-agent-prompts.md`.
- **Understand the main model's tuning:** `flash_next.md` → `prefill.md` → `unsloth.md`.
- **Evaluate a budget Apple target:** `mac_bench.md` → `qwen27b.md` (Apple Silicon brief)
  → `unsloth.md` (quant uniformity).
- **Restore a custom tool:** find it in the `llmsetup-custom-code.md` inventory, copy the
  archived source, then verify against the recorded SHA-256.
- **Investigate a crash or boot problem:** `llmsetup-current.md` §7 → `nvunlock_freeze.md`.
- **Rebuild agents/skills:** `llmsetup-agent-prompts.md` (registry status first) → the
  agent/skill sections of the manifest.

Machine-readable topic labels for these files are in [`TAGS.md`](TAGS.md).
