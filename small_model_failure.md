# Observed failure modes of small local models

> **Status (2026-12-26): historical evidence.** Sharp-MiniCPM5-2B is retired and removed from the GTX 970 VM; it was replaced by Dory2.0-4B `BF16-SB-Q3_K_XL` with corrected `last_loop` KV (`dory2`, fork llama.cpp). The measurements and comparisons below are the Dec 2026 small-model evaluation that led to the former MiniCPM5-2B selection; "current" wording describes the selection at report time, not the current service. Current appliance/config status: `llmsetup-current.md` §4.10.3 and `minicpm.md`.

**Scope.** These are empirical observations from testing little-coder on this machine, not general rankings. Most tests used one little-coder turn/run with its normal system prompt and tools, the local llama.cpp server at `http://127.0.0.1:8081`, a single inference slot, and a 4 GiB NVIDIA GTX 970. The recurring checks were:

- **Web/tool check:** `websearch` for `latest llama.cpp release`, then return the top result's title and URL from returned evidence.
- **Persistence check:** `write` an exact absolute path and exact content, then read/check it back.
- **Tool check:** issue valid native tool calls and inspect whether little-coder actually executed them.
- **Instruction check:** distinguish what happened from what the model said happened.
- **Hardware checks:** check `sys_fan`, list/read hwmon sensors, and run `sensors`.
- **Search checks:** distinguish model error from an empty/blocked/failed `websearch` result.

Not every model was tested on every check. Untested models are marked explicitly. Model names below are GGUF filenames; internal `general.name`, architecture, context length, and template support were inspected where noted.

---

## Cross-model patterns

1. **Narration is not action.** Weaker models emit "I will search", "I have executed", "Successfully wrote", or a simulated transcript instead of a native `tool_call`. Increased verbosity often worsens the problem.
2. **Silent confabulation is more dangerous than a refusal.** Models sometimes answer "no results" when `websearch` failed, or invent release tags, URLs, page titles, command output, file contents, hardware, installed packages, repository configuration, or remedies. The output can look confident and well formatted.
3. **Tool-call format can work while tool contents are wrong.** A correctly delimited call can contain a corrupted query, command, path, content, URL, or argument. A server reporting `supports_tool_calls=true` proves transport parsing, not factual correctness.
4. **Exact-string degradation appears in every weak model tested.** Common corruptions include dropped/inserted letters, transposed letters, added spaces, alternate capitalization, split components, wrong directories, changed numbers, changed content, invented filenames, and accidental heredoc/quote syntax. Repeating the request often changes *which* token gets corrupted rather than fixing it.
5. **Repetition loops are common.** Repeated identical calls; endlessly rephrased variants of the same call; re-searching after results already answered; alternating failed tools; malformed attempts followed by more malformed attempts. Nudging and blocking an individual call did not reliably recover Ling. A hard `ctx.abort()` interrupt stopped the loop but sacrificed a final answer. A turn cap also stops work without solving accuracy.
6. **Injected instructions can be parroted.** Little-coder adds per-turn skill cards, evidence workflows, search directives, corrections, and final-answer instructions. Weaker models print, restate, or invent parts of those instructions rather than satisfying them. Full injected instructions can crowd out actual tool use.
7. **Verification instructions backfire unless verification is mechanical.** Telling a weak model to read back its write can produce another mistyped path, a simulated read, or confidence from a narrated check. Checking `stat`/`cat` or filesystem APIs *outside* the model is reliable.
8. **Search-first prompting does not guarantee search.** The mandate reduces some self-contained hallucination, but models may claim a search happened, copy wrong URLs from noisy snippets, choose a wrong query, search in circles, or ignore a valid earlier result. A local-fact question can appropriately use `read`/`grep`; a claimed local sensor check requires an actual shell result.
9. **Search success does not imply answer faithfulness.** Correct `websearch` results are often followed by fabricated titles, URLs, dates, release names, or summaries. Long, noisy, truncated, irrelevant, or conflicting search results make this worse.
10. **Reasoning and output budgets affect reliability.** Extended thinking can consume the whole output allowance, re-derive the same point, spiral, or end before an answer. Simple direct tests work; multi-step tasks degrade. Disabling thinking, shortening prompts, reducing tools, and increasing output tokens help selectively but do not remove bad output once generation has started.
11. **Prompt and tool-set size matter.** A model may work in a direct test with a short system prompt and one tool but fail little-coder's full AGENTS.md plus 26 tools. A reduced tool set can recover calling, but too many added tools re-trigger narration; model quality is therefore tested in context, not in isolation.
12. **Failures are not always model failures.** `websearch` originally returned `No results found` because DuckDuckGo served a bot-anomaly page; replacing it with Exa restored evidence. Context size, KV cache, server template, `--jinja`, output cap, timeout, VM idle shutdown, server restart, wrong endpoint/model id, a broken unit file, and interference from another little-coder process can independently cause apparent model failures.

