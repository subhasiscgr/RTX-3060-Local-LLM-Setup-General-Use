# Local LLM stack — one-page rebuild sheet

Derived from `llmsetup-current.md`, which remains authoritative. Values below are this
machine's reference, not requirements; re-derive them on the target host.

**System.** Single-user, offline-first agent workstation. An OpenCode V2 client talks to
**three local engine profiles, never more than one resident**: a 35B MoE engine with
in-process model switching and an idle unload, a separate ~125B MoE process with one resident
model and a host-resident expert arena, and a dense 12B vision-capable llama.cpp engine. All
three are ordinary OpenAI-compatible providers; model selection is the user's only action and
start/swap/eviction/exit cleanup are automatic. Cloud selection releases all local engines.

**Memory and search.** The durable memory plugin owns the local `nomic-embed-text-v1`
embedder (768-d, in-process Transformers.js) and captures session summaries on idle using the
session's provider. It is the only embedding path in scope here: **web search has no embedding
or reranking step** — its former reranker was removed. A separate client plugin gives
zero-token `/search` over past OpenCode sessions through a TUI popup and a command-palette
entry; it reads the client's SQLite history in-process and adds no model tool.

**Research guards (outside the prompt).** A research-ledger plugin fingerprints results so a
reworded query cannot masquerade as new evidence, and withdraws a repeating tool after three
identical argument/outcome pairs, then withdraws every tool and interrupts on a second retry.
A Playwright/Firefox fallback handles bot-blocked pages (webfetch → browser → Wayback → third
party). Per-model sampling guards (mild repetition penalty plus a forced-answer message at the
reasoning-budget boundary) break single-completion loops.

**Agent step cap — tell the user.** OpenCode **stops an agent after a maximum number of model
steps per turn** (roughly one tool-call round): on the final step tools are removed and the
model must finish in text; new user input resets the allowance. The cap is **per agent**, set
with `agents.<id>.steps` in `opencode.json(c)` or `steps:` in agent front-matter, and can be
**removed entirely** by omitting the field. Ask the user which agents to cap and at what value
instead of copying this machine's numbers; verify effective values with `opencode debug agents`.

> **Warning before any stress or optimization test** (first vision request, new
> context/cache size, thermal or throughput run): if the boot chain runs a vendor
> **firmware-unlock loader** before the OS, disarm it first — OS entry first in `BootOrder`,
> auto-run marker off, console unsuppressed — and know the firmware one-time boot key. A
> freeze can leave the machine unbootable before the boot manager. If no such loader exists,
> nothing to disarm, but still note the boot key.

## Build order

1. Dedicated no-atime volume for weights, engines, tokenizers, profiles and logs.
2. Install the two MoE engines; pin one revision; launch the large model by a start/stop/status
   script with no in-process unload.
3. Fetch model weights, tokenizers, expert profiles and projectors; verify projector hashes
   against the engines' own pins.
4. Write per-model configs, including vision sections where applicable: CPU encoder, output
   ceiling and an input floor in the 384–512 band below the prompt batch. Restart the process
   after any config edit. Verify `/health` and `/v1/models` modalities and one known-content
   image request with a human present (a prior low-floor test froze this host).
5. Build the dense llama.cpp engine; verify `/health`, one text request and one image request;
   make it pidfile-aware.
6. Register all three providers/models in the client; verify a tool-calling round trip on each.
7. Install the lifecycle plugin and test all transitions, including cloud eviction and exit
   cleanup.
8. Install the memory plugin with provider inheritance; verify capture and recall.
9. Install the session-search npm plugin in `plugins`; verify `/search` finds an older session
   with no model turn.
10. Install the browser fetch fallback and the research-ledger plugin; add the per-model
    sampling guards; **ask the user about the step cap** and apply their values (or none);
    verify repeat detection, blocked-domain escalation, the blocked-retry rejection, the second
    retry interrupt, the ledger tool and a forced-budget answer.
