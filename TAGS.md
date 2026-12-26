# Tags — topic index for this documentation set

A controlled vocabulary for the files in this directory. Tags are grouped into facets so a
tag can describe **what kind of document it is**, **which subsystem it covers**, **what it is
for**, and **what state the subject is in**. Use the matrix at the bottom to find the right
file for a task.

---

## Facets and definitions

### Document role

| Tag | Meaning |
|---|---|
| `authoritative` | Canonical specification; wins on conflicts about design and invariants. |
| `derived` | Condensed from an authoritative file; not a source of truth on its own. |
| `manifest` | Full rebuild specification with invariants, procedures and verification. |
| `quick-reference` | Short checklist or sheet for fast lookup. |
| `recovery-archive` | Full source of custom artifacts with paths and hashes, kept to restore a lost setup. |
| `verbatim` | Exact copy of on-disk prompt text, with capture/re-verification history. |
| `implementation-snapshot` | Exact state of a running component read from live processes/config/logs. |
| `measurement` | Rigorous A/B or benchmark evidence with numbers and method. |
| `decision-record` | Explains why a choice was made (keep/remove/config value). |
| `incident-report` | Forensic account of a failure, with timeline, root cause and remediation. |
| `glossary` | Terminology reference for decoding names used elsewhere. |
| `appendix` | Companion material that supplements the main manifest. |

### Subsystem

| Tag | Meaning |
|---|---|
| `inference-engine` | Local generation servers and their runtime behaviour. |
| `moe` | Mixture-of-experts engines (qfn / polystrata / 125B / 35B). |
| `dense` | Dense llama.cpp engines (12B vision, 4B VM appliance). |
| `model` | Weights, tokenizers, projectors, adapters, quant IDs. |
| `quantization` | GGUF quant families, UD/IQ/TQ naming, bits per weight. |
| `client` | OpenCode V2 client configuration and provider registration. |
| `provider` | OpenAI-compatible provider/model registration. |
| `memory` | Durable cross-session memory plugin and its in-process embedder. |
| `session-search` | Zero-token `/search` over the client's SQLite history. |
| `plugin` | Locally written client plugins (lifecycle, ledger, search). |
| `mcp` | MCP servers — web-search, exa, github. |
| `web-search` | Search backends, extraction, credibility, blocked-page fallback. |
| `agents` | Agent persona definitions and global instructions. |
| `skills` | Skill definitions, registry status (registered vs advertised). |
| `loop-prevention` | Research ledger, fingerprinting, blocked retries, sampler guards. |
| `boot` | Firmware chain, rEFInd, nvunlock unlocker, BootOrder. |
| `gpu` | CUDA / NVIDIA driver / sm_86 / VFIO passthrough topics. |
| `metal` | Apple GPU / Metal kernels, wired-memory cap, dequantization paths. |
| `mlx` | MLX / mlx-lm / oMLX runtimes on Apple Silicon. |
| `splash` | Splash engine (`incoai/splash`): SSD-streamed GGUF weights/experts, DFlash2 draft, prefix reuse; needs macOS 26.4+ on Apple silicon. |
| `vm` | Virtualization for hardware the host cannot drive. |
| `privilege-escalation` | pkexec/polkit rules and the ban on passwords in commands. |
| `system-optimization` | Kernel/sysctl, storage, swap, service configuration. |
| `secrets` | File-based secret references; no inline credentials. |
| `document-processing` | Out-of-scope pipeline (mentioned only as excluded). |

### Utility / use case

| Tag | Meaning |
|---|---|
| `rebuild` | Follow this to reassemble the system from scratch. |
| `verify` | Acceptance checks and health checks. |
| `configure` | Exact config values and where they live. |
| `operate` | Day-to-day start/stop/status, routing, eviction. |
| `restore` | Recover a lost file/tool by copying archived source. |
| `troubleshoot` | Diagnose failures and anomalies. |
| `tune` | Performance decisions: context, cache, quant, threads. |
| `explain` | Conceptual background (why, terminology, architecture). |

### Status / scope

| Tag | Meaning |
|---|---|
| `current` | Describes the present or most recently verified state. |
| `historical` | Record of a past state or event. |
| `supersedes` | Replaces an older document. |
| `superseded-by` | Should not be used as primary source. |
| `not-installed` | Artifact was tested but not kept resident/installed. |
| `experiment` | Test or A/B arm, not a deployment. |
| `removed` | Artifact/model deleted; kept only for history. |
| `warning` | Operator safety note (boot chain, step cap, hardware caveat). |

### Host