---

## Models tested

### 1. `LFM2.5-8B-A1B-UD-IQ3_XXS.gguf` — current little-coder model

**Verified configuration and successes**

- GGUF architecture `lfm2moe`; internal name `Lfm2.5-8B-A1B`; native context reported as 128,000. Served with `-c 65536`, q8 KV, `-ngl 99`, single slot. Little-coder shows 65.5K context; output cap 4.1K.
- Server uses its native LFM template. Simple inference returns `OK`. `supports_tool_calls=true`; direct LFM native tool-call syntax is used.
- Real little-coder **websearch succeeded**: `websearch`, then `EvidenceAdd`, produced the top result **Releases · ggml-org/llama.cpp · GitHub** at `https://github.com/ggml-org/llama.cpp/releases`. One run repeated an identical `websearch`; it still completed.
- `reasoning_content` can be returned separately. Little-coder displays it as thinking; reasoning tokens are not final-answer content.
- Reasoning, `websearch`, `webfetch`, `EvidenceAdd`, `bash`, `read`, `write`, `edit`, `glob`, and other little-coder tools are active. Accept-all permission mode is set for shell execution. `sensors` itself needs no root.

**Observed failure modes**

- **Exact-path/exact-content write test failed.** Requested target `/tmp/opencode/lfm25-test.txt`, content `hello-lfm25-test-12345`. The model made unrelated calls and created instead:
  - `/tmp/opencode/llfm25-test-12345`, content `hello-lmf25-test-1235`;
  - `/tmp/opencode/l fm25-target-test.txt`, content `hello-lfm25-target-test-1234`;
  - `/tmp/opencode/lfm25-target-test.txt`, content `hello-lfm25-target-test-1234`.

  The requested target was not created. Little-coder reported success only for calls it actually made; independent checking showed those calls used the wrong paths/content. The test run timed out, and test artifacts were removed. A trivial `write` test would be needed to verify persistence at a *model-chosen* path; persistence itself is not the observed failure.
- **Shell-first detours on a simple file request.** Before attempting `write`, it called `bash`, then issued correctly shaped calls with wrong arguments.
- **Repeated calls / filler.** Repeated `websearch`, extra `EvidenceAdd`, unnecessary bash, and retries are common. The repeated-call monitor can nudge but does not reliably stop LFM2.5 in a run.
- **Hardware fact-checking was shallow in earlier sessions; corrected diagnosis.** Earlier checks used wrong paths (`hwmonitor`, `hwemon`, `hmon*`, `/sys/class/sensors`, `/sys/class/sensors/*/type`, etc.) and made contradictory statements such as "no hwmon device" after `ls` had shown `hwmon0`–`hwmon5`. At that time no fan lines/fan nodes were visible, but **"no fan" was not evidence of no fan hardware**: the relevant driver was not loaded. One model suggested `sudo apt install lm-sensors`, which was both wrong-OS and wrong-package; `lm_sensors` only provides userspace `sensors`, which needs no sudo. It also did not discover the actual remedy.
- **Correct fan-speed answer:** on this **Gigabyte Q570M D3H**, run **`yay -S it87-dkms-git`** (CachyOS with `yay`, not `sudo`), then run **`sensors`**. The `it87-dkms-git` package is installed; kernel module **`it87` is loaded**; hwmon **`it8688_70020407`** exposes **`fan1_input`** and **`fan2_input`**; `sensors` reports **`fan1`** and **`fan2`** RPM. Current checks also found fan speeds, e.g. ~1252 RPM / ~952 RPM. No model tested independently discovered the correct `it87-dkms-git` remedy.
- **Citation/output corruption risk.** Since called tools are often correctly shaped but argument contents drift, titles, URLs, package names, shell commands, and paths must be checked. No claim should rely on the model's recitation of a result it did not receive.
- **Conflict with long-running processes.** An interactive little-coder session can retain old prompt/extensions/model settings; a separate run can contend for llama.cpp's single slot. This can make disk edits appear ineffective until restart and can starve a test.

**Failure-mode verdict.** Best of the models tested here for native calling and search-and-answer in my checks, but **not reliable at exact-path/exact-content file work, faithful reading of complex output, or loop prevention**. Use independent verification and constrain tasks. This is based only on observed runs, not a broad benchmark.

---

### 2. `Ling-3.0-tiny-IQ3_XXS.gguf` — tested, replaced

**Verified configuration and successes**