11. Register the three MCP servers — `exa`, `github`, `web-search` — and verify secrets
    resolve from files. No document-processing MCP is registered; the untested `library` server
    was removed and will be rebuilt separately.
12. Add agents/skills; confirm each skill is actually advertised (non-empty `description`),
    not just present on disk; include delegation and loop rules in the global instructions.
13. Apply system optimizations, reboot, and confirm cold-start-on-first-use with no engines
    left after exit.

## Verification (minimum)

- Cold `/health` reports unloaded; model ids on each port are as expected; one engine resident.
- Switching families stops the previous engine; cloud selection unloads exactly once.
- Interactive exit leaves no resident models and no orphan servers.
- Memory `add`/`search` works and capture uses the local provider.
- `/search` opens with no model turn and `Enter` lands on the matched message.
- Ledger: a reworded repeat is detected; retry escalation and the step cap behave as chosen.
- On a unified-memory Apple target: GPU in-use stays under the wired cap at the chosen
  context, and decode is spot-checked at a real long-position prompt, not only at position 0.
- Context limits agree between engine `/health` and client `limit.context` after a reload.
- Plugin load lines in the client log appear once per configured plugin.

## Configuration surface

- Client config: providers/models, `plugins`, MCP servers, `agents.<id>.steps`, default agent.
- Global instructions: durable rules only (tools, evidence, safety, long-running work).
- File-based secrets (mode 600), never inline; environment variables for movable paths.
- Boot warning and host-specific elevation/polkit rules live in the full manifest, not here.
- Full source of the custom tools, scripts and tuned parameters is in `llmsetup-custom-code.md`
  in this directory. Those parameters are **hardware-dependent**: copy them blindly only when
  the target machine is near-exact to this one; otherwise re-derive them.

## Cross-platform note — budget Apple Silicon

This sheet's reference host is the PC above; [`mac_bench.md`](mac_bench.md) benchmarks a
second target (M4 base, 16 GB unified memory) and its numbers do not transfer. Budget
Apple hardware is far less forgiving for local LLMs: one shared memory pool under a hard
wired GPU cap (12,288 MiB there), no separate-VRAM slack, and Metal dequantization of
mixed IQ/K quants with no integer tensor-core path. The same Qwen 27B IQ3_XXS that decodes
at ~32 tok/s on the RTX 3060 PC runs at 4.5 tok/s (2.2 with MTP) capped at 32K context on
the M4, while a uniform Q4_0 Gemma 12B is the viable production choice there — expect
~9 tok/s at real ~15K agentic positions even so. The 2026-12-21 state of that host is a
sparse MoE, and the engine matters as much as the quant: llama.cpp with a pruned
`Qwen4-33B-A3B` caps at **64 K with the vision projector off** (§9.10), while **Splash
1.9.1** streams the full 23.4 GB Unsloth `Qwen4-35B-A3B-UD-IQ2_XXS` from SSD at
**344–352 tok/s prefill** with 128 K context (§10). Splash has an OS floor — **macOS 26.4
or newer on Apple silicon** (M3+ for the app), no build for macOS 15.x or 26.0–26.3 — so on
an older Mac llama.cpp is the only option. Cold prefill, not decode, is the cost of a long
prompt on both engines, and shrinking the context moves the wall to auto-compaction
(25.3% of wall clock at `CTX=32768`); keep the client's declared context equal to the
engine's. Two transferable cautions: choose quants
for a uniform, kernel-friendly format on the target GPU, not file size alone; and never
point memory auto-capture at the resident local engine on a small unified-memory host
(it can be handed repeated ~16K-token prompts and starve real sessions — see
`mac_bench.md` §8A.3; leave capture off or use a cloud provider/model for it). Brief in
[`qwen27b.md`](qwen27b.md) §"Apple Silicon (M4, 16 GB)".

## Out of scope

The document-processing pipeline is being rebuilt and is deliberately absent from this sheet
and from `llmsetup-current.md`; no MCP server for it is registered. It will get its own
Markdown file in this directory once it is in a workable state; until then neither manifest
should be edited for changes to that pipeline.