| Tag | Meaning |
|---|---|
| `cachyos` | Reference host OS (i5-11400, 46–48 GB RAM, RTX 3060 12 GB, `/mnt/llm`). |
| `gtx970-vm` | GTX 970 VFIO guest with Dory2.0-4B `last_loop` KV (formerly Sharp-MiniCPM5-2B). |
| `apple-silicon` | Apple M4 base, 16 GB unified memory (`Mac16,10`) — the budget-Mac reference host. |

---

## File → tag matrix

| File | Roles | Subsystems | Utility | Status |
|---|---|---|---|---|
| `README.md` | derived, quick-reference | — | explain, rebuild, troubleshoot | current |
| `TAGS.md` | quick-reference | — | explain | current |
| `llmsetup-current.md` | authoritative, manifest | inference-engine, moe, dense, client, provider, memory, session-search, plugin, mcp, agents, skills, loop-prevention, system-optimization, secrets, document-processing | rebuild, verify, configure, operate, troubleshoot, explain, tune | current, supersedes, warning |
| `llmsetup-onepage.md` | derived, quick-reference | inference-engine, memory, session-search, loop-prevention, plugin, mcp, agents, skills, secrets, document-processing | rebuild, verify, configure | current, superseded-by, warning |
| `llmsetup-custom-code.md` | recovery-archive, appendix | plugin, loop-prevention, mcp, web-search, inference-engine, client, privilege-escalation, gpu, boot, secrets | restore, configure, operate, explain | current, warning |
| `llmsetup-agent-prompts.md` | verbatim, appendix | agents, skills, memory, loop-prevention, privilege-escalation, web-search, secrets, reverse-engineering, auditor | rebuild, configure, explain | current, historical |
| `flash_next.md` | implementation-snapshot, measurement, decision-record | inference-engine, moe, model, quantization, gpu, client, boot, system-optimization | configure, operate, tune, explain | current |
| `prefill.md` | measurement, decision-record | moe, dense, model, quantization, gpu, inference-engine, client, apple-silicon | tune, explain | current, historical |
| `qwen27b.md` | measurement, implementation-snapshot | model, quantization, gpu, metal, inference-engine | explain, tune | not-installed, experiment, historical |
| `mac_bench.md` | measurement, decision-record | inference-engine, dense, moe, model, quantization, metal, mlx, splash, gpu, memory | tune, explain, troubleshoot, configure | current, experiment, supersedes |
| `agent_security_risks_general.md` | measurement, decision-record | agents, memory, plugin, mcp, privilege-escalation, client | explain, troubleshoot, configure, rebuild | current |
| `minicpm.md` | implementation-snapshot, quick-reference | dense, model, vm, gpu, client, privilege-escalation | operate, configure, troubleshoot | current, historical |
| `small_model_failure.md` | measurement, decision-record, appendix | dense, model, agents, inference-engine | explain, tune, troubleshoot | historical |
| `nvunlock_freeze.md` | incident-report, measurement | boot, gpu, system-optimization, inference-engine, model | troubleshoot, explain | historical, warning |
| `unsloth.md` | glossary, appendix, derived | quantization, model | explain | current |

---

## Common lookups by tag

- **`rebuild`** → `llmsetup-onepage.md`, then `llmsetup-current.md`.
- **`restore`** → `llmsetup-custom-code.md` (inventory maps artifact → live path → hash).
- **`verbatim` / `agents` / `skills`** → `llmsetup-agent-prompts.md`.
- **`reverse-engineering` / `auditor`** → `llmsetup-agent-prompts.md` (the `coding-sysadmin`
  body: investigation protocol, decision-tree statuses, golden paths, audit cadence, and the
  read-only auditor mode).
- **`tune` / `quantization` / `context`** → `flash_next.md`, `prefill.md`, `unsloth.md`;
  on Apple Silicon also `mac_bench.md`.
- **`apple-silicon` / `metal` / `mlx` / `splash`** → `mac_bench.md` (full M4/16 GB benchmarks,
  incl. §9.10's llama.cpp 64 K cap and §10's Splash Qwen4-35B-A3B run; Splash needs macOS 26.4+);
  `qwen27b.md` Apple Silicon brief for the 27B artifact specifically.
- **`boot` / `warning` / `troubleshoot`** → `nvunlock_freeze.md`, and §7 of
  `llmsetup-current.md`.
- **`vm` / `gtx970-vm`** → `minicpm.md` (Dory2.0-4B `last_loop`; MiniCPM5-2B retired).
- **`not-installed` / `experiment`** → `qwen27b.md`; also the removed models/artifacts in
  `prefill.md` and `llmsetup-custom-code.md` §10.
- **`agents` / `memory` / `privilege-escalation` / `security`** → `agent_security_risks_general.md` (4-tier threat model, memory poisoning evidence, defensive architecture).
- **`secrets`** → configuration sections of `llmsetup-current.md` and
  `llmsetup-custom-code.md`; values are `{file:...}` references only.