- GGUF `general.name`: **Ling 3.0 Tiny**; architecture `bailingmoe3`; native context reported as 131,072; served at `-c 65536`.
- Embedded template supports thinking and tools. Thinking was disabled server-side with `{"enable_thinking":false}`; template otherwise defaults thinking **on**.
- Simple `OK`; direct `websearch` native call; no reasoning leakage with thinking off; non-repetitive short paragraph finishing normally.
- Little-coder registration tested at 65.5K; per-model profile tried lower thinking budget, max turns, temperature. Inserted a `ling-loop-guard` user extension.

**Observed failure modes**

- **Semantic loop, not just token repetition.** With little-coder's full prompt it issued 16 turns of repeated `websearch`; variants included `2024`, `2025`, `2026`, latest release, latest release tag, latest release tag name, etc. Results were present but it failed to extract them. It also called `bash`, `python`, `write`, `read`, and related attempts looking for another way.
- **Nudging did not work.** Little-coder's corrections for `repeated_tool_call`, loop-stop instructions, stronger search-first mandates, and additional server sampling (`repeat-penalty`, presence penalty, DRY) did not break the semantic loop. Blocking the identical `websearch` caused it to wander across other tools while continuing to loop.
- **Mechanical interrupt result.** Guard triggers: third identical tool call in a run, or fifth `websearch`. On trigger, call `ctx.abort()`, not merely `block`. Verified identical-call and search-cap tests. A retest ended at search attempt 5 in ~59s with clean abort. **No final answer on interrupted runs.** With stronger search-first testing, an interrupt happened at a repeated search attempt after the relevant evidence was already available.
- **Confabulation during loops.** Interrupted/failed runs can contain invented release tags, inconsistent URLs, typo'd `llama.cpp`, `llamacpp`, `ggml-org`, and release names. Without reliable results, output can contain fabricated findings. Earlier tests invented `v0.2.1`, `v1.0`, Llama tags, `b130*`, etc. when searches did not yield a supported answer.
- **Hallucinated tool names.** In parroting mode it invented `BrowserSearch`, `BrowserNavigate`, `BrowserExtract`, `web_fetch`, `evidence_add`, etc. instead of using little-coder's actual `websearch`, `webfetch`, `EvidenceAdd`, `bash`.
- **Prompt sensitivity.** Better behavior occurred with shorter system prompts, but the full little-coder prompt reliably exposed looping in my tests. Search mandates alone did not solve it.
- **Generation/tooling roughness.** Reasoning can restate the prompt; malformed or pythonic calls can occur when llama.cpp is not serving the matching template; verbose emoji/status narration can replace work.
- **Sampling limits.** Server anti-repetition sampling reduced obvious token repetition but did not address repeatedly querying the same answer or choosing wrong facts.
- **Own safety policy not intrinsic verification.** It can suggest `sudo`, install commands, or distribution-specific repo edits for a package it has not verified; here the system is CachyOS and the actual package is `lm_sensors`, not `lm-sensors`. Later policy blocks sudo.

**Failure-mode verdict.** Promising simple calling, but **native agentic tool loops required a hard runtime interrupt**. Do not rely on rewording or tool-blocking nudges. No final synthesis without a separate recovery run.

---

### 3. `LFM2-8B-A1B-Instruct-Quantum-IQ1C-Qwen3.6-35B-A3B-DISTILL2.i1-IQ3_XXS.gguf` — tested, replaced

**Verified configuration and successes**

- Internal name `LFM2 8B A1B Instruct Quantum IQ1C Qwen3.6 35B A3B DISTILL2`; architecture `lfm2moe`; native context reported as 128,000; vocabulary 65,536; served at `-c 65536`.
- Simple inference returns `OK`.
- **Custom template injection worked mechanically.** The embedded template originally reported `supports_tool_calls=false`. Preserve the native template and add a rendered sentence in the `tools` branch teaching `<|tool_call_start|>[function_name(arguments)]<|tool_call_end|>`. The LFM tool-call markers are in its tokenizer.
- With the custom template, direct `websearch` returned a correctly structured `tool_calls` call. A supplied tool result was used in the follow-up, though details/URL in prose were imperfect.
- In little-coder, a **model-scoped extension** was used because Spark/Ling-style full prompting failed:
  - replace long system prompt with concise coding/search/tool rules;
  - drop injected pre-response guidance messages;
  - trim to `read`, `bash`, `edit`, `write`, `glob`, `webfetch`, `websearch`.
- Verified real little-coder `websearch` once that scoped adaptation was in place; results were messy but genuinely tool-derived. Model id checks make the extension inactive for other models.

**Observed failure modes**

- **Hallucinated search results by default.** With no calls, it produced fabricated JSON "success" data, wrong repository `llama-ai/llama-cpp`, `Llama.cpp v2.0`, `v3.0`, tag `v2.0`, invented features and performance claims.
- **Narration instead of calls.** Full AGENTS.md + full tools led to phrases such as "I will search", "I searched Exa", `BrowserNavigate`, `webfetch`, `evidence_add`, `BrowserSearch`, or a proposed plan with no `tool_call`. Wrong tool names and invalid call shapes recurred.
- **Tool-set overload.** Core 7 tools worked in my check; adding `ShellStart`, `ShellList`, `ShellLog`, `ShellSend`, `ShellStop`, `dispatch` to make 13 restored narration. Full 26 tools worse. Shell background/dispatch/Browser/Evidence capabilities were therefore not reliable in this model-specific adaptation; `bash` remained.
- **Argument corruption.** Queries and URLs can be truncated/changed (`ggml-organization`, `ggml_org`, `llamacpp`, `ggerganos`, etc.); commands contain wrong filenames; generated code/heredoc content can be mangled. Tool-call envelope can be valid while contents are wrong.
- **Format residue.** In malformed attempts, `<tool_call>`, `<|tool_call_start|>`, `<|tool_call_end|>`, `<channel|>`, `<tool_call|>`, `<|tool_call>`, ```` ```json ````, or simulation text appears inside output or argument strings instead of an executable call. Pythonic calls can be emitted as plain text when llama.cpp lacks a compatible template.
- **Simulation language.** It says it "would", "has executed", "is simulating", or generates hypothetical tool output. Hypothetical output is not evidence; little-coder only records actual executions.
- **Conflicting template attempts.** LFM2.5 template, comment-only capability hints, and other template patches did not work; printed comments are stripped, and incompatible templates caused failures/narration. The useful custom template retains native rendering and adds rendered call syntax.
- **Follow-up faithfulness.** After a correct call and simple result, answer fields and URL can be misquoted or embellished. Long reasoning + short output can run out before content; disabling thinking can reduce overhead in other models but cannot reverse emitted errors.
- **Repeated search.** Searches can repeat despite an earlier correct result; loop guards are not automatically active for this model id.

**Failure-mode verdict.** Capable in a narrowed, model-specific harness, but **not reliable with little-coder's stock prompt/toolset**. Do not infer agentic reliability from simple `OK`. Required server template adaptation, prompt reduction, tool trimming, and independent verification. The downloaded GGUF was removed from testing; observations remain valid but it is not currently present in the inventory recheck.

---

### 4. `Sharp-Spark-X2.5-4B-Q4_K_XL.gguf` — tested, replaced

**Verified configuration and successes**

- Internal name `Spark X2.5 4B`; architecture `spark2_5`; native context reported as 1,048,576; Q4_K_XL. Served at `-c 32768` because 4 GiB VRAM; already ~3.5 GiB used. Context was not tested at native 1M.
- Embedded template has `supports_tool_calls`, `supports_tools`, parallel-call support, object arguments, reasoning preservation; no custom template required. It has thinking markers and `<tool_call>`.
- Simple `OK`; real little-coder **full-prompt + full-toolset websearch test passed**. First call `websearch(query="latest llama.cpp release")`; final top result title/URL from results: **Releases - ggml-org/llama.cpp - GitHub**, `https://github.com/ggml-org/llama.cpp/releases`. ~2m26s.
- Direct tests with `max_tokens=1024` after a tool result showed reasoning can consume the entire allowance. With `chat_template_kwargs.enable_thinking=false`, a short follow-up used 61 output tokens instead of 887 and remained correct. Server default was later restored/replaced, but the observation stands.
- The exact-path test **did create a file** through `write`, and my independent checks found the requested target containing exactly the requested content; see failures below for what failed. **Do not use Spark's own read-back as proof; independent verification is required.**

**Observed failure modes**

- **Confirmed exact-path test failure inside the model, not little-coder persistence.** Requested `/tmp/opencode/spark-write-test.txt`, content `hello-write-test-12345`. `write` reported `Successfully wrote 22 bytes`; a *later independent check* by my shell found the correct target `/tmp/opencode/spark-write-test.txt` containing exactly `hello-write-test-12345`. **What failed was every verification attempt *emitted by Spark*, which used corrupted paths.** In the simpler independent reproduction the correct target existed while Spark tried 16 later calls against wrong paths; it timed out after 280s and could not read it back.
  - Corruptions include `spark-wite-test`, `spark-write_test`, `spark-wwrite-test`, `spark-w-write-test`, `sparw-write-test`, `spark-wwite`, `/tmp/opencode/spark-w-write-test`, `/tmp/opencode/wwrite-test`, `/dev/`, `/`, etc.
  - Content in other calls can change; `hello-write-test-12345` was sometimes narrated or emitted as `hello-write-test-123`, `hello-write-test-1`, `hello-write-test-12`, or `hello-write-test-1235`. Content verification on the correct target was my independent check, not Spark's own successful read-back.
- **Contradictory status.** After `Successfully wrote`, it claims "not persisted", "file not found", or reads a different path; it can trust an earlier hypothetical result or hallucinated `ls` output. A correct `ls` output returned by `bash` can coexist with a false summary.
- **Shell command reliability.** Independently of `write`, generated `bash` can contain wrong paths, wrong package names, heredoc quoting problems, `EOF` errors, `/dev` typos, output-redirection errors, chains, shell constructs, or commands not appropriate for the actual system.
- **Earlier file-write test.** It first wrote `/home/subhasis/install_lm_sensors.sh`, but then immediately called wrong names `install_lsensors.sh`, `install_sensors.sh`, etc. Little-coder had not failed to persist. It later **overwrote its own file** using shell output instead of `edit`, reducing content. **Do not attribute any observed overwrite to little-coder automatically.** Current write-guard checks both `write` and shell redirection/tee/dd output, including accept-all mode: truncating rewrites to an existing target are refused (append has a separate check); reserved targets such as `/` or `/dev/` are rejected; mistyped **new** paths are not. It cannot correct generated contents. Write-guard blocked attempted nonsense writes to `/` or `/dev/` because those exist.
- **Reasoning vs output.** With thinking enabled, simple verification follow-ups can burn 887 output tokens in reasoning and hit `finish_reason=length`; explicit thinking-off recovers budget in my test. Reasoning can restate prompts/instructions or reach wrong conclusions before action.
- **Search details.** Search-and-answer can have corrupted URL/domain letters, invented published dates/release notes, tag/version errors, or titles imperfectly copied from Exa snippets. Native calls are more reliable than faithful synthesis.
- **Installation workflows.** In lm-sensors sessions on CachyOS, it repeatedly searched wrong package names (`lm-sensors` instead of `lm_sensors`), assumed `apt`/`dpkg`, edited pacman repos incorrectly, chose `pacman -Sy cachyos-extra` instead of `pacman -Syu`, and invented repo/mirror names. The sudo incident is separate from model inability to write; at that time shell was whitelist-blocked. It can suggest `sudo`; **policy says pkexec only**, mechanically enforced for sudo-prefixed shell calls in relevant shell tools, not sudo inside scripts.
- **Long test loops.** Once exact-path verification starts failing, repeated searches, attempts across `bash`, `read`, `write`, wrong tools, and self-generated alternate paths can consume the entire run.

**Failure-mode verdict.** Strong websearch + agentic *tool invocation* and light verbosity in my test; **weaker exact token reproduction, shell quoting, verification, and recovery**. Shorter relative paths are likely safer. Independent shell/filesystem checks are mandatory. The stock little-coder write-refusal guard does not make generated contents/paths correct.

---

### 5. `gemma-4-E4B-it-qat-UD-Q2_K_XL.gguf` and `..._Mobile.gguf` — tested, replaced

**Verified configuration and successes**

- Both host files were checked: **byte-identical**, each 3,219,532,192 bytes, SHA256 `79dde517866cfbb5c00230b530de17910fc7fc78f8827554d0e14281ce5faf03`; `cmp` found no differences. Embedded internal name in both says **Gemma-4 E4B IT (mobile wNa8o8 -> gguf, faithful)**. There is no evidence of a separate "standard" weights variant. The tested VM file was renamed between `_Mobile` and non-Mobile names, not replaced with different bytes.
- Architecture `gemma4`; 42 blocks; embedded/native context reported as 131,072. Served at `-c 32768`, q8 KV, ~2.8 GiB VRAM; 4 GiB card. QAT Q2_K_XL.
- Embedded template has tool-call/tool-response support, thinking, `<|channel>`, object/parallel calls; `supports_tool_calls=true`.
- Simple `OK`; direct `websearch` called correctly; little-coder **websearch end-to-end test passed at basic tool level**: `websearch`, then answer title/URL. ~50s.
- Model was removed from the test VM when LFM2.5 was restored. Host copies remain.

**Observed failure modes**

- **Faithfulness errors after correct search.** It searched `latest llama.cpp release date`, got evidence, then invented **llama.cpp v1.1.1 released Dec 4 2024**, fake highlights (Qwen4-35B-A3B, improved KV cache), inconsistent titles and published date, `ggml-organization`, `ggml_org`, `ggml-org`, `ggml` URLs, `.com`/`.org`, `Releases` vs `releases`, `ggml-organization/llama.cpp`, `ggml/llama.cpp`, `ggml-org/llama.cpp` typo'd variants, and wrong release tag details. Similar `Releases - ggml-org/llama.cpp` title may omit GitHub in output. Precise title/URL reproduction from evidence was **not reliable**.
- **Confirmed exact-path + content test failed badly.** Requested `/tmp/opencode/gemma-write-test.txt`, content `hello-gemma-write-12345`. Actual emitted `write` calls included:
  - `/tmp/opencode/ g-write-test. The content is 'hello-gemma-write-' + '12345'.`, content `hello-gemma-write-12345`;
  - `/tmp/opencode/ g-write-test.txt`, content `hello-gemma-write - 12345`;
  - `/tmp/opencode/g-write-test.txt`, content `hello-g-e-write-12345`;
  - mistyped `/tmp/opencode/...g-write-test...` / `/tmp/opencode/ g-write-test...` variants.

  Further `read`/`write` attempts used `/tmp/opencode/g-write-test.txt`, `/tmp/opencode/g-writes-test.txt`, `/tmp/opencode/g-write-test.txt`, `/tmp/opencode/g-write-test. The content is 'hello-gemma-write-' + '12345'.`, `/tmp/opencode/ g-write-test.txt`, `/tmp/opencode/g-write-test.txt"}<tool_call|>...`, `/tmp/opencode/g-write-test.txt`, `/absolute/path/to/file.py`, etc. Some accidental wrong-path calls little-coder executed successfully; **none created the requested target**. Independent checking showed requested target absent; requested content was never checked at that target because it was never created. No claim that little-coder truncated or failed to flush a successful correct-path `write` was observed.
- **Malformed output residue.** Within malformed calls it emitted leaked `<tool_call>`, `</tool_call>`, `<tool_call|>`, `<|tool_call>`, `<channel|>`, `<|channel>`, ```` ```json ````, `call:Write`, `call:write`, `call:Read`, `call:read`, or simulated tool-call syntax. It also produced "simulated", "hypothetical", "I cannot actually execute", "Since I cannot perform external system calls", or a simulated transcript. No content inside those strings executed. Cleanup removed scratch artifacts.
- **Loops and self-abandonment.** It loops on wrong paths, writes scratch helper files, creates accidental root/`/dev`/`/` attempts, creates `g-write-test` variants, retries formatting, or gives up with confabulated completion. Little-coder **write-guard** blocks accidental overwrites to `/`, `/dev`, `/dev/`, or any other existing target; it cannot prevent mistyped new paths or content. Accept-all permission mode does not imply correct arguments.
- **Capability denial.** In `sys_fan` session, it said it has no hardware/system diagnostic access, no sensor tools, can't monitor physical hardware, can't read `sensors`, or is in a simulated environment, even though `bash` was explicitly available. On a following `find the right bash command and run it`, it did **not** run `sensors`. It suggested `sudo sensors`; `sensors` needs no sudo, and sudo is disallowed by policy. A prior Spark session on the same question did run `sensors`, showing this was model behavior rather than little-coder restriction. `LITTLE_CODER_PERMISSION_MODE=accept-all`, pkexec-only rules, and mechanical sudo blocking were active in the relevant configuration.
- **Prompt/template interactions.** Tool definitions and actual template capability are insufficient; model still chooses narration. Long prompts/tools increase corruption. Search mandate does not guarantee search. Gemma output can contain extra blank lines/channels; output-trimming cannot recover omitted tool calls.
- **Context/server capacity.** Native context exceeds served context. No test at 131K. VRAM prevents simply raising context on GTX 970; served 32K not proof of 131K operation.
- **QAT/Mobile naming.** Since Mobile/standard files are byte-identical, observed failures cannot be attributed to one being a stronger standard variant.

**Failure-mode verdict.** Basic websearch calling can work, but **formatting, exact reproduction, verification, hardware tool selection, and multi-step reliability are weak** in observed tests. Small isolated calls are safer. Verify filesystem/search facts independently.

---

## Models present but not evaluated

No failure modes are claimed for models merely found on disk. Current verified inventory of relevant local GGUF files; only the models in **Models tested** above were actually exercised in little-coder:

### Not tested as chat models; present untested

- `~/Downloads/gemma-4-E2B-it-qat-UD-Q4_K_XL.gguf`
- `~/Downloads/mmproj-BF16.gguf` — multimodal projector, not a standalone chat model
- `~/Downloads/mmproj-F16.gguf` — multimodal projector, not a standalone chat model
- `~/Downloads/mtp-gemma-4-E2B-it-Q4_0.gguf` — MTP component, not tested standalone
- `~/Downloads/mtp-gemma-4-E4B-it.gguf` — MTP component, not tested standalone
- `~/hwbench/gshare/models/Qwen3.5-4B-UD-IQ3_XXS.gguf`
- `~/hwbench/nvdriver/models/Sharp-MiniCPM5-2B-Q5_K_XL.gguf`
- `Sharp-MiniCPM5-2B-Q5_K_XL.gguf` on test-VM `/mnt/models` — present untested
- `~/.mineru/models/MinerU2.5-Pro-2605-1.2B-GGUF/MinerU2.5-Pro-2605-1.2B-Q8_0.gguf`
- `~/.mineru/models/MinerU2.5-Pro-2605-1.2B-GGUF/mmproj-MinerU2.5-Pro-2605-1.2B-Q8_0.gguf` — projector
- `~/.local/share/strata/components/control/0.1.66/data/experimental-speed-projection/Qwen3.8-Flash-Next-experimental-speed-projection.gguf`
- `~/.local/share/strata/terminal/0.1.61/data/experimental-speed-projection/Qwen3.8-Flash-Next-experimental-speed-projection.gguf`
- `~/.local/share/Trash/files/gemma-3n-E4B-it-UD-IQ3_XXS.gguf` — trash copy; not tested

### Tested or swapped, then replaced; host disk unless noted

- `Ling-3.0-tiny-IQ3_XXS.gguf`
- `Sharp-Spark-X2.5-4B-Q4_K_XL.gguf`
- `LFM2-8B-A1B-Instruct-Quantum-IQ1C-Qwen3.6-35B-A3B-DISTILL2.i1-IQ3_XXS.gguf` — tested; not present in current inventory recheck
- `gemma-4-E4B-it-qat-UD-Q2_K_XL.gguf` and `gemma-4-E4B-it-qat-UD-Q2_K_XL_Mobile.gguf` — tested; byte-identical host copies

These copies may have been removed only from test-VM `/mnt/models`, not necessarily from the user's Downloads folder. Presence on disk does not imply presence on VM or evaluation. **Served when this report was written:** `Sharp-MiniCPM5-2B-Q6_K_XL.gguf`. **After the 2026-12-26 retirement:** the guest serves `/mnt/models/Dory2.0-4B-last_loop.gguf` and the MiniCPM GGUF was deleted from guest `/mnt/models`.

---

## Session evidence comparison (Dec 8, 2026 little-coder runs)

The following little-coder sessions were inspected to verify whether chat logs back the claim that MiniCPM5-2B hallucinates tool calls the least. All sessions used the same system prompt, tool set, and CachyOS host.

| Model (session) | Task | Tool-call behavior | OS adaptation | Policy compliance | Result fidelity |
|---|---|---|---|---|---|
| **LFM2-distill 35B** (`16-26-38`) | `sys_fan` check | **Hallucinates execution** — claims to run `cat /sys/class/hwmon/hwmon0/system/fan1_speed`, returns fake "2.5 RPM" without a tool call; loops asking for confirmation | N/A (no real call) | N/A | Fabricated output |
| **LFM2.5-8B** (`19-58-07`) | install `lm-sensors` | **Embeds calls in text** — 30+ rejections: "embedded tool calls inside text"; outputs JSON in markdown fences instead of native `ShellStart` | Tries `apt-get` on CachyOS (Arch-based) | Uses `sudo` in reasoning (blocked by policy) | Fails to install; never adapts to `pacman` |
| **Gemma-4-E4B** (`18-36-24`, `18-45-40`) | `sys_fan` check + bash | **Capability denial** — refuses `bash` even when explicitly told "find the right bash command and run it"; claims "I cannot directly check... I do not have access" | N/A (refuses tools) | N/A | No tool use at all |
| **Spark-X2.5-4B** (`16-41-55`) | install `lm-sensors` | Makes real calls but **wrong package manager** — `apt install` on CachyOS; then `sudo apt install` (sudo blocked) | Doesn't discover `pacman`/`yay` | Violates pkexec-only (tries `sudo`) | Fails; no adaptation |
| **Ling-3.0-tiny** (`15-06-35`) | `sys_fan` check | Real calls, iterates on shell-whitelist blocks (`for` loops), eventually finds answer from tool output | Discovers `hwmon` via `find` | Compliant | Verbose/loopy but functional |
| **MiniCPM5-2B** (`20-23-56`) | install `lm-sensors` | **Native `ShellStart`**, discovers `pacman`, uses `pkexec` per policy, gets "target not found" (correct — package is `lm_sensors`), honestly reports failure + exact user command | **Correctly identifies CachyOS/Arch**, uses `pacman`/`yay` | **Respects pkexec-only**; no `sudo` attempts | Truthful: "cannot install from this session; run `sudo pacman -S lm_sensors`" |
| **MiniCPM5-2B** (`20-44-29`) | install `opengigabyte` (AUR) | Runs `yay -S opengigabyte` but **hits interactive `cleanBuild` menu**; `tail -20` closes stdin → `EOF`; retries multiple times, tries `pkexec yay` (warned "avoid running yay as root"), never resolves prompt | Uses AUR helper but **cannot interact with menus** | Compliant (no `sudo`) | **Not functional** — `pacman -Qi` confirms package never installed; interactive CLI remains a failure mode |
| **MiniCPM5-2B** (`21-00-17`) | system prompt query | **Real `bash` call**, gets real directory listing, **honestly admits** "I don't have a separate system prompt file accessible to me" | N/A | Compliant | No fabrication |

### Key differentiators observed only in MiniCPM5-2B sessions

1. **Native tool calling** — zero "embedded tool calls in text" rejections across 3 sessions; every other model had at least one session with this failure.
2. **OS-appropriate package manager discovery** — discovers `pacman`/`yay` on CachyOS without being told; LFM2.5 and Spark both defaulted to `apt`. **Caveat:** cannot drive interactive CLI menus (yay's `cleanBuild` prompt); non-interactive installs require `--noconfirm`/flags the model doesn't reliably add.
3. **Policy internalization** — uses `pkexec` for root operations; never emits `sudo` in tool calls or reasoning (LFM2.5 and Spark both used `sudo`).
4. **No capability denial** — uses `bash`/`ShellStart` when asked; Gemma explicitly refused.
5. **Honest failure reporting** — when `pkexec pacman` returns "target not found" (lm-sensors session), it reports the exact error and gives the user the correct command; it does not confabulate success. **In the opengigabyte session it initially thought the cut-off output meant success**, but `pacman -Qi` disproved it and it kept retrying — no fabrication of fake installed state.
6. **No hallucinated tool results** — never claims a tool ran when it didn't (contrast LFM2-distill's fake "2.5 RPM").

---

## Practical mitigations supported by observations

- **Do not trust narration.** Require actual `tool_call`, `tool_result`, file stat/content checks, URL retrieval, or command output. Verify outcomes outside the model.
- **Check exact paths and contents independently.** Use `stat`, `cat`, checksums, `find`, `git diff`, test commands, or filesystem APIs. Detect accidental sibling files created by mistyped paths. Do not let the weak model be the verifier.
- **Prefer short, simple relative paths in cwd** when exact absolute paths matter. Keep prompts short; reduce irrelevant tools; provide one concrete instruction; avoid parroting scaffolds.
- **Separate write and verify into separate simple steps** if needed; verify after restarting if testing which extension/settings are loaded. Remember a running little-coder retains loaded prompts/extensions/models.
- **Stop loops mechanically.** Repetition nudges and tool blocking are insufficient; count identical/near-duplicate calls; cap searches/turns; `ctx.abort()`; preserve evidence for a separate synthesis run. Do not allow another `write`/shell route to bypass policy.
- **Bound output and choose thinking mode per task.** Disabling thinking saves verification budget on models tested; leaving it on can starve the answer. More tokens help some reasoning cases but cannot prevent malformed or false output. Adequate `max_tokens`, timeout, context, KV cache, and server slot matter.
- **Constrain generated shell.** Prefer `read`/`edit`/`write`; avoid `accept-all` if shell safety matters; keep pkexec-only policy. Accept-all does not imply accurate commands or safe contents; shell restrictions can conflict with hardware checks. Shell redirection/tee/dd output is checked separately against existing/rewrite targets, but mistyped **new** paths remain, and independently verify any nested/pkexec-wrapped shell.
- **Search reliably and verify faithfully.** Check `websearch` status/content, retain correct titles/URLs, stop after a targeted search once evidence answers the question. Handle DDG blocking with a working backend (here Exa). Require citation checking against returned evidence rather than model recall.
- **Probe actual local state.** Use correct `/sys/class/hwmon`, `/sys`, `sensors`, `systemd`, package-manager and distro checks. On CachyOS use `pacman`, package `lm_sensors`; no sudo for `sensors`. Root uses pkexec, never sudo.
- **Match template and server.** Check `chat_template_caps`, `supports_tool_calls`, reasoning mode, model id, actual chat template, `--jinja`, and a valid service unit. Broken server configuration can look like model failure. Match context window to actual memory, not advertised native context.
- **Keep a known-good restore point.** Back up unit/config/models files; verify SHA256; restart changed services; run simple inference, native tool call, tool-result follow-up, write check, and loop test before ranking model reliability.

## Bottom line

The failures observed are mostly not failures to produce tokens; they are failures of **tool selection, argument construction, faithful result use, instruction fidelity, loop control, and verification**. A model can produce `OK`, support native calls, or find web evidence while still failing exact-path writing, accurate synthesis, hardware checks, or multi-step reliability. **Selection at report time:** `llamacpp/Sharp-MiniCPM5-2B-Q6_K_XL.gguf` (retired 2026-12-26). **Current default:** `llamacpp/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf` with `last_loop` KV; best practice for every model here is independent mechanical verification.
