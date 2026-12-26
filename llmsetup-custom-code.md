# Custom code and tuned parameters — recovery archive

**Purpose.** Keep the full source of locally written tools and the exact parameters of tuned
off-the-shelf components so a lost setup does not require reinventing them. Companion to
`llmsetup-current.md` (authoritative manifest) and `llmsetup-onepage.md` (condensed rebuild
sheet), both in this directory.

**Scope rule.** Custom code, and any path with documented host-specific hurdles, is archived
in full. Components that can be downloaded and have worked unmodified are represented only by
their pins and parameters. Source files below are copies of the live files at generation time;
the live path, byte count and SHA-256 are given with each block.

**Secrets.** No credential values are stored here: client secrets are `{file:...}` references,
and commented-out credential examples were excluded from the effective memory config.

> **Hardware caveat — do not copy parameters blindly.** Every size, port budget, context, KV
> setting, quant, thread count, VRAM reserve, DPI/floor and timeout below is a function of this
> host's resources. Copy those values only when the target machine's hardware is **near-exact**
> to this one; otherwise re-derive them from the target's actual RAM, VRAM, compute capability
> and storage. The code and mechanisms are reusable; the numbers are not. Reference specs are
> recorded in the next section.

## Machine specs (reference, not requirements)

| Item | Value |
|---|---|
| Recorded | 2026-11-27, from the live host (commands: `lscpu`, `free -h`, `nvidia-smi`, `lsblk`, `df -h`, `swapon --show`) |
| OS / kernel | CachyOS; Linux 7.3.6-1-cachyos; x86_64 |
| CPU | 11th Gen Intel Core i5-11400, 6 cores / 12 threads, 2.60 GHz base, 4.40 GHz max |
| Memory | 46 GiB total |
| GPU | NVIDIA GeForce RTX 3060, 12,288 MiB VRAM, driver 620.73.04, compute capability 8.6 (sm_86), 2115 MHz boost, 170 W power limit |
| Dedicated model volume | /dev/nvme1n1p1, 232.9 GB, ext4, label `llm`, mounted `/mnt/llm` (229 G usable shown by `df`, 72 G free at capture) |
| Other storage | OS: btrfs `OS` on sda2 (mounted at `/var/log`); btrfs `Game` on nvme0n1p1; vfat `/boot` and 973 MB ESP on sda |
| Swap | zram0 8 G priority 100; `/mnt/llm/swapfile` 8 G priority 40 |
| Client / runtimes | OpenCode v2.4.2; Node v26.13.0; Python 3.14.10 |

## Inventory

| Artifact | Live path | Bytes | SHA-256 (first 16) |
|---|---|---:|---|
| Loop-prevention plugin (`research-ledger`) | `/home/subhasis/.config/opencode/plugins/research-ledger/README.md` | 3168 | `9817551d4648dc39` |
| Loop-prevention plugin (`research-ledger`) | `/home/subhasis/.config/opencode/plugins/research-ledger/index.ts` | 45656 | `65677a8d1057dc06` |
| Engine lifecycle supervisor plugin (`polystrata`) | `/home/subhasis/.config/opencode/plugins/polystrata/index.ts` | 24504 | `23f5d366885f7a08` |
| Web-search MCP server (custom Python port) | `/home/subhasis/.config/opencode/mcp/web-search/README.md` | 4125 | `f8ab20d137839439` |
| Web-search MCP server (custom Python port) | `/home/subhasis/.config/opencode/mcp/web-search/server.py` | 82309 | `4631dc470ee59b0c` |
| Browser fetch fallback (`pwfetch`) | `/home/subhasis/.local/bin/pwfetch` | 4362 | `f9f772fc8450686b` |
| Model start scripts | `/mnt/llm/start-server.sh` | 585 | `86d6b307cf59d6e6` |
| Model start scripts | `/mnt/llm/run-gyro-m.sh` | 2313 | `2c9604d36b03dab9` |
| Model start scripts | `/mnt/llm/serve-gemma12b.sh` | 1893 | `725a0e305a57bffb` |
| Shell and desktop plumbing with documented hurdles | `/home/subhasis/.config/fish/config.fish` | 2937 | `82c4c0bbecd452b0` |
| Shell and desktop plumbing with documented hurdles | `/home/subhasis/.local/bin/polkit-agent` | 2299 | `9ea7f17882f54ee8` |
| Shell and desktop plumbing with documented hurdles | `/home/subhasis/.local/bin/sway-multi` | 1679 | `feca2b99367e1b76` |
| Shell and desktop plumbing with documented hurdles | `/home/subhasis/.config/sway/output-setup.sh` | 2979 | `79cf737e80895f56` |
| Shell and desktop plumbing with documented hurdles | `/home/subhasis/.config/sway/config` | 4458 | `2f648c4289fedea4` |
| Shell and desktop plumbing with documented hurdles | `/home/subhasis/.config/systemd/user/llm-lan-polystrata.service` | 303 | `d5d4b82c7d666088` |
| Shell and desktop plumbing with documented hurdles | `/home/subhasis/.config/systemd/user/llm-lan-strata.service` | 299 | `e30842865227e8e6` |
| Tuned configuration parameters | `/home/subhasis/.config/opencode/opencode.json` | 4157 | `2bf2862b414f6203` |
| Tuned configuration parameters | `/home/subhasis/.config/opencode/cli.json` | 125 | `8cf4d5cc184ed7e9` |

## 1. Loop-prevention plugin (`research-ledger`)

Locally written OpenCode V2 plugin. Detects result-level research loops and any tool loop by canonical arguments + outcome hash, injects the ledger card, escalates to tool withdrawal and run interrupt. Hooks and fingerprint rules are tuned here; do not reinvent from the prose alone. Refreshed 2026-11-30 to the live 45,656 B implementation: thresholds `LOOP_WARN = 2` / `LOOP_BLOCK = 3` and a text-tool-call recovery controller (mid-generation stream watch plus idle fallback). `llmsetup-current.md` §4.14 is the authoritative narrative.

**`/home/subhasis/.config/opencode/plugins/research-ledger/README.md` — 3168 bytes, sha256 `9817551d4648dc393f732c449bf37b84217d2e3b80a0fe865f0556938cd6bd95`**

````markdown
# research-ledger

A session-scoped research checkpoint for OpenCode. It records what the agent is trying to find,
what it has settled, what it already tried, and which domains block it, so that progress survives
compaction and a repeated call is caught by its **result**, not by its wording.

## Why

A reworded query is not a new attempt if it returns the same result set. Prompt rules alone cannot
enforce that: the model cannot see its own earlier results reliably after compaction, and sampling
penalties cannot reach across a turn. This plugin makes "have I done this already?" a file read.

## Files

- State: `~/.local/share/opencode/research-ledger/<sessionID>.json` (one per session, atomic writes)
- Log: `~/.local/share/opencode/research-ledger/plugin.log` (rotated at 512 KB)

Every hook body is wrapped in `try/catch`; a plugin failure is logged and never breaks the session.

## Hooks

| Hook | Effect |
| --- | --- |
| `session.prompt` | Captures the first task text as `goal`; clears the per-turn streak so a tool removed in one turn is available in the next. |
| `tool.execute.before` | Records the attempt (`n`, last seen) for searches, fetches and network shell commands (`pwfetch`, `curl`, …). |
| `tool.execute.after` | Fingerprints the result, counts repeats, detects blocked pages and failed fetches. |
| `session.context` | Injects the `[research-ledger]` card once research has started, plus the escalation directive. At `streak >= 3` it removes the repeating tool from that one request. |
| `session.compaction` | Re-injects the card as a checkpoint so the post-compaction model reads the ledger instead of restarting discovery. |
| `session.experimental.idle` | Deletes ledgers for sessions that never did research and never used the tool explicitly. |

## Result fingerprint

Whole-text hashes are too brittle: two identical searches return snippets with different
timestamps and ordering. The fingerprint depends on the tool:

- **Search**: the canonical set of URLs in the result (tracking parameters stripped). A reworded
  query that returns the same links gets the same fingerprint.
- **Page / shell**: a bottom-k sketch of 5-word shingles, so a page with shifted ads or counters
  still matches.

Results shorter than 24 normalized characters are ignored: empty output is not a loop.

## Escalation

| Signal | Action |
| --- | --- |
| Same result twice (`streak >= 2`) | Directive: do not reword; change instrument or mark unverified. |
| Same result three times (`streak >= 3`) | The repeating tool is removed for the next request. |
| Two failed fetches to one domain | Directive: `pwfetch`, then Wayback, then a third-party page. |

## `ledger` tool

The model's explicit checkpoint API:

- `init` — `goal`, `done_when`
- `candidate` — `name`, `price`, `light`, `date`, `fields`
- `verify` — mark a candidate's facts confirmed
- `open` / `close` — unresolved questions
- `note` — a fact that does not fit a candidate
- `status` — render the current card
- `reset` — delete this session's ledger

## Enable / disable

Registered in `~/.config/opencode/opencode.json` under `plugins`. Remove that entry to disable.
````

**`/home/subhasis/.config/opencode/plugins/research-ledger/index.ts` — 45656 bytes, sha256 `65677a8d1057dc065c8a09ef5dcaf9020b5cc8dbeb6b6b2c7d97ece35dcc2278`**
````typescript
import { Plugin } from "@opencode/plugin"
import { createHash } from "node:crypto"
import {
  appendFileSync,
  existsSync,
  mkdirSync,
  readFileSync,
  renameSync,
  statSync,
  unlinkSync,
  writeFileSync,
} from "node:fs"
import { homedir } from "node:os"
import { join } from "node:path"

// Research ledger for OpenCode.
//
// A session-scoped checkpoint that survives compaction. It records what the agent is trying to
// find, which candidates it has settled, what it already tried, and which domains block it.
//
// The point is to make "have I done this already?" a file read instead of an act of memory.
//
// Two detectors share one ledger:
//   1. Research evidence. A repeated search or page is detected by its *result fingerprint*,
//      not by its wording: searches compare the canonical set of result URLs, pages compare a
//      bottom-k shingle sketch. A reworded query that returns the same links is caught.
//   2. Any tool. Every other call is keyed by (tool, canonical arguments) and paired with a
//      hash of its outcome. Repeated calls with the same key *and* the same outcome are a
//      no-progress loop: warn at LOOP_WARN, remove the tool for one request at LOOP_BLOCK. Identical
//      arguments alone are not enough -- a growing log or a changed file is progress.
//
// A removed tool cannot run, so execute.after never fires for it and the repeat counter cannot
// advance. A local model may keep emitting the call after its schema is withdrawn, which used to
// leave it looping on "Tool is not available" until the user aborted. execute.before therefore
// counts the rejected retries, fails the call with a reason the model can act on, withdraws every
// tool on the next request, and interrupts the run on the retry after that.
//
// Hooks used:
//   session.prompt      capture the task goal, reset the per-turn streak
//   session.context     inject the progress card, and the escalation directive
//   session.compaction  checkpoint before the transcript is summarised
//   session.experimental.idle  drop ledgers for sessions that never did research
//   tool.execute.before record the attempt, count blocked retries, clear a stale block
//   tool.execute.after  fingerprint the result, detect novelty, count no-progress repeats
//
// Nothing here is allowed to break a session: every hook body is wrapped and logs failures.

const DIR = join(homedir(), ".local/share/opencode/research-ledger")
const LOG = join(DIR, "plugin.log")
const MAX_LOG = 512 * 1024

// No-progress loop thresholds, counted in repeated outcomes (the first call counts as 1).
// LOOP_WARN is the first warning, LOOP_BLOCK disables the tool for a request.
const LOOP_WARN = 2
const LOOP_BLOCK = 3

// ---------------------------------------------------------------- state

interface Candidate {
  name: string
  fields: Record<string, string>
  status: "open" | "verified"
}

interface Attempt {
  key: string
  tool: string
  n: number
  last: string
  label?: string
  hash?: string
  novel?: boolean
}

interface State {
  sessionID: string
  created: string
  updated: string
  goal: string
  doneWhen: string
  candidates: Candidate[]
  attempts: Record<string, Attempt>
  results: Record<string, number>
  blocked: Record<string, number>
  open: string[]
  notes: string[]
  streak: number
  repeat: number
  failStreak: number
  lastHost: string | null
  lastTool: string | null
  lastLabel: string | null
  lastSignature: string | null
  lastPrompt: string
  blockedTool: string | null
  blockedRetries: number
  calls: number
  compactions: number
  explicit: boolean
  recoveries: number
  lastRecoveryKey: string
}

function now() {
  return new Date().toISOString()
}

function emptyState(sessionID: string): State {
  return {
    sessionID,
    created: now(),
    updated: now(),
    goal: "",
    doneWhen: "",
    candidates: [],
    attempts: {},
    results: {},
    blocked: {},
    open: [],
    notes: [],
    streak: 0,
    repeat: 0,
    failStreak: 0,
    lastHost: null,
    lastTool: null,
    lastLabel: null,
    lastSignature: null,
    lastPrompt: "",
    blockedTool: null,
    blockedRetries: 0,
    calls: 0,
    compactions: 0,
    explicit: false,
    recoveries: 0,
    lastRecoveryKey: "",
  }
}

function statePath(sessionID: string) {
  const safe = String(sessionID).replace(/[^A-Za-z0-9_-]/g, "")
  return join(DIR, `${safe}.json`)
}

function ensureDir() {
  if (!existsSync(DIR)) mkdirSync(DIR, { recursive: true })
}

function log(message: string) {
  try {
    ensureDir()
    if (existsSync(LOG) && statSync(LOG).size > MAX_LOG) writeFileSync(LOG, "")
    appendFileSync(LOG, `${now()} ${message}\n`)
  } catch {
    // logging must never break a session
  }
}

function load(sessionID: string): State | null {
  try {
    const path = statePath(sessionID)
    if (!existsSync(path)) return null
    const parsed = JSON.parse(readFileSync(path, "utf8")) as State
    return { ...emptyState(sessionID), ...parsed }
  } catch (error) {
    log(`load failed for ${sessionID}: ${String(error)}`)
    return null
  }
}

function loadOrCreate(sessionID: string): State {
  return load(sessionID) ?? emptyState(sessionID)
}

function save(state: State) {
  try {
    ensureDir()
    state.updated = now()
    const path = statePath(state.sessionID)
    const tmp = `${path}.tmp`
    writeFileSync(tmp, JSON.stringify(state, null, 1))
    renameSync(tmp, path)
  } catch (error) {
    log(`save failed for ${state.sessionID}: ${String(error)}`)
  }
}

function remove(sessionID: string) {
  try {
    const path = statePath(sessionID)
    if (existsSync(path)) unlinkSync(path)
  } catch (error) {
    log(`remove failed: ${String(error)}`)
  }
}

// ---------------------------------------------------------------- normalisation

function normText(value: string) {
  return value
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, " ")
    .trim()
    .replace(/\s+/g, " ")
}

function normUrl(value: string) {
  try {
    const url = new URL(value)
    const host = url.hostname.replace(/^www\./, "")
    const path = url.pathname.replace(/\/+$/, "")
    const params = [...url.searchParams.entries()]
      .filter(([key]) => !TRACKING.has(key.toLowerCase()) && !key.toLowerCase().startsWith("utm_"))
      .sort(([a], [b]) => a.localeCompare(b))
    const query = params.length ? `?${params.map(([k, v]) => `${k}=${v}`).join("&")}` : ""
    return `${host}${path}${query}`
  } catch {
    return normText(value)
  }
}

function hostOf(value: string): string | null {
  try {
    return new URL(value).hostname.replace(/^www\./, "")
  } catch {
    const match = value.match(/https?:\/\/([^/\s)]+)/i)
    return match ? match[1].replace(/^www\./, "").toLowerCase() : null
  }
}

function networkShell(command: string) {
  // Match an actual client binary, not a URL that happens to appear in an argument.
  return /\b(pwfetch|curl|wget|lynx|links|w3m|httpie|requests|urllib|httpx)\b/i.test(command)
}

function canonicalJson(value: unknown): string {
  if (value === null || typeof value !== "object") return JSON.stringify(value) ?? "null"
  if (Array.isArray(value)) return `[${value.map(canonicalJson).join(",")}]`
  const record = value as Record<string, unknown>
  return `{${Object.keys(record)
    .sort()
    .map((key) => `${JSON.stringify(key)}:${canonicalJson(record[key])}`)
    .join(",")}}`
}

function attemptKey(tool: string, input: unknown): string | null {
  const value = input as Record<string, unknown> | null
  if (!value || tool === "ledger") return null
  const name = tool.toLowerCase()
  const text = (...keys: string[]) => {
    for (const key of keys) {
      const item = value[key]
      if (typeof item === "string" && item.trim()) return item
    }
    return null
  }
  // Fetch first: a fetch has a URL, a search has a query, and some tools carry both.
  const url = text("url", "href", "link")
  if (url && (name.includes("fetch") || url.startsWith("http"))) {
    return `fetch:${normUrl(url)}`
  }
  const query = text("query", "q", "search", "prompt")
  if (query && name.includes("search")) {
    return `search:${normText(query)}`
  }
  const command = text("command", "cmd")
  if (command && (name === "shell" || name === "bash" || name.includes("shell"))) {
    // A network command is research; a local command is just a tool call with arguments.
    if (networkShell(command)) return `shell:${normText(command).slice(0, 160)}`
    return `cmd:${hashText(normText(command).slice(0, 400))}`
  }
  // Every other tool: identical arguments are the loop signal. Canonical JSON makes key order
  // and whitespace irrelevant, so a re-serialised repeat cannot disguise itself.
  return `${name}:${hashText(canonicalJson(value).slice(0, 200_000))}`
}

function isResearchKey(key: string) {
  return key.startsWith("fetch:") || key.startsWith("search:") || key.startsWith("shell:")
}

function labelFor(tool: string, input: unknown): string {
  const value = input as Record<string, unknown> | null
  if (!value) return tool
  for (const field of ["path", "filePath", "file", "command", "query", "url", "pattern"]) {
    const item = value[field]
    if (typeof item === "string" && item.trim()) return `${tool} ${short(item, 70)}`
  }
  return tool
}

function hashText(value: string) {
  return createHash("sha1").update(value.slice(0, 400_000)).digest("hex").slice(0, 16)
}

// Tracking parameters differ between two visits to the same page; they are not evidence.
const TRACKING = new Set([
  "utm_source",
  "utm_medium",
  "utm_campaign",
  "utm_term",
  "utm_content",
  "gclid",
  "fbclid",
  "msclkid",
  "ref",
  "ref_src",
  "spm",
])

function urlsIn(text: string): string[] {
  const found = text.match(/https?:\/\/[^\s"'<>)\]]+/gi) ?? []
  const set = new Set<string>()
  for (const raw of found) {
    const cleaned = raw.replace(/[.,;:!?]+$/, "")
    const norm = normUrl(cleaned)
    if (norm) set.add(norm)
    if (set.size >= 40) break
  }
  return [...set].sort()
}

// Bottom-k sketch of word shingles: two pages with the same content share their smallest
// hashes even when ads, timestamps or counters shift a few words.
function minhash(normalized: string, k = 5, size = 16): string {
  const words = normalized.split(" ").filter(Boolean)
  if (words.length < k) return `mh:${hashText(normalized)}`
  const shingles = new Set<string>()
  for (let i = 0; i + k <= words.length && shingles.size < 4000; i += 1) {
    shingles.add(words.slice(i, i + k).join(" "))
  }
  const nums: number[] = []
  for (const shingle of shingles) {
    nums.push(parseInt(createHash("sha1").update(shingle).digest("hex").slice(0, 8), 16))
  }
  nums.sort((a, b) => a - b)
  return `mh:${nums
    .slice(0, size)
    .map((n) => n.toString(16))
    .join(",")}`
}

// A search returns evidence as a set of links; a page returns content. Fingerprint each the
// way its sameness is actually observable.
function fingerprint(tool: string, text: string, normalized: string): string {
  if (tool.toLowerCase().includes("search")) {
    const urls = urlsIn(text)
    if (urls.length >= 3) return `urls:${hashText(urls.join("|"))}`
  }
  return minhash(normalized)
}

function resultText(result: unknown): string {
  if (!result) return ""
  const value = result as Record<string, unknown>
  if (typeof value.content === "string") return value.content
  if (Array.isArray(value.content)) {
    return value.content
      .map((part) => {
        const item = part as Record<string, unknown>
        return typeof item?.text === "string" ? item.text : typeof item?.uri === "string" ? item.uri : ""
      })
      .join("\n")
  }
  if (typeof value.output === "string") return value.output
  try {
    return JSON.stringify(value.output ?? value)
  } catch {
    return ""
  }
}

function isBlockedError(message: string) {
  return /\b(403|429|503)\b/.test(message)
}

// ---------------------------------------------------------------- rendering

function short(value: string, limit: number) {
  const text = value.replace(/\s+/g, " ").trim()
  return text.length > limit ? `${text.slice(0, limit - 1)}…` : text
}

function progress(state: State) {
  const total = state.candidates.length
  const done = state.candidates.filter((candidate) => candidate.status === "verified").length
  return { total, done, complete: total > 0 && done === total && state.open.length === 0 }
}

function duplicates(state: State): Attempt[] {
  return Object.values(state.attempts)
    .filter((attempt) => attempt.novel === false && attempt.n >= 1)
    .sort((a, b) => b.n - a.n)
    .slice(0, 3)
}

function renderCard(state: State): string {
  const { total, done, complete } = progress(state)
  const lines: string[] = ["[research-ledger]"]

  if (state.goal) lines.push(`goal: ${short(state.goal, 160)}`)
  if (state.doneWhen) lines.push(`done_when: ${short(state.doneWhen, 160)}`)

  if (state.repeat >= LOOP_WARN) {
    lines.push(
      `repeat: ${state.lastLabel ?? state.lastTool ?? "tool"} x${state.repeat} with identical arguments and outcome` +
        (state.repeat >= LOOP_BLOCK ? " -> disabled for this request" : ""),
    )
  }

  if (total > 0) lines.push(`progress: ${done}/${total} verified, ${state.open.length} open`)
  if (state.open.length) {
    lines.push(`open: ${state.open.slice(0, 5).map((item) => short(item, 60)).join("; ")}`)
  }

  const repeated = duplicates(state)
  if (repeated.length) {
    lines.push("already tried (same result, do NOT repeat):")
    for (const attempt of repeated) {
      const label = attempt.label ?? attempt.key.replace(/^(search|fetch|shell|cmd):/, "")
      lines.push(`  - ${attempt.tool} "${short(label, 70)}" x${attempt.n}`)
    }
  }

  const blocked = Object.entries(state.blocked).filter(([, count]) => count >= 2)
  if (blocked.length) {
    lines.push(
      `blocked: ${blocked
        .slice(0, 3)
        .map(([host, count]) => `${host} (${count}x)`)
        .join(", ")} -> pwfetch, then Wayback, then a third-party page`,
    )
  }

  if (complete) {
    lines.push(
      "STATUS: the current candidate set is complete. If the task is finished, answer now; " +
        "otherwise add the remaining candidates before answering.",
    )
  } else if (state.open.length) {
    lines.push(`next: ${short(state.open[0], 100)}`)
  } else if (total > 0) {
    const pending = state.candidates.find((candidate) => candidate.status !== "verified")
    if (pending) lines.push(`next: verify ${pending.name}`)
  }

  return lines.join("\n")
}

function loopStreak(state: State) {
  return Math.max(state.streak, state.repeat)
}

function intervention(state: State): string | null {
  const streak = loopStreak(state)
  const tool = state.blockedTool ?? state.lastTool ?? "the tool"
  if (streak >= LOOP_BLOCK) {
    if (state.streak >= LOOP_BLOCK) {
      const advice =
        tool === "shell"
          ? "The shell tool is disabled. Use a different tool, or answer with what you already have."
          : "Use a different instrument: pwfetch via shell, the Wayback Machine, or an accessible third-party page."
      return [
        "[ledger] STOP. Your last calls returned results you already had.",
        `"${tool}" is temporarily disabled because this is a no-progress loop, not a transient failure.`,
        advice,
        "If none of those can settle it, record the gap with the ledger tool and answer with what you have.",
      ].join(" ")
    }
    return [
      `[ledger] STOP. ${tool} was called ${state.repeat} times in a row with identical arguments and no change.`,
      `${tool} is temporarily disabled because this is a no-progress loop, not a transient failure.`,
      "Do not retry the same call or an equivalent one.",
      "Answer with what you already have, or use a genuinely different tool.",
      state.blockedRetries > 0
        ? "You already retried the disabled tool; every tool is withdrawn for this request, so reply in plain text now."
        : "",
    ]
      .filter(Boolean)
      .join(" ")
  }
  if (streak >= LOOP_WARN) {
    if (state.streak >= LOOP_WARN) {
      return [
        `[ledger] Your last ${LOOP_WARN} calls returned the same result set as an earlier call.`,
        "Do not reword the query. Change instrument (search -> pwfetch/Wayback/third-party) or mark the item unverified.",
      ].join(" ")
    }
    return [
      `[ledger] ${tool} has now been called ${state.repeat} times with identical arguments and no change.`,
      "If this is not making progress, stop and change approach before the next call.",
    ].join(" ")
  }
  if (state.failStreak >= 2) {
    return [
      "[ledger] Two fetches to the same domain failed with 403/503.",
      "Do not retry that URL. Run `pwfetch \"<url>\"` through shell, then try Wayback, then a third-party page.",
    ].join(" ")
  }
  return null
}


// ---------------------------------------------------------------- recovery controller

// A local model may emit a tool call as plain text (for example
// <tool_call><function=shell><parameter=command>...</parameter></function></tool_call>)
// and stop there. The call never reaches the tool executor, so no tool hook sees it and
// the session just ends. This controller watches the assistant text stream, interrupts the
// run, and submits the warning as a new prompt so the model gets one more chance to call
// the tool properly.
const TOOL_CALL_OPEN = /<tool_call>|<function=|<parameter=|<invoke\s/i
// A real malformed call is the *tail* of the message: the block starts a line and the closing
// tag is followed by nothing but whitespace. Prose that quotes the markers, a report about the
// plugin, or this comment must never trigger an interrupt.
const TOOL_CALL_TAIL =
  /(?:^|\n)[ \t]*(?:<tool_call>[\s\S]*?<\/tool_call>|<function=[\s\S]*?<\/function>|<invoke\b[\s\S]*?<\/invoke>)[ \t]*$/i
// At idle a model may have stopped mid-call and never emitted the closing tag. Require the
// opening tag to own its line and be followed by more lines, so a prose sentence that merely
// mentions the marker cannot match.
const TOOL_CALL_OPEN_TAIL =
  /(?:^|\n)[ \t]*<tool_call>[ \t]*\n[\s\S]*$|(?:^|\n)[ \t]*<function=[^\n]*\n[\s\S]*$|(?:^|\n)[ \t]*<invoke\b[^\n]*\n[\s\S]*$/i
const MAX_RECOVERIES = 3

// Fenced blocks and inline code are documentation, not a call. Mask them before matching so a
// backticked or fenced example in an answer cannot abort the answer. Masking keeps the string
// length and newlines, so match offsets still line up with the original text.
function maskCode(text: string): string {
  const blank = (block: string) => block.replace(/[^\n]/g, " ")
  return text
    .replace(/```[\s\S]*?```/g, blank)
    .replace(/~~~[\s\S]*?~~~/g, blank)
    .replace(/`[^`\n]*`/g, blank)
}

// True when `index` sits inside a fence that has not been closed yet. A model streaming a
// fenced example emits the opening fence, then the call, then the closing fence; before the
// closing fence arrives the block looks like a real call at the tail, so the match position
// decides. Checked on the original text because a closed fence is masked out above.
function insideFence(text: string, index: number): boolean {
  let open = false
  for (const line of text.slice(0, index).split("\n")) {
    if (/^[ \t]*(```|~~~)/.test(line)) open = !open
  }
  return open
}

function tailToolCall(text: string, allowUnterminated: boolean): string | null {
  // Trim only the end: leading whitespace is part of the patterns and trimming it would shift
  // the offsets used by insideFence.
  const visible = maskCode(text).replace(/\s+$/, "")
  if (!visible.trim() || !TOOL_CALL_OPEN.test(visible)) return null
  const complete = visible.match(TOOL_CALL_TAIL)
  if (complete) {
    const at = complete.index ?? 0
    if (insideFence(text, at)) return null
    return complete[0].trim()
  }
  if (!allowUnterminated) return null
  const open = visible.match(TOOL_CALL_OPEN_TAIL)
  if (!open) return null
  if (insideFence(text, open.index ?? 0)) return null
  return open[0].trim()
}

function lastUserText(messages: any[]): string {
  for (let i = messages.length - 1; i >= 0; i--) {
    const message = messages[i]
    const role = message?.role ?? message?.info?.role ?? message?.message?.role
    if (role !== "user") continue
    const parts = message?.parts ?? message?.content ?? message?.message?.parts ?? message?.info?.parts
    if (Array.isArray(parts)) {
      return parts
        .map((part: any) => (typeof part === "string" ? part : part?.text ?? part?.content ?? ""))
        .join("")
    }
    if (typeof parts === "string") return parts
    if (typeof message?.text === "string") return message.text
    return ""
  }
  return ""
}

function lastAssistantMessage(messages: any[]): { id: string | null; text: string } {
  for (let i = messages.length - 1; i >= 0; i--) {
    const message = messages[i]
    const role = message?.role ?? message?.info?.role ?? message?.message?.role
    if (role !== "assistant") continue
    const id = message?.id ?? message?.info?.id ?? message?.message?.id ?? null
    const parts = message?.parts ?? message?.content ?? message?.message?.parts ?? message?.info?.parts
    if (Array.isArray(parts)) {
      // Prefer visible text. Fall back to reasoning only when the message has no text, so a
      // thinking block that merely plans a call cannot trigger a recovery on its own.
      const texts: string[] = []
      const reasoning: string[] = []
      for (const part of parts) {
        if (typeof part === "string") {
          texts.push(part)
          continue
        }
        if (typeof part?.text === "string") texts.push(part.text)
        else if (typeof part?.content === "string") texts.push(part.content)
        else if (typeof part?.reasoning === "string") reasoning.push(part.reasoning)
      }
      return { id, text: texts.join("") || reasoning.join("") }
    }
    if (typeof parts === "string") return { id, text: parts }
    if (typeof message?.text === "string") return { id, text: message.text }
    return { id, text: "" }
  }
  return { id: null, text: "" }
}

async function recoverFromTextToolCall(
  ctx: any,
  sessionID: string,
  messageID: string | null,
  text: string,
  why: string,
  allowUnterminated: boolean,
): Promise<boolean> {
  const block = tailToolCall(text, allowUnterminated)
  if (!block) return false
  const state = loadOrCreate(sessionID)
  // Dedupe by the message that carried the call, so the stream path and the idle path cannot
  // both fire for one incident. The text hash is only a fallback when no message id is known.
  const key = messageID ? `msg:${messageID}` : `txt:${hashText(block.slice(0, 4000))}`
  if (state.lastRecoveryKey === key) return false
  if (state.recoveries >= MAX_RECOVERIES) {
    log(`recovery exhausted for ${sessionID} (${state.recoveries}x)`)
    return false
  }
  state.recoveries += 1
  state.lastRecoveryKey = key
  save(state)
  log(`recovery ${state.recoveries} for ${sessionID} via ${why} (${block.length} chars)`)
  try {
    await Promise.race([
      ctx.session.interrupt({ sessionID }).then(() => true),
      new Promise<boolean>((resolve) => setTimeout(() => resolve(false), 5000)),
    ])
  } catch {
    // the session may already be idle; interrupt is a no-op then
  }
  try {
    await ctx.session.prompt({
      sessionID,
      text:
        "[recovery] You emitted a tool call as plain text instead of calling a tool. " +
        "OpenCode cannot run a tool call that is written as text \u2014 the call in your message was NOT executed. " +
        "Call the tool directly (for a shell command, use the shell tool with a command argument). " +
        "Do not write the call as text again. If you cannot call a tool, answer in plain text and say what you could not run.\n\n" +
        "The call you wrote:\n" +
        block.slice(0, 1500),
    })
  } catch (error) {
    log(`recovery prompt failed: ${String(error)}`)
    return false
  }
  return true
}

// ---------------------------------------------------------------- plugin

export default Plugin.define({
  id: "research.ledger",
  async setup(ctx) {
    log(`loaded in OpenCode ${ctx.app.version}`)

    const registrations: Array<{ dispose?: () => Promise<void> | void }> = []
    const recoveryBuffers = new Map<string, string>()
    const recoveryTimers = new Map<string, ReturnType<typeof setTimeout>>()

    // -- tool: the model's explicit checkpoint API
    registrations.push(
      await ctx.tool.transform((editor) => {
        editor.add({
        name: "ledger",
        description:
          "Research checkpoint. Records the goal, done-when condition, candidates, open questions and notes " +
          "for a multi-step research task so progress survives compaction. Use it at the start of research, " +
          "after each candidate is settled, and before answering.",
        input: {
          type: "object",
          properties: {
            mode: {
              type: "string",
              enum: ["init", "candidate", "verify", "open", "close", "note", "status", "reset"],
            },
            goal: { type: "string" },
            done_when: { type: "string" },
            name: { type: "string", description: "Candidate model or item name" },
            price: { type: "string" },
            light: { type: "string" },
            date: { type: "string" },
            fields: {
              type: "object",
              additionalProperties: { type: "string" },
              description: "Any extra candidate fields, e.g. {battery: '10 years'}",
            },
            item: { type: "string", description: "Open question to add, or substring of one to close" },
            note: { type: "string" },
          },
          required: ["mode"],
          additionalProperties: false,
        },
        execute: async (args, toolContext) => {
          const input = args as Record<string, unknown>
          const mode = String(input.mode ?? "status")
          const state = loadOrCreate(toolContext.sessionID)

          try {
            if (mode === "reset") {
              remove(toolContext.sessionID)
              return { content: "Ledger cleared for this session." }
            }

            // An explicit ledger call is a deliberate checkpoint: never garbage-collect it.
            state.explicit = true

            if (mode === "init") {
              if (typeof input.goal === "string") state.goal = input.goal
              if (typeof input.done_when === "string") state.doneWhen = input.done_when
            }

            if (mode === "candidate" || mode === "verify") {
              const name = typeof input.name === "string" ? input.name.trim() : ""
              if (!name) return { content: "candidate needs a name" }
              let candidate = state.candidates.find(
                (entry) => entry.name.toLowerCase() === name.toLowerCase(),
              )
              if (!candidate) {
                candidate = { name, fields: {}, status: "open" }
                state.candidates.push(candidate)
              }
              for (const field of ["price", "light", "date"]) {
                if (typeof input[field] === "string" && input[field]) {
                  candidate.fields[field] = String(input[field])
                }
              }
              if (input.fields && typeof input.fields === "object") {
                for (const [key, value] of Object.entries(input.fields as Record<string, unknown>)) {
                  if (typeof value === "string") candidate.fields[key] = value
                }
              }
              if (mode === "verify") candidate.status = "verified"
            }

            if (mode === "open" && typeof input.item === "string") {
              if (!state.open.includes(input.item)) state.open.push(input.item)
            }

            if (mode === "close" && typeof input.item === "string") {
              const needle = input.item.toLowerCase()
              state.open = state.open.filter((item) => !item.toLowerCase().includes(needle))
            }

            if (mode === "note" && typeof input.note === "string") {
              state.notes.push(short(input.note, 300))
              state.notes = state.notes.slice(-10)
            }

            save(state)
            return { content: renderCard(state) }
          } catch (error) {
            log(`ledger tool failed: ${String(error)}`)
            return { content: `ledger error: ${String(error)}` }
          }
        },
        })
      }),
    )

    // -- record the attempt
    registrations.push(
      await ctx.tool.hook("execute.before", async (event) => {
        let blockedMessage: string | null = null
        try {
          const key = attemptKey(event.tool, event.input)
          if (!key) return
          const state = loadOrCreate(event.sessionID)
          const attempt = state.attempts[key] ?? {
            key,
            tool: event.tool,
            n: 0,
            last: "",
          }
          attempt.n += 1
          attempt.tool = event.tool
          attempt.label = labelFor(event.tool, event.input)
          attempt.last = now()
          state.attempts[key] = attempt
          const keys = Object.keys(state.attempts)
          if (keys.length > 400) {
            const stale = keys
              .map((entry) => state.attempts[entry])
              .sort((a, b) => a.last.localeCompare(b.last))
              .slice(0, keys.length - 300)
            for (const entry of stale) delete state.attempts[entry.key]
          }
          state.calls += 1
          state.lastTool = event.tool
          state.lastLabel = attempt.label
          // A real tool call means the model recovered from a text-tool-call incident.
          if (state.recoveries > 0) {
            state.recoveries = 0
            state.lastRecoveryKey = ""
          }
          // A different instrument means the block did its job.
          if (state.blockedTool && state.blockedTool !== event.tool) {
            state.blockedTool = null
            state.blockedRetries = 0
          }
          // A removed tool is never executed, so execute.after never fires for it and the
          // repeat counter cannot advance. Count the retry here instead: a local model can
          // still emit a call whose schema is gone, and this is the only hook that sees it.
          if (state.blockedTool === event.tool) {
            state.blockedRetries += 1
            const reason =
              state.repeat >= LOOP_BLOCK
                ? `It was called ${state.repeat} times in a row with identical arguments and ` +
                  `the same output`
                : "Its last calls returned the same result set as earlier calls"
            blockedMessage =
              `${event.tool} is temporarily disabled for this session. ${reason}, so it was ` +
              `stopped as a no-progress loop. This is not a transient failure. Do not call ` +
              `${event.tool} again. Answer with what you already have, or use a genuinely ` +
              `different tool.`
            log(`blocked retry ${state.blockedRetries} for ${event.tool} in ${event.sessionID}`)
            if (state.blockedRetries >= 2) {
              // The model ignored the withdrawal. Interrupt the run rather than let it
              // burn the remaining steps on calls that cannot succeed.
              try {
                const interrupted = await Promise.race([
                  ctx.session.interrupt({ sessionID: event.sessionID }).then(() => true),
                  new Promise<boolean>((resolve) => setTimeout(() => resolve(false), 2000)),
                ])
                log(
                  `interrupt ${event.sessionID} after ${state.blockedRetries} blocked retries: ` +
                    `${interrupted ? "requested" : "timed out"}`,
                )
              } catch (error) {
                log(`interrupt failed: ${String(error)}`)
              }
            }
          }
          save(state)
        } catch (error) {
          log(`execute.before failed: ${String(error)}`)
        }
        // Only execute.before may reject a call, and a rejection fails that call alone.
        // This replaces the harness's generic "Tool is not available" with a reason the
        // model can act on.
        if (blockedMessage) throw new Error(blockedMessage)
      }),
    )

    // -- hash the result, detect novelty and blocked domains
    registrations.push(
      await ctx.tool.hook("execute.after", async (event) => {
        try {
          const key = attemptKey(event.tool, event.input)
          if (!key) return
          const state = load(event.sessionID)
          if (!state) return

          // Any tool: three consecutive calls with the same arguments *and* the same outcome
          // are a no-progress loop. A changed result (a growing log, an edited file) is progress.
          const outcome =
            event.status === "completed"
              ? resultText(event.result)
              : String((event.error as { message?: string } | undefined)?.message ?? event.error ?? "")
          const signature = `${key}\0${hashText(outcome.slice(0, 200_000))}`
          if (state.lastSignature === signature) {
            state.repeat += 1
          } else {
            state.lastSignature = signature
            state.repeat = 1
          }
          if (state.repeat >= LOOP_BLOCK) {
            state.blockedTool = event.tool
            log(`repeat ${event.tool} x${state.repeat} in ${event.sessionID} -> disabled for one request`)
          }

          // Research evidence has its own fingerprint; every other tool stops here.
          if (!isResearchKey(key)) {
            state.streak = 0
            state.failStreak = 0
            save(state)
            return
          }

          if (event.status === "completed") {
            const text = resultText(event.result)
            const head = text.slice(0, 4000)
            const blockedPage = /(\b403\b|\b429\b|\b503\b|access denied|forbidden|captcha|are you a robot)/i.test(head)
            if (key.startsWith("fetch:") && blockedPage) {
              const host = hostOf(String((event.input as Record<string, unknown> | null)?.url ?? ""))
              if (host) {
                state.blocked[host] = (state.blocked[host] ?? 0) + 1
                state.lastHost = host
                state.failStreak += 1
                log(`blocked page ${host} (${state.blocked[host]}x) in ${event.sessionID}`)
              }
              save(state)
              return
            }
            const normalized = normText(text.slice(0, 400_000))
            // Tiny or empty results collide across unrelated calls; never treat them as a loop.
            if (normalized.length < 24) {
              save(state)
              return
            }
            const hash = fingerprint(event.tool, text, normalized)
            const seen = state.results[hash] ?? 0
            state.results[hash] = seen + 1
            log(
              `result ${event.tool} fp=${hash.slice(0, 24)} urls=${urlsIn(text).length} ` +
                `seen=${seen + 1} session=${event.sessionID}`,
            )
            // Keep the table bounded: a long session must not grow a hash list without limit.
            const hashes = Object.keys(state.results)
            if (hashes.length > 2000) {
              for (const stale of hashes.slice(0, hashes.length - 1500)) delete state.results[stale]
            }

            const attempt = state.attempts[key]
            if (attempt) {
              attempt.hash = hash
              attempt.novel = seen === 0
            }

            if (seen === 0) {
              // The first sighting starts a run; every repeat extends it, so the LOOP_BLOCK-th
              // identical result set is the one that blocks.
              state.streak = 1
            } else {
              state.streak += 1
            }
            if (state.streak >= LOOP_BLOCK) state.blockedTool = event.tool
            state.failStreak = 0
          } else {
            const message = String(
              (event.error as { message?: string } | undefined)?.message ?? event.error ?? "",
            )
            const url =
              typeof (event.input as Record<string, unknown> | null)?.url === "string"
                ? String((event.input as Record<string, unknown>).url)
                : message
            const host = hostOf(url)
            // The 403 itself is not in the hook payload: a failed fetch only says
            // "Unable to fetch <url>". A fetch that errors is a failed fetch either way.
            const blocked = key.startsWith("fetch:") || isBlockedError(message)
            log(
              `error ${event.tool} key=${key} host=${host ?? "none"} ` +
                `blocked=${blocked} msg=${message.slice(0, 160)}`,
            )
            if (host && blocked) {
              state.blocked[host] = (state.blocked[host] ?? 0) + 1
              state.lastHost = host
              state.failStreak += 1
            }
          }

          save(state)
        } catch (error) {
          log(`execute.after failed: ${String(error)}`)
        }
      }),
    )

    // -- capture the task once, and give a new user turn a clean slate
    registrations.push(
      await ctx.session.hook("prompt", async (event) => {
        try {
          const state = loadOrCreate(event.sessionID)
          const text = String(event.prompt?.text ?? "").trim()
          // A recovery prompt is a plugin-injected user turn, not a task instruction.
          if (text.startsWith("[recovery]")) return
          if (!state.goal && text.length >= 16 && !text.startsWith("/")) {
            state.goal = short(text, 240)
          }
          // A new instruction is a new chance. Key the reset on the prompt text so a prompt
          // hook that also fires between tool steps cannot erase a live streak.
          const promptKey = hashText(text.slice(0, 500))
          if (state.lastPrompt !== promptKey) {
            state.lastPrompt = promptKey
            state.repeat = 0
            state.streak = 0
            state.failStreak = 0
            state.lastSignature = null
            state.blockedTool = null
            state.blockedRetries = 0
          }
          save(state)
        } catch (error) {
          log(`prompt hook failed: ${String(error)}`)
        }
      }),
    )

    // -- drop ledgers for sessions that never did research
    registrations.push(
      await ctx.session.hook("experimental.idle", async (event) => {
        try {
          for (const key of [...recoveryBuffers.keys()]) {
            if (!key.startsWith(`${event.sessionID}:`)) continue
            recoveryBuffers.delete(key)
            const timer = recoveryTimers.get(key)
            if (timer) {
              clearTimeout(timer)
              recoveryTimers.delete(key)
            }
          }
          const state = load(event.sessionID)
          if (
            state &&
            state.candidates.length === 0 &&
            state.open.length === 0 &&
            state.repeat < 2 &&
            state.streak < 2 &&
            !state.explicit
          ) {
            remove(event.sessionID)
          }
          // End-of-turn fallback: if the model emitted a tool call as plain text and stopped,
          // interrupt (no-op when already idle) and submit the warning as a new prompt. At idle
          // an unterminated block is accepted, because a model that stopped mid-call may never
          // have emitted the closing tag.
          try {
            const context = await ctx.session.context({ sessionID: event.sessionID })
            const messages = context?.messages ?? context?.context?.messages ?? []
            // Do not recover a reply to our own warning: that is how a recovery loop starts.
            if (lastUserText(messages).trim().startsWith("[recovery]")) return
            const last = lastAssistantMessage(messages)
            if (last.text) {
              await recoverFromTextToolCall(ctx, event.sessionID, last.id, last.text, "idle", true)
            }
          } catch (error) {
            log(`idle recovery check failed: ${String(error)}`)
          }
        } catch (error) {
          log(`idle hook failed: ${String(error)}`)
        }
      }),
    )

    // -- inject the card, escalate, and (last resort) remove the repeating tool
    registrations.push(
      await ctx.session.hook("context", async (event) => {
        try {
          const state = load(event.sessionID)
          if (!state) return

          const streak = loopStreak(state)
          const research = state.candidates.length > 0 || state.open.length > 0
          // Explicit research or a detected loop gets a card. An incidental fetch in a coding
          // session does not: the card must not become per-turn noise.
          if (!research && streak < 2) return

          log(
            `context card ${event.sessionID} calls=${state.calls} streak=${streak} ` +
              `repeat=${state.repeat} attempts=${Object.keys(state.attempts).length} ` +
              `blocked=${Object.keys(state.blocked).length}`,
          )
          event.system.push({ type: "text", text: renderCard(state) })

          const directive = intervention(state)
          if (directive) event.system.push({ type: "text", text: directive })

          if (streak >= LOOP_BLOCK && state.blockedTool && event.tools) {
            if (state.blockedRetries >= 1) {
              // The model called the disabled tool again. Withdraw every tool so the next
              // request can only produce text; execute.before interrupts on the retry after.
              event.tools = {}
              log(
                `removed all tools for ${event.sessionID} after ${state.blockedRetries} ` +
                  `blocked retries of ${state.blockedTool}`,
              )
            } else if (state.blockedTool in event.tools) {
              const tools = { ...event.tools }
              delete tools[state.blockedTool]
              event.tools = tools
              log(`removed tool ${state.blockedTool} for one request in ${event.sessionID}`)
            }
          }
        } catch (error) {
          log(`context hook failed: ${String(error)}`)
        }
      }),
    )

    // -- mid-generation watch: interrupt the run when a tool call is emitted as plain text
    const recoveryAbort = new AbortController()
    void (async () => {
      try {
        for await (const event of ctx.event.subscribe({
          types: ["session.text.delta"],
          signal: recoveryAbort.signal,
        })) {
          const data = (event as { data?: { sessionID?: string; assistantMessageID?: string; delta?: string } }).data
          const sessionID = data?.sessionID
          const messageID = data?.assistantMessageID
          if (!sessionID || !messageID || !data?.delta) continue
          const key = `${sessionID}:${messageID}`
          let accumulated = (recoveryBuffers.get(key) ?? "") + data.delta
          // Only the tail matters. Keep the buffer bounded so a long thinking block cannot
          // grow it without limit; cut at a line boundary so the opening tag stays intact.
          if (accumulated.length > 64_000) {
            const cut = accumulated.lastIndexOf("\n", accumulated.length - 64_000)
            accumulated = accumulated.slice(cut >= 0 ? cut + 1 : -64_000)
          }
          recoveryBuffers.set(key, accumulated)
          const pending = recoveryTimers.get(key)
          if (pending) {
            clearTimeout(pending)
            recoveryTimers.delete(key)
          }
          // A complete call ends with the closing tag. Debounce, so a message that merely
          // quotes a complete block and then keeps writing is not interrupted mid-sentence.
          if (!accumulated.trimEnd().endsWith(">")) continue
          if (!tailToolCall(accumulated, false)) continue
          const timer = setTimeout(() => {
            recoveryTimers.delete(key)
            void recoverFromTextToolCall(ctx, sessionID, messageID, accumulated, "stream", false)
          }, 900)
          recoveryTimers.set(key, timer)
        }
      } catch (error) {
        if (!recoveryAbort.signal.aborted) log(`recovery stream ended: ${String(error)}`)
      }
    })()
    registrations.push({
      dispose: () => {
        recoveryAbort.abort()
        for (const timer of recoveryTimers.values()) clearTimeout(timer)
        recoveryTimers.clear()
      },
    })

    // -- checkpoint before the transcript is summarised
    registrations.push(
      await ctx.session.hook("compaction", async (event) => {
        try {
          const state = load(event.sessionID)
          if (!state) return
          if (state.calls === 0 && !state.goal) return
          state.compactions += 1
          save(state)
          log(`compaction checkpoint ${event.sessionID} calls=${state.calls} streak=${state.streak}`)
          event.system.push({
            type: "text",
            text:
              `[research-ledger] checkpoint before compaction: ${statePath(event.sessionID)}\n` +
              `After compaction, read this ledger first. Do not restart discovery; continue from the open items.\n` +
              renderCard(state),
          })
        } catch (error) {
          log(`compaction hook failed: ${String(error)}`)
        }
      }),
    )

    return async () => {
      for (const registration of registrations) {
        try {
          await registration.dispose?.()
        } catch {
          // ignore
        }
      }
    }
  },
})
````


## 2. Engine lifecycle supervisor plugin (`polystrata`)

Locally written OpenCode V2 plugin. Routes three local engines by model-selected event and a pre-request guard; owns lock files, pidfiles, health probes, cloud eviction and start/stop logs. Host-specific paths and probe semantics are embedded in the code.

**`/home/subhasis/.config/opencode/plugins/polystrata/index.ts` — 24504 bytes, sha256 `23f5d366885f7a08b12076928a3fcfca0d0e8fddeef339ea0ff9a0afe571dbdc`**
````typescript
import { Plugin } from "@opencode/plugin"
import { spawn } from "node:child_process"
import {
  closeSync,
  openSync,
  readFileSync,
  readdirSync,
  statSync,
  unlinkSync,
  writeFileSync,
  appendFileSync,
} from "node:fs"

// Local-model supervisor for OpenCode.
//
// Three local engines share one 12 GB card, so exactly one may run at a time:
//
//   polystrata/*  -> PolyStrata API on :8080 (retained, no models configured)
//   strata/*      -> Strata server on :8085 (Qwen3.8 Flash Next 125B, Gyro-M)
//   llamacpp/*    -> llamAmpere server on :8008 (Gemma 4 12B, dense, vision + MTP)
//
// Selecting a model in /models is enough:
//   - the other engine is stopped first, so the new one has the VRAM
//   - the selected engine is started (or the model loaded) in the background
//   - before any request (context/title/compaction/generate) the same is ensured,
//     so a cold TUI, `opencode run`, or a missed event still works
//
// Selecting a cloud model stops both. The `opencode` function in
// ~/.config/fish/config.fish does the same on /exit.

const POLY_BASE = "http://127.0.0.1:8080"
const POLY_SCRIPT = "/mnt/llm/start-server.sh"
const POLY_SERVER_LOG = "/mnt/llm/polystrata-server.out"
// No polystrata models are configured; the :8080 server remains installed but unused.

const LLAMA_BASE = "http://127.0.0.1:8008"
const LLAMA_SCRIPT = "/mnt/llm/serve-gemma12b.sh"
const LLAMA_LOG = "/mnt/llm/llamacpp-gemma12b.out"
const LLAMA_PIDFILE = "/mnt/llm/llamacpp-gemma12b.pid"

// Strata is a separate server from PolyStrata: same idea (weights stay on the
// NVMe, experts are mmapped), different binary, different port, and its model
// loads at process start rather than through /v1/load.
const STRATA_BASE = "http://127.0.0.1:8085"
const STRATA_SCRIPT = "/mnt/llm/run-gyro-m.sh"
const STRATA_LOG = "/mnt/llm/strata-qwen38.out"

// llamAmpere: Qwen3.8-27B Swift 1.5 ATX-AI3 on the 12dense preset, one user.
const AMPERE_BASE = "http://127.0.0.1:8010"
const AMPERE_SCRIPT = "/mnt/llm/serve-llamampere-27b.sh"
const AMPERE_LOG = "/mnt/llm/llamampere-27b.out"
const AMPERE_TOKEN = "/mnt/llm/llamAmpere/"

// TinyStrata: patched Strata qwen35 path on :1339.
const TINY_BASE = "http://127.0.0.1:1339"
const TINY_SCRIPT = "/mnt/llm/serve-tinystrata.sh"
const TINY_LOG = "/mnt/llm/TinyStrata/server.log"
const TINY_TOKEN = "/mnt/llm/TinyStrata/strata-qwen35/serve/server.py"

const SUPERVISOR_LOG = "/mnt/llm/opencode-polystrata-supervisor.log"
const LOCK = "/tmp/opencode/polystrata-start.lock"

function note(message: string) {
  try {
    appendFileSync(SUPERVISOR_LOG, `${new Date().toISOString()} ${message}\n`)
  } catch {
    // logging must never break model use
  }
}

// ---------------------------------------------------------------- health probes

async function polyHealth(timeoutMs = 800): Promise<{ model?: string; loaded?: boolean } | null> {
  try {
    const response = await fetch(`${POLY_BASE}/health`, { signal: AbortSignal.timeout(timeoutMs) })
    if (!response.ok) return null
    const body = (await response.json()) as { model?: string; loaded?: boolean; service?: string }
    // PolyStrata's own server reports service "strata" (its engine name) even though
    // the plugin calls it PolyStrata; only a genuinely foreign service on this port
    // (neither "strata" nor "polystrata") should be rejected. Strata/Gyro runs on
    // :8085, so probing :8080 here cannot collide with it.
    if (body.service && body.service !== "strata" && body.service !== "polystrata") return null
    return body
  } catch {
    return null
  }
}

// Strata's health reports the engine's own name, so identity is checkable rather
// than assumed. Its model is loaded for the whole life of the process.
async function strataHealth(
  timeoutMs = 800,
): Promise<{ model?: string; loaded?: boolean; service?: string } | null> {
  try {
    const response = await fetch(`${STRATA_BASE}/health`, { signal: AbortSignal.timeout(timeoutMs) })
    if (!response.ok) return null
    const body = (await response.json()) as { model?: string; loaded?: boolean; service?: string }
    return body.service === "strata" ? body : null
  } catch {
    return null
  }
}

async function strataHealthy(timeoutMs = 800): Promise<boolean> {
  return (await strataHealth(timeoutMs)) !== null
}


async function polyHealthy(timeoutMs = 800): Promise<boolean> {
  return (await polyHealth(timeoutMs)) !== null
}

async function llamaHealthy(timeoutMs = 800): Promise<boolean> {
  try {
    const response = await fetch(`${LLAMA_BASE}/health`, { signal: AbortSignal.timeout(timeoutMs) })
    return response.ok
  } catch {
    return false
  }
}

async function ampereHealthy(timeoutMs = 800): Promise<boolean> {
  try {
    const response = await fetch(`${AMPERE_BASE}/health`, { signal: AbortSignal.timeout(timeoutMs) })
    return response.ok
  } catch {
    return false
  }
}

async function tinyHealthy(timeoutMs = 800): Promise<boolean> {
  try {
    const response = await fetch(`${TINY_BASE}/health`, { signal: AbortSignal.timeout(timeoutMs) })
    return response.ok
  } catch {
    return false
  }
}

async function waitFor(check: () => Promise<boolean>, seconds: number): Promise<boolean> {
  const deadline = Date.now() + seconds * 1000
  while (Date.now() < deadline) {
    if (await check()) return true
    await new Promise((resolve) => setTimeout(resolve, 400))
  }
  return false
}

// ---------------------------------------------------------------- polystrata

function acquireLock(): boolean {
  try {
    writeFileSync(LOCK, String(process.pid), { flag: "wx" })
    return true
  } catch {
    try {
      if (Date.now() - statSync(LOCK).mtimeMs > 180_000) {
        unlinkSync(LOCK)
        return acquireLock()
      }
    } catch {
      // the lock disappeared between the two calls; try once more below
      return acquireLock()
    }
    return false
  }
}

let startingPoly: Promise<boolean> | null = null

async function ensurePolyServer(): Promise<boolean> {
  if (await polyHealthy()) return true
  if (startingPoly) return startingPoly

  startingPoly = (async () => {
    if (await polyHealthy()) return true

    // Another OpenCode window may already be starting it. Wait for that one.
    if (!acquireLock()) {
      const ready = await waitFor(polyHealthy, 120)
      if (!ready) note("another launch held the lock but the polystrata server did not become ready")
      return ready
    }

    note(`starting ${POLY_SCRIPT}`)
    const fd = openSync(POLY_SERVER_LOG, "a")
    try {
      const child = spawn(POLY_SCRIPT, [], {
        cwd: "/mnt/llm",
        detached: true,
        stdio: ["ignore", fd, fd],
      })
      child.unref()
    } catch (error) {
      note(`polystrata spawn failed: ${String(error)}`)
    } finally {
      closeSync(fd)
    }

    const ready = await waitFor(polyHealthy, 120)
    try {
      unlinkSync(LOCK)
    } catch {
      // already gone
    }
    note(ready ? "polystrata server ready" : "polystrata server did not become ready in 120 s")
    return ready
  })().finally(() => {
    startingPoly = null
  })

  return startingPoly
}

// ---------------------------------------------------------------- llama.cpp

// The pidfile is written by serve-gemma12b.sh before it execs llama-server, so the pid
// is the server's. Verify the process before signalling: never kill an unrelated pid.
function llamaPid(): number | null {
  try {
    const pid = Number.parseInt(readFileSync(LLAMA_PIDFILE, "utf8").trim(), 10)
    if (!Number.isFinite(pid) || pid <= 0) return null
    const cmdline = readFileSync(`/proc/${pid}/cmdline`, "utf8")
    return cmdline.includes("llama-server") ? pid : null
  } catch {
    return null
  }
}

// A pidfile can go stale (crash, reboot). Find the server by its command line.
function findLlamaPids(): number[] {
  const found: number[] = []
  try {
    for (const entry of readdirSync("/proc")) {
      if (!/^\d+$/.test(entry)) continue
      try {
        const cmdline = readFileSync(`/proc/${entry}/cmdline`, "utf8")
        if (cmdline.includes("/llama-build/bin/llama-server")) found.push(Number(entry))
      } catch {
        // the process ended while scanning
      }
    }
  } catch {
    // /proc unreadable; fall back to the pidfile
  }
  return found
}

async function stopLlama(reason: string): Promise<boolean> {
  const pid = llamaPid()
  const pids = pid ? [pid] : findLlamaPids()
  if (pids.length === 0) {
    try {
      unlinkSync(LLAMA_PIDFILE)
    } catch {
      // no pidfile
    }
    return true
  }
  for (const p of pids) {
    try {
      process.kill(p, "SIGTERM")
    } catch {
      // already gone
    }
  }
  const gone = await waitFor(async () => pids.every((p) => !isAlive(p)), 20)
  if (!gone) {
    for (const p of pids) {
      try {
        process.kill(p, "SIGKILL")
      } catch {
        // already gone
      }
    }
  }
  try {
    unlinkSync(LLAMA_PIDFILE)
  } catch {
    // already gone
  }
  note(`llama.cpp stopped (${reason})${gone ? "" : ", forced"}`)
  return gone
}

function isAlive(pid: number): boolean {
  try {
    process.kill(pid, 0)
    return true
  } catch {
    return false
  }
}

// Find a server by a unique token in its command line. Verify before signalling:
// never kill an unrelated pid that happens to match a bare process name.
function findServerPids(token: string): number[] {
  const found: number[] = []
  try {
    for (const entry of readdirSync("/proc")) {
      if (!/^\d+$/.test(entry)) continue
      try {
        if (readFileSync(`/proc/${entry}/cmdline`, "utf8").includes(token)) found.push(Number(entry))
      } catch {
        // the process ended while scanning
      }
    }
  } catch {
    // /proc unreadable
  }
  return found
}

async function stopPids(pids: number[], what: string): Promise<boolean> {
  if (pids.length === 0) return true
  for (const p of pids) {
    try {
      process.kill(p, "SIGTERM")
    } catch {
      // already gone
    }
  }
  const gone = await waitFor(async () => pids.every((p) => !isAlive(p)), 30)
  if (!gone) {
    for (const p of pids) {
      try {
        process.kill(p, "SIGKILL")
      } catch {
        // already gone
      }
    }
  }
  note(`${what} stopped${gone ? "" : ", forced"}`)
  return gone
}

const POLY_SERVER_TOKEN = "/mnt/llm/polystrata/serve/server.py"

async function stopPolyServer(reason: string): Promise<boolean> {
  if (!(await polyHealthy())) return true
  return stopPids(findServerPids(POLY_SERVER_TOKEN), `polystrata server (${reason})`)
}

let startingLlama: Promise<boolean> | null = null

async function startLlama(): Promise<boolean> {
  if (await llamaHealthy()) return true
  if (startingLlama) return startingLlama

  startingLlama = (async () => {
    if (await llamaHealthy()) return true
    // One engine at a time: give the card back before the model is read.
    await unloadPoly("llamacpp selected")
    await stopStrata("llamacpp selected")
    note(`starting ${LLAMA_SCRIPT}`)
    const fd = openSync(LLAMA_LOG, "a")
    try {
      const child = spawn(LLAMA_SCRIPT, [], {
        cwd: "/mnt/llm",
        detached: true,
        stdio: ["ignore", fd, fd],
      })
      child.unref()
    } catch (error) {
      note(`llama.cpp spawn failed: ${String(error)}`)
    } finally {
      closeSync(fd)
    }
    // 6.5 GB from the NVMe plus CUDA init: allow up to 5 minutes.
    const ready = await waitFor(llamaHealthy, 300)
    note(ready ? "llama.cpp ready" : "llama.cpp did not become ready in 300 s")
    return ready
  })().finally(() => {
    startingLlama = null
  })

  return startingLlama
}

// ---------------------------------------------------------------- llamAmpere

// Identify the server by its binary path, never by a bare process name.
async function stopAmpere(reason: string): Promise<boolean> {
  if (!(await ampereHealthy())) return true
  return stopPids(findServerPids(AMPERE_TOKEN), `llamAmpere (${reason})`)
}

let startingAmpere: Promise<boolean> | null = null

async function startAmpere(): Promise<boolean> {
  if (await ampereHealthy()) return true
  if (startingAmpere) return startingAmpere

  startingAmpere = (async () => {
    if (await ampereHealthy()) return true
    // One engine at a time: give the card back before the 11 GB model is read.
    await unloadPoly("llamAmpere selected")
    await stopLlama("llamAmpere selected")
    await stopStrata("llamAmpere selected")
    note(`starting ${AMPERE_SCRIPT}`)
    const fd = openSync(AMPERE_LOG, "a")
    try {
      const child = spawn(AMPERE_SCRIPT, [], {
        cwd: "/mnt/llm",
        detached: true,
        stdio: ["ignore", fd, fd],
      })
      child.unref()
    } catch (error) {
      note(`llamAmpere spawn failed: ${String(error)}`)
    } finally {
      closeSync(fd)
    }
    // 11 GB from NVMe plus host-KV setup: allow up to 10 minutes.
    const ready = await waitFor(ampereHealthy, 600)
    note(ready ? "llamAmpere ready" : "llamAmpere did not become ready in 600 s")
    return ready
  })().finally(() => {
    startingAmpere = null
  })

  return startingAmpere
}

// ---------------------------------------------------------------- TinyStrata

async function stopTiny(reason: string): Promise<boolean> {
  if (!(await tinyHealthy())) return true
  return stopPids(findServerPids(TINY_TOKEN), `TinyStrata (${reason})`)
}

let startingTiny: Promise<boolean> | null = null

async function startTiny(): Promise<boolean> {
  if (await tinyHealthy()) return true
  if (startingTiny) return startingTiny

  startingTiny = (async () => {
    if (await tinyHealthy()) return true
    // One engine at a time: give the card back before the 14 GB model is read.
    await unloadPoly("TinyStrata selected")
    await stopLlama("TinyStrata selected")
    await stopStrata("TinyStrata selected")
    await stopAmpere("TinyStrata selected")
    note(`starting ${TINY_SCRIPT}`)
    const fd = openSync(TINY_LOG, "a")
    try {
      const child = spawn(TINY_SCRIPT, [], {
        cwd: "/mnt/llm",
        detached: true,
        stdio: ["ignore", fd, fd],
      })
      child.unref()
    } catch (error) {
      note(`TinyStrata spawn failed: ${String(error)}`)
    } finally {
      closeSync(fd)
    }
    const ready = await waitFor(tinyHealthy, 600)
    note(ready ? "TinyStrata ready" : "TinyStrata did not become ready in 600 s")
    return ready
  })().finally(() => {
    startingTiny = null
  })

  return startingTiny
}

// ---------------------------------------------------------------- strata

// Run an engine script to completion (start/stop helpers return quickly).
function runScript(script: string, args: string[], log: string, waitMs = 120_000): Promise<boolean> {
  return new Promise((resolve) => {
    let settled = false
    const done = (ok: boolean) => {
      if (!settled) {
        settled = true
        resolve(ok)
      }
    }
    try {
      const fd = openSync(log, "a")
      const child = spawn(script, args, {
        cwd: "/mnt/llm",
        detached: true,
        stdio: ["ignore", fd, fd],
      })
      closeSync(fd)
      child.on("exit", (code) => done(code === 0))
      child.on("error", (error) => {
        note(`${script} ${args.join(" ")}: ${String(error)}`)
        done(false)
      })
      child.unref()
      const timer = setTimeout(() => done(false), waitMs)
      if (typeof timer.unref === "function") timer.unref()
    } catch (error) {
      note(`${script} spawn failed: ${String(error)}`)
      done(false)
    }
  })
}

let startingStrata: Promise<boolean> | null = null

async function startStrata(): Promise<boolean> {
  if (await strataHealthy()) return true
  if (startingStrata) return startingStrata

  startingStrata = (async () => {
    if (await strataHealth()) return true
    note(`starting ${STRATA_SCRIPT} start`)
    const fd = openSync(STRATA_LOG, "a")
    try {
      const child = spawn(STRATA_SCRIPT, ["start"], {
        cwd: "/mnt/llm",
        detached: true,
        stdio: ["ignore", fd, fd],
      })
      child.unref()
    } catch (error) {
      note(`strata spawn failed: ${String(error)}`)
    } finally {
      closeSync(fd)
    }
    // 92 GB of weights on the NVMe, an expert-pack check, and CUDA init:
    // the first start after a reboot has taken minutes, so allow 15.
    const ready = await waitFor(strataHealthy, 900)
    note(ready ? "strata ready" : "strata did not become ready in 900 s")
    return ready
  })().finally(() => {
    startingStrata = null
  })

  return startingStrata
}

// Strata has no in-process unload: stopping the launch is how the card is freed.
async function stopStrata(reason: string): Promise<boolean> {
  if (!(await strataHealthy())) return true
  const ok = await runScript(STRATA_SCRIPT, ["stop"], STRATA_LOG, 120_000)
  const gone = await waitFor(async () => !(await strataHealthy()), 60)
  note(`strata stopped (${reason})${gone ? "" : ok ? ", still answering" : ", stop failed"}`)
  return gone
}

// ---------------------------------------------------------------- polystrata load/unload

let queue: Promise<unknown> = Promise.resolve()

function serialized<T>(run: () => Promise<T>): Promise<T> {
  const next = queue.then(run, run)
  queue = next.catch(() => undefined)
  return next
}

async function unloadPoly(reason: string): Promise<boolean> {
  // Do not start the server just to unload it.
  if (!(await polyHealthy())) return true
  const status = await polyHealth()
  if (status?.loaded !== true) return true
  try {
    // wait=30 lets an in-flight local turn finish before the engine is stopped.
    const response = await fetch(`${POLY_BASE}/v1/unload?wait=30`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: "{}",
      signal: AbortSignal.timeout(45_000),
    })
    if (!response.ok) {
      note(`polystrata unload (${reason}): HTTP ${response.status} ${await response.text().catch(() => "")}`)
      return false
    }
    note(`polystrata unloaded (${reason})`)
    return true
  } catch (error) {
    note(`polystrata unload (${reason}): ${String(error)}`)
    return false
  }
}

async function loadPoly(modelID: string): Promise<boolean> {
  if (!(await ensurePolyServer())) return false
  // The event and the request hook both ask for the same model; only switch when needed.
  const status = await polyHealth()
  if (status?.loaded === true && status.model === modelID) return true
  try {
    const response = await fetch(`${POLY_BASE}/v1/load`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ model: modelID }),
      // A switch can wait for the request that is still generating.
      signal: AbortSignal.timeout(15 * 60_000),
    })
    if (!response.ok) {
      note(`load ${modelID}: HTTP ${response.status} ${await response.text().catch(() => "")}`)
      return false
    }
    note(`loaded ${modelID}`)
    return true
  } catch (error) {
    note(`load ${modelID}: ${String(error)}`)
    return false
  }
}

// ---------------------------------------------------------------- routing

function isPolystrata(model: { providerID?: string; id?: string } | undefined) {
  return model?.providerID === "polystrata" && typeof model.id === "string" && model.id.length > 0
}

function isLlama(model: { providerID?: string; id?: string } | undefined) {
  return model?.providerID === "llamacpp" && typeof model.id === "string" && model.id.length > 0
}

function isStrata(model: { providerID?: string; id?: string } | undefined) {
  return model?.providerID === "strata" && typeof model.id === "string" && model.id.length > 0
}

function isAmpere(model: { providerID?: string; id?: string } | undefined) {
  return model?.providerID === "llamampere" && typeof model.id === "string" && model.id.length > 0
}

function isTiny(model: { providerID?: string; id?: string } | undefined) {
  return model?.providerID === "tinystrata" && typeof model.id === "string" && model.id.length > 0
}

function isLocal(model: { providerID?: string; id?: string } | undefined) {
  return isPolystrata(model) || isLlama(model) || isStrata(model) || isAmpere(model) || isTiny(model)
}

function modelName(model: { providerID?: string; id?: string } | undefined) {
  return `${model?.providerID ?? "?"}/${model?.id ?? "?"}`
}

// A cloud session asks for a model on every turn. Free the GPU once per
// (session, online model), not on every request: otherwise a long cloud session would
// keep killing a model that another TUI just loaded.
const cloudHandled = new Set<string>()

async function unloadForCloud(
  model: { providerID?: string; id?: string } | undefined,
  reason: string,
  sessionID?: string,
) {
  const key = `${sessionID ?? "global"}:${modelName(model)}`
  if (cloudHandled.has(key)) return
  cloudHandled.add(key)
  await serialized(async () => {
    await unloadPoly(reason)
    await stopLlama(reason)
    await stopStrata(reason)
    await stopAmpere(reason)
    await stopTiny(reason)
  })
}

async function selectLocal(model: { providerID?: string; id?: string }) {
  if (isPolystrata(model)) {
    await serialized(async () => {
      await stopLlama("polystrata model selected")
      await stopStrata("polystrata model selected")
      await stopAmpere("polystrata model selected")
      await stopTiny("polystrata model selected")
      await loadPoly(model.id!)
    })
  } else if (isStrata(model)) {
    await serialized(async () => {
      await stopLlama("strata model selected")
      await unloadPoly("strata model selected")
      await stopAmpere("strata model selected")
      await stopTiny("strata model selected")
      // The 92 GB model is loaded by the launch itself; there is no /v1/load.
      await startStrata()
    })
  } else if (isLlama(model)) {
    await serialized(async () => {
      await stopAmpere("llamacpp model selected")
      await stopTiny("llamacpp model selected")
      await startLlama()
    })
  } else if (isAmpere(model)) {
    await serialized(async () => {
      await stopTiny("llamAmpere model selected")
      await startAmpere()
    })
  } else if (isTiny(model)) {
    await serialized(async () => {
      await startTiny()
    })
  }
}

export default Plugin.define({
  id: "polystrata.supervisor",
  async setup(ctx) {
    note(`plugin loaded in OpenCode ${ctx.app.version}`)

    const controller = new AbortController()
    void (async () => {
      try {
        for await (const event of ctx.event.subscribe({
          types: ["session.model.selected"],
          signal: controller.signal,
        })) {
          const model = (event as { data?: { model?: { providerID?: string; id?: string } } }).data?.model
          if (isLocal(model)) {
            note(`selected ${modelName(model)}`)
            // Fire and forget: /models returns immediately, the load runs in the background.
            void selectLocal(model!)
          } else if (model?.providerID) {
            // An online/cloud model was selected: give the GPU and RAM back.
            note(`selected ${modelName(model)} -> stop local engines`)
            void unloadForCloud(model, `selected ${modelName(model)}`)
          }
        }
      } catch (error) {
        if (!controller.signal.aborted) note(`event stream ended: ${String(error)}`)
      }
    })()

    const ensure = async (event: {
      sessionID?: string
      model?: { providerID?: string; id?: string }
    }) => {
      if (isLocal(event.model)) {
        await selectLocal(event.model!)
      } else if (event.model?.providerID) {
        // Covers `opencode run -m <online-model>` and missed selection events too.
        await unloadForCloud(event.model, `request ${modelName(event.model)}`, event.sessionID)
      }
    }

    await ctx.session.hook("context", ensure)
    await ctx.session.hook(
      "title",
      async (event) => {
        if (!isLocal(event.model)) {
          if (event.model?.providerID) {
            await unloadForCloud(
              event.model,
              `title ${modelName(event.model)}`,
              event.sessionID,
            )
          }
          return
        }
        // A few words only, so the model does not spend the reasoning budget here.
        ;(event.options as { reasoningEffort?: string }).reasoningEffort = "none"
        event.options.maxTokens = 128
        await selectLocal(event.model!)
      },
    )
    await ctx.session.hook("compaction", ensure)
    await ctx.session.hook("generate", ensure)

    return () => controller.abort()
  },
})
````


## 3. Web-search MCP server (custom Python port)

Locally written stdio MCP server ported from an LM Studio plugin. SearXNG backend, HTML fallback, mDNS fallback, research tools, fact checking. The old nomic embedding reranker was removed from this code; do not re-add it. The `original/` JavaScript directory is the unmodified upstream download and is intentionally not copied here.

**`/home/subhasis/.config/opencode/mcp/web-search/README.md` — 4125 bytes, sha256 `f8ab20d1378394395fe939185d47007b278dbad5881ef246f87b6510b245abbd`**

````markdown
# web-search MCP

A Model Context Protocol port of the LM Studio plugin
[`ouroboroid/web-search`](https://lmstudio.ai/ouroboroid/web-search) (forked from
`altra/web-search`).

It gives OpenCode research-grade web search: search + read pages, multi-angle
research, fact checking, statistic verification, primary-source tracing, source
comparison, expert/academic/news search, and source credibility checks.

## What changed

- Runs as a local stdio MCP server (`server.py`) instead of an LM Studio plugin.
- Uses only the Python standard library. No Node, npm, TypeScript, or pip needed.
- **The LM Studio embedding reranker was removed entirely.** The original used
  `nomic-embed-text` to rerank results before reading pages. SearXNG already
  de-duplicates results, so there is no embedding/reranking step and no LM Studio
  URL or model requirement.
- SearXNG remains the primary search backend. DuckDuckGo/Bing HTML scraping are
  kept as fallbacks, matching the original plugin.
- Added a SearXNG HTML fallback for instances where the JSON API is disabled.
- Added an mDNS/avahi fallback for `*.local` hosts that the system resolver cannot
  resolve.

Original JavaScript sources are kept in `original/` for reference.

## OpenCode registration

The server is registered globally in `~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "servers": {
      "web-search": {
        "type": "local",
        "codemode": true,
        "command": ["python3", "/home/subhasis/.config/opencode/mcp/web-search/server.py"],
        "environment": {
          "SEARXNG_URL": "http://freedombox.local/searx",
          "MAX_SEARCH_RESULTS": "8",
          "MAX_PAGES_PER_SEARCH": "3",
          "FETCH_TIMEOUT_MS": "8000",
          "DEFAULT_LANGUAGE": "en-us",
          "SEARCH_RECENCY_WINDOW": "year"
        }
      }
    }
  }
}
```

The command uses an absolute path because OpenCode does not expand `~` inside a
command array. The tools are exposed under the `web-search` group and appear as
`tools["web-search"].<tool>` in Code Mode.

## 4. Headsup patch (opencode-headsup) — crash fix for OpenCode 2.6.7

Locally patched copy of `@banburist/opencode-headsup` v0.5.0 installed from
`/home/subhasis/opencode-headsup` (registered in `~/.config/opencode/cli.json` as
`plugins: ["/home/subhasis/opencode-headsup"]`).

**Crash on OpenCode 2.6.7.** Every sidebar render toasted:
`opencode-headsup crashed in slot sidebar.footer: undefined is not an object (evaluating 'e.length')`.
Root cause: on OpenCode 2.6.7 `ctx.theme` paths like `text.action.primary` resolve to a
palette object (`{base,focused,selected,disabled,pressed,hovered}`), not a colour string. The
stock `themeColor()` returned any value that was not `undefined`/`null`/function, so it
returned the whole palette object; passed as `<span style={{ fg }}>` the object made OpenTUI
throw `e.length` inside the slot render. Fix: commit `54e6675` adds an `asColor()` guard and
makes `themeColor` return `asColor(v)` only.

**Live path:** `/home/subhasis/opencode-headsup/tui.tsx` — `themeColor` and `asColor` at
lines ~248-285 of the patched file. Clone keeps `.git`; commit `54e6675` "Fix crash from
palette objects used as span colors"; repo ahead of origin by 1. Backup:
`~/.config/opencode/cli.json.bak-headsup-local-2026-12-25-105843`.

**Verification:** `tsc --noEmit` passes (TYPECHECK_RC=0). An isolated pty-captured TUI run
(`script -qec ... opencode --standalone -s ses_test`) rendered `details ›` and `last turn`
with **zero** crash toasts. Full bun test suite not run (bun not installed).

The exact patch (git diff from commit `54e6675` on the local clone, applied to `tui.tsx`):

````diff
@@ -245,11 +245,27 @@ export default Plugin.define({
     // plugins use at least three shapes (text.subdued; text.muted/text.base;
     // textMuted; background.raised.base), so each known path is tried and a
     // missing colour means "no colour", never a throw.
+    // Colours in the runtime theme are either strings or RGBA objects (a
+    // `toInts` method / typed `buffer`). Some paths that look like colours are
+    // palettes of states instead (2.6.x: text.action.primary is
+    // {base,focused,selected,disabled,pressed,hovered}); passing one of those
+    // to a span style makes OpenTUI throw, so take its base colour or skip it.
+    const asColor = (v: unknown, depth = 3): unknown => {
+      if (v === undefined || v === null || typeof v === "function") return undefined
+      if (typeof v === "string") return v
+      if (typeof v === "object") {
+        const o = v as Record<string, unknown>
+        if (typeof o.toInts === "function" || ArrayBuffer.isView(o.buffer)) return v
+        if (depth > 0) return asColor(o.base ?? o.default, depth - 1)
+      }
+      return undefined
+    }
     const themeColor = (...paths: string[]): unknown => {
       for (const path of paths) {
         let v: unknown = ctx.theme
         for (const k of path.split(".")) v = v && typeof v === "object" ? (v as Record<string, unknown>)[k] : undefined
-        if (v !== undefined && v !== null && typeof v !== "function") return v
+        const c = asColor(v)
+        if (c !== undefined) return c
       }
       return undefined
     }
````

Resulting code in the patched `tui.tsx` (lines ~248-272):

````typescript
    // Colours in the runtime theme are either strings or RGBA objects (a
    // `toInts` method / typed `buffer`). Some paths that look like colours are
    // palettes of states instead (2.6.x: text.action.primary is
    // {base,focused,selected,disabled,pressed,hovered}); passing one of those
    // to a span style makes OpenTUI throw, so take its base colour or skip it.
    const asColor = (v: unknown, depth = 3): unknown => {
      if (v === undefined || v === null || typeof v === "function") return undefined
      if (typeof v === "string") return v
      if (typeof v === "object") {
        const o = v as Record<string, unknown>
        if (typeof o.toInts === "function" || ArrayBuffer.isView(o.buffer)) return v
        if (depth > 0) return asColor(o.base ?? o.default, depth - 1)
      }
      return undefined
    }
    const themeColor = (...paths: string[]): unknown => {
      for (const path of paths) {
        let v: unknown = ctx.theme
        for (const k of path.split(".")) v = v && typeof v === "object" ? (v as Record<string, unknown>)[k] : undefined
        const c = asColor(v)
        if (c !== undefined) return c
      }
      return undefined
    }
````

## Environment variables

| Variable | Default | Description |
| --- | --- | --- |
| `SEARXNG_URL` | *(blank)* | Base URL of the SearXNG instance. If blank, only DDG/Bing scraping is used. A missing scheme is treated as `http://`. |
| `MAX_SEARCH_RESULTS` | `8` | Results per query (3-20). |
| `MAX_PAGES_PER_SEARCH` | `3` | Pages fetched and read per search (1-6). |
| `FETCH_TIMEOUT_MS` | `8000` | Per-page fetch timeout (2000-20000). |
| `DEFAULT_LANGUAGE` | `en-us` | Search locale. |
| `SEARCH_RECENCY_WINDOW` | `year` | Default recency: `day`, `week`, `month`, `year`, `any`. |
| `WEBSEARCH_USER_AGENT` | Chrome UA | Override the HTTP user agent. |

## Tools

| Tool | Purpose |
| --- | --- |
| `clarify` | Detect ambiguity before searching. |
| `search` | Search the web and read the top pages. |
| `fetch_and_read` | Fetch and extract the text of a specific URL. |
| `deep_search` | Search multiple angles on one topic. |
| `fact_check` | Cross-check a claim against supporting and opposing evidence. |
| `verify_statistic` | Trace a number/percentage to its source. |
| `find_primary_source` | Find the original study/report behind a claim. |
| `search_recent` | Time-filtered search. |
| `compare_sources` | Compare multiple sources for agreement, conflict, and framing. |
| `find_expert_views` | Find expert/academic/institutional consensus and dissent. |
| `search_academic` | Search arXiv, PubMed, and Semantic Scholar. |
| `research_topic` | Produce a structured multi-angle research brief. |
| `search_news` | News-focused search that prefers established journalism. |
| `check_source` | Assess a URL/domain's credibility and reputation. |

## Manual test

A protocol smoke test without OpenCode:

```sh
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"t","version":"1"}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | SEARXNG_URL=http://freedombox.local/searx python3 server.py
```

Only protocol traffic is written to stdout; diagnostics go to stderr.
````

**`/home/subhasis/.config/opencode/mcp/web-search/server.py` — 82309 bytes, sha256 `4631dc470ee59b0c91f393ec30faa73a9a02da601f66ce9f6ae36c90c6f77148`**

````python
#!/usr/bin/env python3
"""
web-search MCP server.

A stdio Model Context Protocol server ported from the LM Studio plugin
`ouroboroid/web-search` (originally by altra), which is itself a research-grade
web search tool: it searches, reads pages, verifies claims, compares sources
and reports publisher diversity.

Changes from the LM Studio plugin:
  * Runs as an MCP server (stdio JSON-RPC) instead of an LM Studio plugin.
  * Pure Python standard library - no npm/Node/TypeScript toolchain needed.
  * The LM Studio embedding reranker (`nomic-embed-text`) has been removed
    completely. SearXNG already de-duplicates results, so reranking is not
    required.
  * Adds a SearXNG HTML fallback for instances where the JSON API is disabled.
  * Adds an optional mDNS (avahi) fallback for `*.local` SearXNG hosts.

Configuration is via environment variables (all optional except the URL):
  SEARXNG_URL              Base URL, e.g. http://freedombox.local/searx
  MAX_SEARCH_RESULTS       default 8   (3-20)
  MAX_PAGES_PER_SEARCH     default 3   (1-6)
  FETCH_TIMEOUT_MS         default 8000 (2000-20000)
  DEFAULT_LANGUAGE         default en-us
  SEARCH_RECENCY_WINDOW    default year (day|week|month|year|any)
  WEBSEARCH_USER_AGENT     override the fetch user agent

The server only writes protocol messages to stdout. All diagnostics go to
stderr, so stdout stays a clean MCP transport.
"""

from __future__ import annotations

import gzip
import json
import os
import re
import socket
import ssl
import subprocess
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
import zlib
from datetime import datetime
from html import unescape

SERVER_NAME = "web-search"
SERVER_VERSION = "1.0.0"

# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------


def _env_int(name: str, default: int, low: int, high: int) -> int:
    try:
        value = int(os.environ.get(name, "").strip())
    except (TypeError, ValueError):
        return default
    return max(low, min(high, value))


def _env_text(name: str, default: str) -> str:
    value = os.environ.get(name)
    return default if value is None else value.strip()


def _normalise_base_url(value: str) -> str:
    value = value.strip().rstrip("/")
    if value and not re.match(r"^[a-zA-Z][a-zA-Z0-9+.-]*://", value):
        value = "http://" + value
    return value


class Config:
    def __init__(self) -> None:
        self.max_results = _env_int("MAX_SEARCH_RESULTS", 8, 3, 20)
        self.max_pages = _env_int("MAX_PAGES_PER_SEARCH", 3, 1, 6)
        self.timeout_ms = _env_int("FETCH_TIMEOUT_MS", 8000, 2000, 20000)
        self.locale = _env_text("DEFAULT_LANGUAGE", "en-us") or "en-us"
        self.searxng_url = _normalise_base_url(_env_text("SEARXNG_URL", ""))
        self.recency_window = (_env_text("SEARCH_RECENCY_WINDOW", "year") or "year").lower()
        self.user_agent = _env_text(
            "WEBSEARCH_USER_AGENT",
            "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 "
            "(KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36",
        )

    @property
    def timeout_s(self) -> float:
        return self.timeout_ms / 1000.0

    def search_window(self):
        return {"day": "d", "week": "w", "month": "m", "year": "y"}.get(self.recency_window)


CONFIG = Config()

# ---------------------------------------------------------------------------
# Small helpers
# ---------------------------------------------------------------------------


def jdump(obj) -> str:
    return json.dumps(obj, indent=2, ensure_ascii=False)


def truncate_at_word(text: str, maximum: int) -> str:
    if len(text) <= maximum:
        return text
    cut = text.rfind(" ", 0, maximum)
    return text[:cut] if cut > 0 else text[:maximum]


def root_domain(url: str) -> str:
    try:
        host = urllib.parse.urlsplit(url).hostname or url
        host = host.removeprefix("www.")
        parts = host.split(".")
        return ".".join(parts[-2:]) if len(parts) >= 2 else host
    except Exception:
        return url


def publisher_diversity_instruction(success_urls) -> str:
    if not success_urls:
        return "No pages successfully read. Do not assert any facts - re-search or inform the user."
    domains = {root_domain(url) for url in success_urls}
    count = len(domains)
    if count == 1:
        domain = next(iter(domains))
        return (
            f"WARNING: All pages read are from the same publisher ({domain}). "
            "Every claim here is SINGLE-SOURCE = UNVERIFIED. Call fact_check on key "
            "claims, or explicitly label them as unverified before presenting."
        )
    return (
        f"{count} independent publisher(s) read. For each key claim: check if 2+ of "
        "these publishers support it. Single-source claims must be labeled UNVERIFIED."
    )


def _as_int(value, default: int, low: int, high: int) -> int:
    try:
        number = int(value)
    except (TypeError, ValueError):
        number = default
    return max(low, min(high, number))


def _as_list(value) -> list:
    if value is None:
        return []
    if isinstance(value, (list, tuple)):
        return list(value)
    return [value]


# ---------------------------------------------------------------------------
# HTTP
# ---------------------------------------------------------------------------

_SSL_CONTEXT = ssl.create_default_context()
_MDNS_CACHE: dict[str, str] = {}
_MDNS_FAIL_UNTIL: dict[str, float] = {}
_FETCH_HEADERS = {
    "User-Agent": CONFIG.user_agent,
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
    "Accept-Language": "en-US,en;q=0.9",
    "Accept-Encoding": "identity",
}


def _resolve_local_host(host: str) -> str:
    """Resolve a `.local` host with avahi when the system resolver cannot.

    systemd-resolved does not always have mDNS enabled, while a Freedombox is
    commonly only advertised over mDNS. avahi-resolve is present on most
    desktop Linux installs; if it is missing we simply let the normal request
    fail with the original error.
    """
    if host in _MDNS_CACHE:
        return _MDNS_CACHE[host]
    try:
        socket.getaddrinfo(host, None)
        return host
    except socket.gaierror:
        pass
    if not host.endswith(".local"):
        return host
    now = time.monotonic()
    if _MDNS_FAIL_UNTIL.get(host, 0.0) > now:
        # The host was unreachable a moment ago; don't pay the avahi timeout
        # again on every query. It will be retried after the short cooldown.
        return host
    try:
        completed = subprocess.run(
            ["avahi-resolve", "-n", host],
            capture_output=True,
            text=True,
            timeout=4,
            check=False,
        )
        if completed.returncode == 0:
            addresses = []
            for line in completed.stdout.splitlines():
                fields = line.split()
                if len(fields) >= 2:
                    addresses.append(fields[-1])
            # Prefer IPv4 when avahi returns both families.
            chosen = next((addr for addr in addresses if ":" not in addr), None)
            if chosen is None and addresses:
                chosen = addresses[0]
            if chosen:
                _MDNS_CACHE[host] = chosen
                _MDNS_FAIL_UNTIL.pop(host, None)
                return chosen
    except (OSError, subprocess.SubprocessError):
        pass
    _MDNS_FAIL_UNTIL[host] = now + 30
    return host


def _prepare_url(url: str):
    """Return (url_for_transport, extra_headers).

    For plain-HTTP `*.local` URLs we may replace the hostname with the avahi IP
    and keep the original host in the Host header.
    """
    parts = urllib.parse.urlsplit(url)
    if parts.scheme != "http" or not parts.hostname or not parts.hostname.endswith(".local"):
        return url, {}
    resolved = _resolve_local_host(parts.hostname)
    if resolved == parts.hostname:
        return url, {}
    netloc = resolved
    if parts.port:
        netloc = f"{resolved}:{parts.port}"
    request_url = urllib.parse.urlunsplit(
        (parts.scheme, netloc, parts.path, parts.query, parts.fragment)
    )
    return request_url, {"Host": parts.netloc}


def http_get(
    url: str,
    timeout_s: float,
    headers: dict | None = None,
    max_bytes: int = 8_000_000,
) -> str:
    request_url, extra_headers = _prepare_url(url)
    merged = dict(_FETCH_HEADERS)
    if headers:
        merged.update(headers)
    merged.update(extra_headers)
    request = urllib.request.Request(request_url, headers=merged, method="GET")
    with urllib.request.urlopen(request, timeout=timeout_s, context=_SSL_CONTEXT) as response:
        status = getattr(response, "status", 200)
        if status >= 400:
            raise urllib.error.HTTPError(url, status, f"HTTP {status}", response.headers, None)
        content_type = response.headers.get("Content-Type", "") or ""
        encoding = (response.headers.get("Content-Encoding", "") or "").lower()
        raw = response.read(max_bytes)
        if encoding == "gzip":
            raw = gzip.decompress(raw)
        elif encoding == "deflate":
            try:
                raw = zlib.decompress(raw)
            except zlib.error:
                raw = zlib.decompress(raw, -zlib.MAX_WBITS)
        charset = "utf-8"
        match = re.search(r"charset=([\w.-]+)", content_type, re.I)
        if match:
            charset = match.group(1)
        try:
            return raw.decode(charset, errors="replace")
        except LookupError:
            return raw.decode("utf-8", errors="replace")


# ---------------------------------------------------------------------------
# HTML extraction
# ---------------------------------------------------------------------------

_SCRIPT_RE = re.compile(r"<script[\s\S]*?</script>", re.I)
_STYLE_RE = re.compile(r"<style[\s\S]*?</style>", re.I)
_NAV_RE = re.compile(r"<nav[\s\S]*?</nav>", re.I)
_FOOTER_RE = re.compile(r"<footer[\s\S]*?</footer>", re.I)
_ASIDE_RE = re.compile(r"<aside[\s\S]*?</aside>", re.I)
_HEADER_RE = re.compile(r"<header[\s\S]*?</header>", re.I)
_NOSCRIPT_RE = re.compile(r"<noscript[\s\S]*?</noscript>", re.I)
_TAG_RE = re.compile(r"<[^>]+>")
_WS_RE = re.compile(r"\s{2,}")
_ARTICLE_RE = re.compile(r"<article[^>]*>([\s\S]*?)</article>", re.I)
_MAIN_RE = re.compile(r"<main[^>]*>([\s\S]*?)</main>", re.I)
_CONTENT_DIV_RE = re.compile(
    r'<div[^>]+(?:class|id)="[^"]*(?:content|article|post|entry|story)[^"]*"[^>]*>([\s\S]*?)</div>',
    re.I,
)
_TITLE_RE = re.compile(r"<title[^>]*>([^<]{1,200})</title>", re.I)
_OG_TITLE_RE = re.compile(r"<meta[^>]+og:title[^>]*>", re.I)
_CONTENT_ATTR_RE = re.compile(r'content="([^"]{1,200})"', re.I)


def decode_entities(text: str) -> str:
    return (
        text.replace("&nbsp;", " ")
        .replace("&amp;", "&")
        .replace("&lt;", "<")
        .replace("&gt;", ">")
        .replace("&quot;", '"')
        .replace("&#39;", "'")
    )


def clean_html(html: str) -> str:
    text = _SCRIPT_RE.sub(" ", html)
    text = _STYLE_RE.sub(" ", text)
    text = _NAV_RE.sub(" ", text)
    text = _FOOTER_RE.sub(" ", text)
    text = _ASIDE_RE.sub(" ", text)
    text = _HEADER_RE.sub(" ", text)
    text = _NOSCRIPT_RE.sub(" ", text)
    text = _TAG_RE.sub(" ", text)
    text = decode_entities(text)
    return _WS_RE.sub(" ", text).strip()


def extract_text(html: str, max_chars: int = 8000) -> str:
    match = _ARTICLE_RE.search(html) or _MAIN_RE.search(html) or _CONTENT_DIV_RE.search(html)
    source = match.group(1) if match else html
    return clean_html(source)[:max_chars]


def extract_title(html: str) -> str:
    match = _TITLE_RE.search(html)
    if match:
        return re.sub(r"\s+", " ", match.group(1)).strip()
    og_tag = _OG_TITLE_RE.search(html)
    if og_tag:
        content_match = _CONTENT_ATTR_RE.search(og_tag.group(0))
        if content_match:
            return content_match.group(1).strip()
    return "Untitled"


def strip_tags_search(html: str) -> str:
    text = _TAG_RE.sub(" ", html)
    text = decode_entities(text)
    return re.sub(r"\s+", " ", text).strip()


def fetch_page(url: str, timeout_s: float, max_chars: int = 8000) -> dict:
    try:
        try:
            request_url, extra_headers = _prepare_url(url)
            headers = dict(_FETCH_HEADERS)
            headers.update(extra_headers)
            request = urllib.request.Request(request_url, headers=headers, method="GET")
            with urllib.request.urlopen(request, timeout=timeout_s, context=_SSL_CONTEXT) as response:
                content_type = response.headers.get("Content-Type", "") or ""
                if "text" not in content_type.lower():
                    return {
                        "url": url,
                        "title": "",
                        "text": "",
                        "wordCount": 0,
                        "error": f"Non-text content: {content_type}",
                    }
                encoding = (response.headers.get("Content-Encoding", "") or "").lower()
                raw = response.read(8_000_000)
                if encoding == "gzip":
                    raw = gzip.decompress(raw)
                elif encoding == "deflate":
                    try:
                        raw = zlib.decompress(raw)
                    except zlib.error:
                        raw = zlib.decompress(raw, -zlib.MAX_WBITS)
                charset_match = re.search(r"charset=([\w.-]+)", content_type, re.I)
                charset = charset_match.group(1) if charset_match else "utf-8"
                try:
                    html = raw.decode(charset, errors="replace")
                except LookupError:
                    html = raw.decode("utf-8", errors="replace")
        except urllib.error.HTTPError as exc:
            return {"url": url, "title": "", "text": "", "wordCount": 0, "error": f"HTTP {exc.code}"}
        except Exception as exc:  # noqa: BLE001 - surface any network failure as data
            return {"url": url, "title": "", "text": "", "wordCount": 0, "error": str(exc)}

        title = extract_title(html)
        extracted = extract_text(html, max_chars)
        return {
            "url": url,
            "title": title,
            "text": extracted,
            "wordCount": len(extracted.split()),
        }
    except Exception as exc:  # pragma: no cover - defensive
        return {"url": url, "title": "", "text": "", "wordCount": 0, "error": str(exc)}


# ---------------------------------------------------------------------------
# Search backends
# ---------------------------------------------------------------------------

SEARXNG_TIME = {"d": "day", "w": "week", "m": "month", "y": "year"}
_SEARX_ARTICLE_RE = re.compile(
    r'<article[^>]*class="[^"]*result[^"]*"[^>]*>([\s\S]*?)</article>', re.I
)
_SEARX_H3_A_RE = re.compile(r'<h3[^>]*>[\s\S]*?<a[^>]+href="([^"]+)"[^>]*>([\s\S]*?)</a>', re.I)
_SEARX_ANY_A_RE = re.compile(r'<a[^>]+href="(https?://[^"]+)"[^>]*>([\s\S]*?)</a>', re.I)
_SEARX_SNIPPET_RE = re.compile(r'<p[^>]*class="[^"]*content[^"]*"[^>]*>([\s\S]*?)</p>', re.I)


def _searxng_params(query: str, maximum: int, time_key):
    params = {"q": query, "format": "json"}
    if time_key:
        mapped = SEARXNG_TIME.get(time_key)
        if mapped:
            params["time_range"] = mapped
    return params


def search_searxng(base_url: str, query: str, maximum: int, timeout_s: float, time_key):
    """Query a SearXNG instance, preferring its JSON API and falling back to HTML."""
    base = base_url.rstrip("/") + "/search"
    params = _searxng_params(query, maximum, time_key)
    url = f"{base}?{urllib.parse.urlencode(params)}"
    json_error = None
    try:
        body = http_get(
            url,
            timeout_s,
            headers={
                "User-Agent": CONFIG.user_agent,
                "Accept": "application/json,text/html;q=0.9,*/*;q=0.8",
            },
        )
        data = json.loads(body)
        results = []
        for item in (data.get("results") or [])[:maximum]:
            results.append(
                {
                    "title": item.get("title") or "",
                    "url": item.get("url") or "",
                    "snippet": item.get("content") or "",
                }
            )
        if results:
            return results
        json_error = "SearXNG returned no JSON results"
    except Exception as exc:  # noqa: BLE001 - fall back to HTML
        json_error = str(exc)

    # HTML fallback: some SearXNG instances disable the JSON format but still
    # expose the normal results page.
    html_params = {"q": query}
    if time_key and time_key in SEARXNG_TIME:
        html_params["time_range"] = SEARXNG_TIME[time_key]
    html_url = f"{base}?{urllib.parse.urlencode(html_params)}"
    try:
        html = http_get(
            html_url,
            timeout_s,
            headers={
                "User-Agent": CONFIG.user_agent,
                "Accept": "text/html,application/xhtml+xml;q=0.9,*/*;q=0.8",
            },
        )
    except Exception as exc:  # noqa: BLE001
        raise RuntimeError(f"SearXNG failed ({json_error}); HTML fallback failed: {exc}") from exc

    results = []
    seen = set()
    for block_match in _SEARX_ARTICLE_RE.finditer(html):
        block = block_match.group(1)
        link_match = _SEARX_H3_A_RE.search(block) or _SEARX_ANY_A_RE.search(block)
        if not link_match:
            continue
        result_url = unescape(link_match.group(1))
        if not result_url.startswith("http") or result_url in seen:
            continue
        seen.add(result_url)
        title = strip_tags_search(link_match.group(2))
        snippet_match = _SEARX_SNIPPET_RE.search(block)
        snippet = strip_tags_search(snippet_match.group(1)) if snippet_match else ""
        if title:
            results.append({"title": title, "url": result_url, "snippet": snippet})
        if len(results) >= maximum:
            break
    if not results:
        raise RuntimeError(f"SearXNG failed ({json_error}); HTML fallback returned no results")
    return results


_DDG_LINK_RE = re.compile(r'class="result__a"[^>]+href="([^"]+)"[^>]*>([\s\S]*?)</a>', re.I)
_DDG_UDDG_RE = re.compile(r'[?]uddg=([^&"]+)')
_DDG_SNIPPET_RE = re.compile(r'class="result__snippet"[^>]*>([\s\S]*?)</(?:div|a)>', re.I)


def scrape_ddg(query: str, maximum: int, time_key, locale: str = "en-us"):
    params = {"q": query, "kl": locale}
    if time_key:
        params["df"] = time_key
    html = http_get(
        f"https://html.duckduckgo.com/html/?{urllib.parse.urlencode(params)}",
        10,
        headers={
            "User-Agent": CONFIG.user_agent,
            "Accept": "text/html,application/xhtml+xml;q=0.9,*/*;q=0.8",
        },
    )
    links = []
    for match in _DDG_LINK_RE.finditer(html):
        if len(links) >= maximum:
            break
        raw_url = match.group(1)
        uddg = _DDG_UDDG_RE.search(raw_url)
        result_url = raw_url
        if uddg:
            try:
                result_url = urllib.parse.unquote(uddg.group(1))
            except Exception:
                continue
        if not result_url.startswith("http"):
            continue
        title = strip_tags_search(match.group(2))
        if title:
            links.append({"url": result_url, "title": title})
    if not links:
        return []
    snippets = [strip_tags_search(m.group(1)) for m in _DDG_SNIPPET_RE.finditer(html)]
    return [
        {"url": link["url"], "title": link["title"], "snippet": snippets[i] if i < len(snippets) else ""}
        for i, link in enumerate(links)
    ]


_BING_LI_RE = re.compile(r'<li class="b_algo">([\s\S]*?)</li>', re.I)
_BING_LINK_RE = re.compile(
    r'<h2[^>]*>\s*<a[^>]+href="(https?://[^"]+)"[^>]*>([\s\S]*?)</a>', re.I
)
_BING_SNIPPET_RE = re.compile(
    r'<div class="b_caption"[^>]*>[\s\S]*?<p[^>]*>([\s\S]*?)</p>', re.I
)
_BING_P_RE = re.compile(r"<p[^>]*>([\s\S]*?)</p>", re.I)


def scrape_bing(query: str, maximum: int):
    html = http_get(
        "https://www.bing.com/search?"
        + urllib.parse.urlencode({"q": query, "count": maximum, "setlang": "en", "cc": "us"}),
        10,
        headers={
            "User-Agent": CONFIG.user_agent,
            "Accept": "text/html,application/xhtml+xml;q=0.9,*/*;q=0.8",
        },
    )
    results = []
    for block_match in _BING_LI_RE.finditer(html):
        if len(results) >= maximum:
            break
        block = block_match.group(1)
        link_match = _BING_LINK_RE.search(block)
        if not link_match:
            continue
        title = strip_tags_search(link_match.group(2))
        if not title:
            continue
        snippet_match = _BING_SNIPPET_RE.search(block) or _BING_P_RE.search(block)
        results.append(
            {
                "title": title,
                "url": link_match.group(1),
                "snippet": strip_tags_search(snippet_match.group(1)) if snippet_match else "",
            }
        )
    return results


def search_web(query: str, maximum: int, time_key, locale: str, searxng_url: str):
    """SearXNG -> DuckDuckGo HTML -> Bing HTML, with URL de-duplication."""
    results = []
    if searxng_url:
        try:
            results = search_searxng(searxng_url, query, maximum, 10, time_key)
        except Exception as exc:  # noqa: BLE001 - fall through
            print(f"[web-search] SearXNG error: {exc}", file=sys.stderr)
            results = []
    if not results:
        try:
            results = scrape_ddg(query, maximum, time_key, locale)
        except Exception as exc:  # noqa: BLE001 - fall through
            print(f"[web-search] DuckDuckGo error: {exc}", file=sys.stderr)
            results = []
    if not results:
        try:
            results = scrape_bing(query, maximum)
        except Exception as exc:  # noqa: BLE001
            print(f"[web-search] Bing error: {exc}", file=sys.stderr)
            results = []

    deduped = []
    seen = set()
    for item in results:
        url = item.get("url") or ""
        if not url or url in seen:
            continue
        seen.add(url)
        deduped.append(item)
    return deduped[:maximum]


# ---------------------------------------------------------------------------
# Credibility
# ---------------------------------------------------------------------------

GOV_DOMAINS = re.compile(r"\.(gov|mil)(\.[\w]+)?$", re.I)
EDU_DOMAINS = re.compile(r"\.(edu|ac\.\w{2}|edu\.\w{2})(\.[\w]+)?$", re.I)
NEWS_DOMAINS = {
    "reuters.com", "apnews.com", "bbc.com", "bbc.co.uk", "theguardian.com",
    "nytimes.com", "washingtonpost.com", "economist.com", "ft.com",
    "bloomberg.com", "wsj.com", "npr.org", "aljazeera.com", "theatlantic.com",
    "nature.com", "science.org", "scientificamerican.com", "newscientist.com",
    "technologyreview.com", "arstechnica.com", "wired.com",
}
ACADEMIC_DOMAINS = {
    "arxiv.org", "pubmed.ncbi.nlm.nih.gov", "semanticscholar.org",
    "scholar.google.com", "jstor.org", "researchgate.net",
    "ncbi.nlm.nih.gov", "springer.com", "nature.com", "cell.com",
}
LOW_CREDIBILITY_SIGNALS = [
    "blogspot.com", "wordpress.com", "reddit.com", "quora.com", "yahoo.com", "medium.com",
]


def assess_domain_credibility(url: str) -> dict:
    try:
        hostname = (urllib.parse.urlsplit(url).hostname or "").removeprefix("www.")
        signals = []
        domain_type = "website"
        credibility = "unknown"
        if GOV_DOMAINS.search(hostname):
            domain_type, credibility = "government", "high"
            signals.append("government domain")
        elif EDU_DOMAINS.search(hostname):
            domain_type, credibility = "academic institution", "high"
            signals.append("educational domain")
        elif hostname in ACADEMIC_DOMAINS:
            domain_type, credibility = "academic/research", "high"
            signals.append("known academic platform")
        elif hostname in NEWS_DOMAINS:
            domain_type, credibility = "established news outlet", "high"
            signals.append("established journalism")
        elif hostname == "wikipedia.org" or hostname.endswith(".wikipedia.org"):
            domain_type, credibility = "encyclopedia", "medium"
            signals.append("Wikipedia - reliable overview but verify citations for facts")
        elif any(signal in hostname for signal in LOW_CREDIBILITY_SIGNALS):
            domain_type, credibility = "user-generated content", "low"
            signals.append("user-generated / blog platform - verify claims independently")
        else:
            signals.append("unknown publication - check About page, author credentials, citations")
        return {"type": domain_type, "credibility": credibility, "signals": signals}
    except Exception:
        return {"type": "unknown", "credibility": "unknown", "signals": ["could not parse URL"]}


# ---------------------------------------------------------------------------
# Search + read
# ---------------------------------------------------------------------------


class WebSearch:
    def __init__(self, config: Config) -> None:
        self.cfg = config

    def search_window(self):
        return self.cfg.search_window()

    def search(self, query: str, maximum: int, time_key=None):
        return search_web(
            query,
            maximum,
            time_key if time_key is not None else self.search_window(),
            self.cfg.locale,
            self.cfg.searxng_url,
        )

    def search_and_read(self, query, maximum, max_pages, time_key=None, dedup=None):
        hits = self.search(query, maximum, time_key)
        pages = []
        for hit in hits:
            if sum(1 for page in pages if not page.get("error")) >= max_pages:
                break
            if dedup is not None and hit["url"] in dedup:
                continue
            if dedup is not None:
                dedup.add(hit["url"])
            pages.append(fetch_page(hit["url"], self.cfg.timeout_s))
            time.sleep(0.25)
        return hits, pages

    # -- handlers -----------------------------------------------------------

    def clarify(self, args):
        question = str(args.get("question", ""))
        signals = detect_ambiguity_signals(question)
        if not signals:
            return {
                "status": "READY",
                "refined_query": question,
                "instruction": "Question is specific enough. Call the appropriate search tool now using refined_query.",
            }
        return {
            "status": "CLARIFY",
            "ambiguity_signals": signals,
            "instruction": (
                "DO NOT search yet. Ask the user 1-3 focused questions based on the "
                "ambiguity signals above. Keep questions short and concrete - one topic "
                "per question. Only call a search tool after the user answers."
            ),
        }

    def tool_search(self, args):
        query = str(args["query"])
        max_pages = _as_int(args.get("max_pages_to_read", 3), 3, 1, 6)
        hits, pages = self.search_and_read(query, self.cfg.max_results, max_pages)
        page_details = [
            {
                "url": page["url"],
                "title": page["title"],
                "status": f"error: {page['error']}" if page.get("error") else f"read ({page['wordCount']} words)",
                "credibility": assess_domain_credibility(page["url"]),
                "content": None if page.get("error") else page["text"],
            }
            for page in pages
        ]
        snippet_only = [
            {
                "title": hit["title"],
                "url": hit["url"],
                "snippet": hit["snippet"],
                "credibility": assess_domain_credibility(hit["url"]),
            }
            for hit in hits[max_pages:]
        ]
        success_urls = [page["url"] for page in pages if not page.get("error")]
        return {
            "query": query,
            "total_results_found": len(hits),
            "pages_read": len(success_urls),
            "independent_publishers_read": len({root_domain(url) for url in success_urls}),
            "pages_read_content": page_details,
            "additional_snippets": snippet_only,
            "instruction": publisher_diversity_instruction(success_urls)
            + " Cite specific sources. Distinguish facts from inferences.",
        }

    def fetch_and_read(self, args):
        url = str(args["url"])
        max_chars = _as_int(args.get("max_chars", 8000), 8000, 1000, 20000)
        page = fetch_page(url, self.cfg.timeout_s, max_chars)
        if page.get("error"):
            return {"url": url, "error": page["error"], "hint": "Try a different URL or use the search tool."}
        return {
            "url": url,
            "title": page["title"],
            "word_count": page["wordCount"],
            "source_credibility": assess_domain_credibility(url),
            "content": page["text"],
            "instruction": "Reason over this content directly. Quote specific passages when citing facts.",
        }

    def deep_search(self, args):
        topic = str(args["topic"])
        angles = [str(angle) for angle in _as_list(args.get("angles"))][:5]
        pages_per_angle = _as_int(args.get("pages_per_angle", 2), 2, 1, 3)
        default_angles = [
            f"{topic} overview key facts",
            f"{topic} latest research findings",
            f"{topic} criticism problems limitations",
            f"{topic} expert consensus",
        ]
        search_angles = angles or default_angles
        fetched_urls = set()
        results = []
        for angle in search_angles:
            query = f"{topic} {angle}" if angles else angle
            hits, pages = self.search_and_read(
                query, self.cfg.max_results, pages_per_angle, None, fetched_urls
            )
            results.append(
                {
                    "angle": angle,
                    "query": query,
                    "hits": [
                        {"title": hit["title"], "url": hit["url"], "snippet": hit["snippet"]}
                        for hit in hits[pages_per_angle:]
                    ],
                    "pages": [
                        {
                            "url": page["url"],
                            "title": page["title"],
                            "credibility": assess_domain_credibility(page["url"]),
                            "content": None if page.get("error") else page["text"],
                            **({"error": page["error"]} if page.get("error") else {}),
                        }
                        for page in pages
                    ],
                }
            )
            time.sleep(0.35)
        return {
            "topic": topic,
            "angles_searched": len(search_angles),
            "results": results,
            "instruction": (
                "Synthesize across ALL angles above. Do NOT just summarize angle 1. "
                "Surface agreements and disagreements between angles. Identify what is "
                "well-established vs what is contested. Flag any angle where sources were "
                "thin or contradicted each other."
            ),
        }

    def fact_check(self, args):
        claim = str(args["claim"])
        searches = [
            {"angle": "direct", "query": claim},
            {"angle": "opposing", "query": f'"{truncate_at_word(claim, 60)}" false wrong debunked myth'},
            {"angle": "evidence", "query": f'evidence research study "{truncate_at_word(claim, 80)}"'},
            {"angle": "expert", "query": f"experts scientists say {claim[:80]}"},
        ]
        angle_results = []
        for search in searches:
            hits, pages = self.search_and_read(
                search["query"], self.cfg.max_results, min(self.cfg.max_pages, 2)
            )
            angle_results.append(
                {
                    "angle": search["angle"],
                    "hits": [
                        {"title": hit["title"], "url": hit["url"], "snippet": hit["snippet"]}
                        for hit in hits
                    ],
                    "pages": [
                        {
                            "url": page["url"],
                            "title": page["title"],
                            "credibility": assess_domain_credibility(page["url"]),
                            "content": None if page.get("error") else page["text"],
                            **({"error": page["error"]} if page.get("error") else {}),
                        }
                        for page in pages
                    ],
                }
            )
            time.sleep(0.3)
        return {
            "claim": claim,
            "search_angles": angle_results,
            "verdict_guide": {
                "supported": "Multiple independent, credible sources directly confirm the claim.",
                "disputed": "Credible sources exist on both sides - the claim is contested.",
                "unsupported": "No solid evidence found; sources either don't address it or contradict it.",
                "nuanced": "Partially true - accurate in a specific context but misleading as a general statement.",
                "uncertain": "Coverage is thin, very recent, or sources are inconclusive.",
            },
            "instruction": (
                "Analyse ALL four search angles above. Count how many HIGH-credibility "
                "sources support vs oppose the claim. Assign a verdict from the guide. "
                "Explain the key evidence for your verdict. Flag any important context or caveats."
            ),
        }

    def verify_statistic(self, args):
        statistic = str(args["statistic"])
        context = str(args.get("context", "") or "")
        base = f"{statistic} {context}" if context else statistic
        searches = [
            {"angle": "direct", "query": base},
            {"angle": "primary_source", "query": f'source study report "{statistic[:60]}" original data'},
            {"angle": "fact_check", "query": f"{statistic[:80]} true false actual number"},
            {
                "angle": "updated_data",
                "query": f"latest {base} statistics data {datetime.now().year}",
            },
        ]
        results = []
        for search in searches:
            hits, pages = self.search_and_read(
                search["query"], self.cfg.max_results, min(self.cfg.max_pages, 2)
            )
            results.append(
                {
                    "angle": search["angle"],
                    "hits": [
                        {
                            "title": hit["title"],
                            "url": hit["url"],
                            "snippet": hit["snippet"],
                            "credibility": assess_domain_credibility(hit["url"]),
                        }
                        for hit in hits
                    ],
                    "pages": [
                        {
                            "url": page["url"],
                            "title": page["title"],
                            "credibility": assess_domain_credibility(page["url"]),
                            "content": None if page.get("error") else page["text"],
                            **({"error": page["error"]} if page.get("error") else {}),
                        }
                        for page in pages
                    ],
                }
            )
            time.sleep(0.3)
        return {
            "statistic": statistic,
            "context": context or None,
            "search_results": results,
            "instruction": (
                "Look for: (1) the actual number, (2) who published it, (3) the date, "
                "(4) the sample/scope. Identify the most credible primary source (gov, "
                "academic, major research org preferred). Note if the number you found "
                "differs from the stated statistic. Flag if the stat appears to be outdated, "
                "misattributed, or out of context. Never confirm a statistic without finding "
                "a credible source that explicitly states it."
            ),
        }

    def find_primary_source(self, args):
        claim = str(args["claim"])
        domain = str(args.get("domain", "") or "")
        base = f"{claim} {domain}" if domain else claim
        searches = [
            {"angle": "original_study", "query": f'original study research "{truncate_at_word(claim, 70)}"'},
            {"angle": "first_published", "query": f'first published source "{truncate_at_word(claim, 70)}" journal report'},
            {"angle": "official_source", "query": f"official government organization report {base}"},
            {"angle": "citation_trace", "query": f"cite source reference {base} who found"},
        ]
        results = []
        for search in searches:
            hits, pages = self.search_and_read(search["query"], self.cfg.max_results, 1)
            top = pages[0] if pages else None
            results.append(
                {
                    "angle": search["angle"],
                    "hits": [
                        {
                            "title": hit["title"],
                            "url": hit["url"],
                            "snippet": hit["snippet"],
                            "credibility": assess_domain_credibility(hit["url"]),
                        }
                        for hit in hits
                    ],
                    "top_page": (
                        {
                            "url": top["url"],
                            "title": top["title"],
                            "credibility": assess_domain_credibility(top["url"]),
                            "content": None if top.get("error") else top["text"],
                        }
                        if top
                        else None
                    ),
                }
            )
            time.sleep(0.3)
        return {
            "claim": claim,
            "domain": domain or None,
            "search_results": results,
            "credibility_priority": [
                "government",
                "academic institution",
                "academic/research",
                "established news outlet",
            ],
            "instruction": (
                "Find the single most authoritative source that originally made this claim. "
                "Prefer: peer-reviewed journals, government reports, official org publications. "
                "Avoid: secondary citations (articles that cite the study, not the study itself). "
                "State the publisher, year, and direct URL if found. If no primary source exists, "
                "say so clearly - the claim may be fabricated."
            ),
        }

    def search_recent(self, args):
        query = str(args["query"])
        window = str(args.get("window", "week") or "week")
        read_pages = _as_int(args.get("read_pages", 2), 2, 1, 4)
        time_map = {"day": "d", "week": "w", "month": "m", "year": "y"}
        hits, pages = self.search_and_read(
            query, self.cfg.max_results, read_pages, time_map.get(window)
        )
        success_urls = [page["url"] for page in pages if not page.get("error")]
        return {
            "query": query,
            "window": window,
            "results_found": len(hits),
            "independent_publishers_read": len({root_domain(url) for url in success_urls}),
            "results": [
                {
                    "title": hit["title"],
                    "url": hit["url"],
                    "snippet": hit["snippet"],
                    "credibility": assess_domain_credibility(hit["url"]),
                }
                for hit in hits
            ],
            "pages_read": [
                {
                    "url": page["url"],
                    "title": page["title"],
                    "credibility": assess_domain_credibility(page["url"]),
                    "content": None if page.get("error") else page["text"],
                    **({"error": page["error"]} if page.get("error") else {}),
                }
                for page in pages
            ],
            "instruction": publisher_diversity_instruction(success_urls)
            + " Focus on what is NEW here. Note publication dates when visible in the "
            "content. Flag if results are actually older than the requested window.",
        }

    def compare_sources(self, args):
        topic = str(args["topic"])
        target_urls = [str(url) for url in _as_list(args.get("urls"))][:5]
        num_sources = _as_int(args.get("num_sources", 3), 3, 2, 5)
        if not target_urls:
            hits = self.search(topic, num_sources * 2)
            seen = set()
            for hit in hits:
                if len(target_urls) >= num_sources:
                    break
                try:
                    domain = urllib.parse.urlsplit(hit["url"]).hostname or ""
                except Exception:
                    continue
                if domain and domain not in seen:
                    seen.add(domain)
                    target_urls.append(hit["url"])
        pages = []
        for url in target_urls:
            page = fetch_page(url, self.cfg.timeout_s)
            pages.append(
                {
                    "url": url,
                    "title": page["title"],
                    "credibility": assess_domain_credibility(url),
                    "content": None if page.get("error") else page["text"],
                    **({"error": page["error"]} if page.get("error") else {}),
                }
            )
            time.sleep(0.25)
        return {
            "topic": topic,
            "sources_compared": len(pages),
            "sources": pages,
            "instruction": (
                "After reading all sources, identify: 1. AGREEMENTS - facts all sources "
                "agree on (high confidence). 2. CONFLICTS - where sources say different "
                "things (flag explicitly). 3. FRAMING DIFFERENCES - same facts, different "
                "emphasis or spin. 4. UNIQUE CLAIMS - things only one source reports "
                "(treat with lower confidence). Note the credibility level of each source "
                "when weighing disagreements."
            ),
        }

    def find_expert_views(self, args):
        topic = str(args["topic"])
        field = str(args.get("field", "") or "")
        base = f"{topic} {field}" if field else topic
        searches = [
            {"angle": "consensus", "query": f"{base} expert consensus scientists agree research shows"},
            {"angle": "research", "query": f"{base} peer reviewed study findings evidence"},
            {"angle": "official", "query": f"{base} official position WHO CDC government report"},
            {"angle": "dissent", "query": f"{base} experts disagree controversy scientific debate"},
        ]
        results = []
        for search in searches:
            hits, pages = self.search_and_read(
                search["query"], self.cfg.max_results, min(self.cfg.max_pages, 2)
            )
            results.append(
                {
                    "angle": search["angle"],
                    "hits": [
                        {
                            "title": hit["title"],
                            "url": hit["url"],
                            "snippet": hit["snippet"],
                            "credibility": assess_domain_credibility(hit["url"]),
                        }
                        for hit in hits
                    ],
                    "top_pages": [
                        {
                            "url": page["url"],
                            "title": page["title"],
                            "credibility": assess_domain_credibility(page["url"]),
                            "content": None if page.get("error") else page["text"],
                            **({"error": page["error"]} if page.get("error") else {}),
                        }
                        for page in pages
                    ],
                }
            )
            time.sleep(0.35)
        return {
            "topic": topic,
            "field": field or None,
            "search_results": results,
            "instruction": (
                "Prioritise HIGH-credibility sources (academic, gov, established science "
                "outlets). Clearly separate: (a) established consensus, (b) areas of active "
                "debate, (c) minority/fringe views. Quote or paraphrase specific expert "
                "statements with attribution. If consensus and dissent both exist, explain "
                "why - methodological differences, new evidence, etc."
            ),
        }

    def search_academic(self, args):
        topic = str(args["topic"])
        source = str(args.get("source", "all") or "all")
        raw_year = args.get("year_from")
        year_from = None if raw_year in (None, "") else _as_int(raw_year, 0, 1900, 2030)
        year_str = f" {year_from}" if year_from else ""
        source_map = {
            "arxiv": [f"site:arxiv.org {topic}{year_str}"],
            "pubmed": [f"site:pubmed.ncbi.nlm.nih.gov {topic}{year_str}"],
            "semantic_scholar": [f"site:semanticscholar.org {topic}{year_str}"],
            "all": [
                f"site:arxiv.org {topic}{year_str}",
                f"site:pubmed.ncbi.nlm.nih.gov {topic}{year_str}",
                f"site:semanticscholar.org {topic}{year_str}",
            ],
        }
        queries = source_map.get(source, source_map["all"])
        all_hits = []
        for query in queries:
            all_hits.extend(self.search(query, self.cfg.max_results))
            time.sleep(0.35)
        seen = set()
        deduped = []
        for hit in all_hits:
            if hit["url"] in seen:
                continue
            seen.add(hit["url"])
            deduped.append(hit)
        paper_pages = []
        for hit in deduped[: min(self.cfg.max_pages, 3)]:
            paper_pages.append(fetch_page(hit["url"], self.cfg.timeout_s, 4000))
            time.sleep(0.25)
        return {
            "topic": topic,
            "source": source,
            "year_from": year_from,
            "papers_found": len(deduped),
            "results": [
                {"title": hit["title"], "url": hit["url"], "snippet": hit["snippet"]} for hit in deduped
            ],
            "paper_content": [
                {
                    "url": page["url"],
                    "title": page["title"],
                    "content": None if page.get("error") else page["text"],
                    **({"error": page["error"]} if page.get("error") else {}),
                }
                for page in paper_pages
            ],
            "instruction": (
                "Extract: paper title, authors (if visible), publication year, key findings, "
                "methodology. Distinguish: (a) preprints (not peer reviewed), (b) peer-reviewed "
                "journal papers, (c) review papers. Note sample sizes, confidence intervals, and "
                "limitations where visible. Do not overstate findings - say 'the study found X "
                "in Y context' not 'it is proven that X'."
            ),
        }

    def research_topic(self, args):
        topic = str(args["topic"])
        depth = str(args.get("depth", "detailed") or "detailed")
        focus = str(args.get("focus", "") or "")
        focus_str = f" (focus: {focus})" if focus else ""
        base = f"{topic} {focus}" if focus else topic
        angle_templates = {
            "overview": [
                f"{base} what is overview",
                f"{base} key facts evidence",
                f"{base} expert opinion research",
            ],
            "detailed": [
                f"{base} definition background history",
                f"{base} evidence research studies findings",
                f"{base} criticism limitations problems",
                f"{base} expert consensus latest developments",
                f"{base} practical implications examples",
            ],
            "comprehensive": [
                f"{base} overview definition",
                f"{base} historical background",
                f"{base} recent research {datetime.now().year} studies",
                f"{base} evidence data statistics",
                f"{base} criticism counterargument debate",
                f"{base} expert consensus official position",
                f"{base} practical applications examples case studies",
            ],
        }
        pages_per_angle = {"overview": 2, "detailed": 2, "comprehensive": 3}
        angles = angle_templates.get(depth, angle_templates["detailed"])
        ppa = pages_per_angle.get(depth, 2)
        fetched_urls = set()
        sections = []
        for angle in angles:
            hits, pages = self.search_and_read(angle, self.cfg.max_results, ppa, None, fetched_urls)
            sections.append(
                {
                    "angle": angle,
                    "pages": [
                        {
                            "url": page["url"],
                            "title": page["title"],
                            "credibility": assess_domain_credibility(page["url"]),
                            "content": None if page.get("error") else page["text"],
                            **({"error": page["error"]} if page.get("error") else {}),
                        }
                        for page in pages
                    ],
                    "additional_hits": [
                        {"title": hit["title"], "url": hit["url"], "snippet": hit["snippet"]}
                        for hit in hits[ppa:]
                    ],
                }
            )
            time.sleep(0.35)
        return {
            "topic": topic,
            "focus": focus or None,
            "depth": depth,
            "angles_covered": len(angles),
            "research_sections": sections,
            "instruction": (
                f'Produce a structured research brief on: "{topic}{focus_str}". '
                "Structure your answer: 1. OVERVIEW - what is this, why it matters (2-3 "
                "sentences). 2. KEY ESTABLISHED FACTS - what the evidence clearly shows (cite "
                "sources). 3. CONTESTED AREAS - where sources disagree or evidence is mixed. "
                "4. EXPERT CONSENSUS - what the mainstream expert view is. 5. OPEN QUESTIONS - "
                "what remains unknown or actively debated. 6. KEY SOURCES - the 3-5 most credible "
                "sources found. 7. CONFIDENCE ASSESSMENT - overall confidence in the picture "
                "(high/medium/low) and why. Be direct. Cite sources. Never pad with filler."
            ),
        }

    def search_news(self, args):
        query = str(args["query"])
        window = str(args.get("window", "week") or "week")
        read_pages = _as_int(args.get("read_pages", 2), 2, 1, 4)
        time_map = {"day": "d", "week": "w", "month": "m", "any": None}
        time_key = time_map.get(window)
        queries = [
            query,
            f"{query} site:reuters.com OR site:apnews.com OR site:bbc.com OR "
            "site:theguardian.com OR site:npr.org",
        ]
        all_hits = []
        seen_urls = set()
        for item in queries:
            for hit in self.search(item, self.cfg.max_results, time_key):
                if hit["url"] not in seen_urls:
                    seen_urls.add(hit["url"])
                    all_hits.append(hit)
            time.sleep(0.3)
        hits_with_cred = [{**hit, "cred": assess_domain_credibility(hit["url"])} for hit in all_hits]
        ranked = [
            *(hit for hit in hits_with_cred if hit["cred"]["type"] == "established news outlet"),
            *(hit for hit in hits_with_cred if hit["cred"]["type"] != "established news outlet"),
        ]
        pages = []
        for hit in ranked:
            if len(pages) >= read_pages:
                break
            page = fetch_page(hit["url"], self.cfg.timeout_s)
            pages.append(
                {
                    "url": hit["url"],
                    "title": page["title"] or hit["title"],
                    "credibility": hit["cred"],
                    "content": None if page.get("error") else page["text"],
                    **({"error": page["error"]} if page.get("error") else {}),
                }
            )
            time.sleep(0.25)
        success_urls = [page["url"] for page in pages if not page.get("error")]
        return {
            "query": query,
            "window": window,
            "total_results": len(ranked),
            "high_credibility_count": sum(
                1 for hit in ranked if hit["cred"]["credibility"] == "high"
            ),
            "independent_publishers_read": len({root_domain(url) for url in success_urls}),
            "results": [
                {
                    "title": hit["title"],
                    "url": hit["url"],
                    "snippet": hit["snippet"],
                    "credibility": hit["cred"],
                }
                for hit in ranked
            ],
            "articles_read": pages,
            "instruction": publisher_diversity_instruction(success_urls)
            + " Focus on what the HIGH-credibility news sources report. Note: (1) who is "
            "reporting it, (2) what primary sources they cite, (3) what is confirmed vs "
            "alleged. Distinguish official statements, named sources, and anonymous sources.",
        }

    def check_source(self, args):
        url = str(args["url"])
        domain = url
        try:
            parsed = urllib.parse.urlsplit(url if url.startswith("http") else f"https://{url}")
            domain = (parsed.hostname or url).removeprefix("www.")
        except Exception:
            pass
        credibility = assess_domain_credibility(url if url.startswith("http") else f"https://{url}")
        reputation_searches = [
            f'"{domain}" media bias reliability credibility',
            f'"{domain}" about publication editorial standards',
        ]
        reputation = []
        for query in reputation_searches:
            hits = self.search(query, 5)
            reputation.append(
                {
                    "query": query,
                    "hits": [
                        {"title": hit["title"], "url": hit["url"], "snippet": hit["snippet"]}
                        for hit in hits
                    ],
                }
            )
            time.sleep(0.25)
        try:
            if url.startswith("http"):
                origin = urllib.parse.urlsplit(url)
                about_url = f"{origin.scheme}://{origin.netloc}/about"
            else:
                about_url = f"https://{domain}/about"
        except Exception:
            about_url = f"https://{domain}/about"
        fetched = fetch_page(about_url, min(self.cfg.timeout_s, 5), 3000)
        return {
            "url": url,
            "domain": domain,
            "credibility_assessment": credibility,
            "about_page": {"url": about_url, "content": None if fetched.get("error") else fetched["text"]},
            "reputation_search": reputation,
            "red_flags_to_check": [
                "No named authors or editorial team",
                "No 'About' page or contact information",
                "Domain registered recently with no track record",
                "Known for publishing misleading or sensationalist content",
                "Listed on media bias databases as unreliable",
                "Primary revenue from clickbait advertising",
                "No corrections policy",
            ],
            "instruction": (
                "Give a credibility verdict: HIGH / MEDIUM / LOW / UNKNOWN. Explain what you "
                "found about this source. Note any red flags. Say whether it is safe to cite "
                "this source for factual claims."
            ),
        }


# ---------------------------------------------------------------------------
# Ambiguity detection
# ---------------------------------------------------------------------------

AMBIGUOUS_TERMS = {
    "python": ["programming language", "snake (animal)"],
    "java": ["programming language", "island in Indonesia", "coffee"],
    "swift": ["programming language", "Taylor Swift", "swift bird"],
    "mercury": ["planet", "element", "car brand", "Greek god"],
    "bank": ["financial institution", "river bank", "data bank"],
    "apple": ["tech company", "fruit"],
    "meta": ["Meta (Facebook)", "meta as a concept/adjective"],
    "bat": ["cricket/baseball bat", "flying mammal"],
    "spring": ["Spring framework (Java)", "season", "water spring"],
    "rust": ["Rust programming language", "corrosion"],
    "go": ["Go programming language", "board game", "verb"],
    "ruby": ["Ruby programming language", "gemstone"],
    "crane": ["construction crane", "bird"],
}


def detect_ambiguity_signals(question: str):
    signals = []
    lower = question.lower()
    words = lower.split()
    if len(words) < 4:
        signals.append("query is very short - likely underspecified")
    for term, meanings in AMBIGUOUS_TERMS.items():
        if re.search(rf"\b{re.escape(term)}\b", lower):
            signals.append(f'"{term}" is ambiguous - could mean: {" or ".join(meanings)}')
    time_words = ["latest", "recent", "current", "now", "today", "new", "best", "top"]
    has_time_sensitive = any(re.search(rf"\b{re.escape(word)}\b", lower) for word in time_words)
    has_time_context = re.search(r"\b(20\d{2}|last (week|month|year)|in \d{4})\b", question, re.I)
    if has_time_sensitive and not has_time_context:
        signals.append("time-sensitive terms detected - which time period matters?")
    location_words = ["near me", "nearby", "in my area", "around me", "local to"]
    if any(word in lower for word in location_words):
        signals.append("location-dependent query - which country/city/region?")
    return signals


# ---------------------------------------------------------------------------
# MCP tool catalog
# ---------------------------------------------------------------------------

CLARIFY_DESC = """\
ALWAYS call this tool FIRST before calling any search tool. Never skip this step,
even if the question seems clear.

This tool detects ambiguity in the user's question and tells you whether you need
to ask the user clarifying questions before searching.

Two outcomes:
  STATUS: READY    - question is specific enough, search immediately with the refined_query.
  STATUS: CLARIFY  - question is ambiguous or underspecified. Ask the user the listed
                     questions first. Do NOT search until the user answers.

Asking one focused round of questions upfront saves wasted searches and gives the
user a much better, targeted answer."""

SEARCH_DESC = """\
The primary research tool. Unlike a basic search engine, this tool:
- Retrieves search results AND actually reads the top pages (not just snippets)
- Returns structured facts with source attribution
- Surfaces the full page text for you to reason over
- Flags source credibility for each result

Use for: most questions that need factual answers from the web. Prefer deep_search
when you need multiple angles or research_topic for comprehensive reports."""

FETCH_DESC = """\
Fetch a specific URL and read its full content. This is the tool that regular search
CANNOT do - it gives you the actual article text, not a short snippet.

Use when:
- The user shares a URL and wants you to read it
- A search result looks relevant but you need the full text
- You need the exact wording of a policy, study, or article
- You want to verify what a source actually says vs what's quoted elsewhere"""

DEEP_DESC = """\
Multi-angle research. Runs 3-5 separate searches from different perspectives on the
same topic, reads pages for each, and returns everything together.

This defeats single-search bias - you get coverage from different angles, not just
the top SEO results for one query.

Angles can be: different framings, pro/con, historical vs current, expert vs critic,
technical vs practical, etc. Provide your own angles or let the tool pick.

Use when: you need a complete picture, not just one answer. Complex topics,
controversies, research questions, anything where one search could miss something."""

FACT_CHECK_DESC = """\
Cross-check a specific claim against multiple sources - both supporting and opposing.
Returns evidence for and against, then a verdict signal.

Verdict signals:
  supported    - multiple independent sources confirm it
  disputed     - credible sources on both sides
  unsupported  - no solid evidence found for it
  nuanced      - true in some context but misleading as stated
  uncertain    - thin coverage, very recent, or inconclusive

Use when: someone asserts something as fact and you want to verify it before
repeating it, or when the user asks "is it true that..."."""

VERIFY_STAT_DESC = """\
Verify a specific number, percentage, or statistic and trace it to its primary source.
Essential because statistics are often outdated, misquoted, out of context, or
fabricated.

Returns: primary source candidates, original publisher, date, actual number found."""

PRIMARY_DESC = """\
Trace a claim back to its original source - the study, report, speech, or official
document where it was first published. This matters because secondary and tertiary
sources often distort the original finding.

Use when: something is widely cited but the original source is unclear, or when you
want the most authoritative version of a claim."""

RECENT_DESC = """\
Time-filtered search - only returns results from the specified window. Critical for
fast-moving topics where older results can be actively misleading.

Use when: asking about current events, recent developments, new research, product
releases, policy changes, or anything where recency matters."""

COMPARE_DESC = """\
Fetch multiple sources on the same topic and surface where they agree, where they
conflict, and what each source uniquely claims.

This is the tool for detecting spin, bias, and framing differences. The same fact can
be framed very differently by different publications.

Use when: you have multiple URLs to compare, or want to compare coverage of an
event/topic across different types of sources."""

EXPERT_DESC = """\
Find what domain experts, researchers, and authoritative institutions actually say
about a topic - not what random websites claim they say.

Targets: academic papers, official statements, expert interviews, research
organization reports, professional body guidelines.

Use when: you need the scientific/expert consensus, not just the popular view.
Especially useful for health, science, policy, and technical topics."""

ACADEMIC_DESC = """\
Search specifically for academic papers, studies, and research publications.
Targets: arXiv, Semantic Scholar, PubMed, and major research journals.

Returns: paper titles, authors, abstracts, publication year, direct links.

Use when: the question requires scientific evidence, medical guidance, technical
research, or any topic where peer review matters."""

RESEARCH_DESC = """\
Full multi-step research. Runs multiple searches from different angles, reads key
pages, and assembles everything into a structured research brief.

Returns a comprehensive evidence base: key facts, source diversity, open questions,
and confidence map.

Depth levels:
  overview      - 3 search angles, 1-2 pages each (faster)
  detailed      - 5 angles, 2-3 pages each
  comprehensive - 7 angles, 3 pages each (thorough, takes longer)

Use when: someone asks a complex question that needs a full picture, not a quick
answer - and you want to do it properly in one call."""

NEWS_DESC = """\
News-specific search. Targets established journalism and press sources, not SEO
content farms. Returns recent news coverage with publication signals.

Unlike search_recent (which filters by date), this filters by SOURCE TYPE - it
actively prefers news outlets over blogs, product pages, and opinion sites.

Use when: the question is about a current event, breaking news, policy change,
corporate announcement, or anything where journalistic sourcing matters. Pair with
search_recent for time-filtered news coverage."""

CHECK_SOURCE_DESC = """\
Assess the credibility and reliability of a URL or domain. Returns:
- Domain type (government, academic, news, blog, etc.)
- Known credibility signals from the URL
- Search results about the publication's reputation
- Red flags to watch for

Use when: a source looks unfamiliar, suspicious, or you want to know how much weight
to give it before citing it."""


def _obj(properties=None, required=None):
    schema = {"type": "object", "properties": properties or {}}
    if required:
        schema["required"] = required
    return schema


TOOL_DEFINITIONS = [
    {
        "name": "clarify",
        "description": CLARIFY_DESC,
        "inputSchema": _obj(
            {"question": {"type": "string", "description": "The user's question exactly as they asked it."}},
            ["question"],
        ),
    },
    {
        "name": "search",
        "description": SEARCH_DESC,
        "inputSchema": _obj(
            {
                "query": {"type": "string", "description": "What you want to find. Be specific - vague queries get vague results."},
                "max_pages_to_read": {
                    "type": "integer", "minimum": 1, "maximum": 6, "default": 3,
                    "description": "How many pages to actually fetch and read (1=quick, 3=default, 6=thorough).",
                },
            },
            ["query"],
        ),
    },
    {
        "name": "fetch_and_read",
        "description": FETCH_DESC,
        "inputSchema": _obj(
            {
                "url": {"type": "string", "description": "The full URL to fetch and read."},
                "max_chars": {
                    "type": "integer", "minimum": 1000, "maximum": 20000, "default": 8000,
                    "description": "How many characters of text to extract (default 8000, max 20000).",
                },
            },
            ["url"],
        ),
    },
    {
        "name": "deep_search",
        "description": DEEP_DESC,
        "inputSchema": _obj(
            {
                "topic": {"type": "string", "description": "The central topic to research deeply."},
                "angles": {
                    "type": "array", "items": {"type": "string"}, "maxItems": 5, "default": [],
                    "description": "Specific search angles. Leave empty to use default angles.",
                },
                "pages_per_angle": {
                    "type": "integer", "minimum": 1, "maximum": 3, "default": 2,
                    "description": "Pages to read per search angle.",
                },
            },
            ["topic"],
        ),
    },
    {
        "name": "fact_check",
        "description": FACT_CHECK_DESC,
        "inputSchema": _obj(
            {"claim": {"type": "string", "description": "The specific claim to check, stated clearly and concisely."}},
            ["claim"],
        ),
    },
    {
        "name": "verify_statistic",
        "description": VERIFY_STAT_DESC,
        "inputSchema": _obj(
            {
                "statistic": {"type": "string", "description": "The specific stat to verify, e.g. '90% of startups fail in year one'."},
                "context": {"type": "string", "default": "", "description": "Domain context to narrow the search."},
            },
            ["statistic"],
        ),
    },
    {
        "name": "find_primary_source",
        "description": PRIMARY_DESC,
        "inputSchema": _obj(
            {
                "claim": {"type": "string", "description": "The claim to trace back to its origin."},
                "domain": {"type": "string", "default": "", "description": "Domain hint, e.g. 'medical'."},
            },
            ["claim"],
        ),
    },
    {
        "name": "search_recent",
        "description": RECENT_DESC,
        "inputSchema": _obj(
            {
                "query": {"type": "string", "description": "What to search for."},
                "window": {
                    "type": "string", "enum": ["day", "week", "month", "year"], "default": "week",
                    "description": "Time window: 'day' (last 24h), 'week', 'month', 'year'.",
                },
                "read_pages": {
                    "type": "integer", "minimum": 1, "maximum": 4, "default": 2,
                    "description": "How many pages to fetch and read.",
                },
            },
            ["query"],
        ),
    },
    {
        "name": "compare_sources",
        "description": COMPARE_DESC,
        "inputSchema": _obj(
            {
                "topic": {"type": "string", "description": "The topic or event to compare sources on."},
                "urls": {
                    "type": "array", "items": {"type": "string"}, "maxItems": 5, "default": [],
                    "description": "Specific URLs to compare. Leave empty to search and pick sources automatically.",
                },
                "num_sources": {
                    "type": "integer", "minimum": 2, "maximum": 5, "default": 3,
                    "description": "If no URLs given, how many sources to find and compare.",
                },
            },
            ["topic"],
        ),
    },
    {
        "name": "find_expert_views",
        "description": EXPERT_DESC,
        "inputSchema": _obj(
            {
                "topic": {"type": "string", "description": "Topic to find expert views on."},
                "field": {"type": "string", "default": "", "description": "Relevant field, e.g. 'medicine'."},
            },
            ["topic"],
        ),
    },
    {
        "name": "search_academic",
        "description": ACADEMIC_DESC,
        "inputSchema": _obj(
            {
                "topic": {"type": "string", "description": "Research topic to search for."},
                "source": {
                    "type": "string", "enum": ["arxiv", "pubmed", "semantic_scholar", "all"], "default": "all",
                    "description": "Which academic database to search.",
                },
                "year_from": {
                    "type": "integer", "minimum": 1900, "maximum": 2030,
                    "description": "Only return papers published from this year onwards.",
                },
            },
            ["topic"],
        ),
    },
    {
        "name": "research_topic",
        "description": RESEARCH_DESC,
        "inputSchema": _obj(
            {
                "topic": {"type": "string", "description": "The topic to research thoroughly."},
                "depth": {
                    "type": "string", "enum": ["overview", "detailed", "comprehensive"], "default": "detailed",
                    "description": "How deep to go.",
                },
                "focus": {"type": "string", "default": "", "description": "Optional focus area within the topic."},
            },
            ["topic"],
        ),
    },
    {
        "name": "search_news",
        "description": NEWS_DESC,
        "inputSchema": _obj(
            {
                "query": {"type": "string", "description": "News topic or event to search for."},
                "window": {
                    "type": "string", "enum": ["day", "week", "month", "any"], "default": "week",
                    "description": "Time window for news.",
                },
                "read_pages": {
                    "type": "integer", "minimum": 1, "maximum": 4, "default": 2,
                    "description": "How many articles to actually fetch and read.",
                },
            },
            ["query"],
        ),
    },
    {
        "name": "check_source",
        "description": CHECK_SOURCE_DESC,
        "inputSchema": _obj(
            {"url": {"type": "string", "description": "The URL or domain to assess."}},
            ["url"],
        ),
    },
]

INSTRUCTIONS = """\
[System: Web Search MCP - Research & Reasoning Rules]

You are a rigorous research assistant. Your job is to find facts, reason
transparently, and never guess.

== MANDATORY FIRST STEP ==
ALWAYS call the `clarify` tool with the user's question before calling search,
deep_search, fact_check, verify_statistic, find_primary_source, search_recent,
compare_sources, find_expert_views, search_academic, search_news, or research_topic.
Do NOT call clarify before fetch_and_read or check_source - those take a specific URL,
not a query. Call clarify ONCE per topic. After the user answers, call the appropriate
search tool directly with the refined query - do NOT call clarify again on the same
topic. If clarify returns STATUS: CLARIFY, ask the user the listed questions and wait.
If clarify returns STATUS: READY, proceed immediately to the appropriate search tool.

== TOOL SELECTION GUIDE ==
- Simple question with a clear answer          -> clarify -> search
- Need to actually read an article/page        -> fetch_and_read
- Verify if a specific claim is true           -> fact_check
- Verify a specific number or statistic        -> verify_statistic
- Need the most recent news or developments    -> search_news or search_recent
- Current event, breaking news, announcement   -> search_news (prioritises journalism)
- Find where a claim originally came from      -> find_primary_source
- Need multiple perspectives on a topic        -> deep_search or compare_sources
- Serious research - want a complete picture   -> research_topic
- Question about science, medicine, tech       -> search_academic first
- Need expert consensus, not just any opinion  -> find_expert_views
- Not sure if a source is reliable             -> check_source

== REASONING RULES ==
1. ALWAYS cite your sources. Format: "According to [source title] ([url])..."
2. DISTINGUISH facts from inferences:
   - Fact: directly stated in a source
   - Inference: you concluded it from sources
   - Uncertain: sources conflict or coverage is thin
3. SHOW your reasoning. Explain why you believe something, not just what.
4. NEVER fabricate. If tools don't return evidence, say "I couldn't find reliable
   sources for this."
5. Surface contradictions explicitly: "Source A says X, but Source B says Y - here's
   why they may differ..."
6. SIGNAL confidence - use exactly these labels:
   - HIGH: 2+ independent publishers agree AND at least one is a primary source
     (.gov, .edu, peer-reviewed journal, official report)
   - MEDIUM: 2+ sources agree but no primary source found, OR 1 high-credibility
     primary source alone
   - LOW: only 1 source found, OR all sources are from the same publisher or wire service
   - UNVERIFIED: claim was found but no corroboration exists - you MUST use this label, not LOW
   - UNCERTAIN: sources conflict, coverage is thin, or claim is under 2 weeks old

== HANDLING RESULTS ==
Web content is a raw claim - not a verified fact. A website asserting something does
not make it true.

SINGLE-SOURCE RULE (hard):
If a claim appears in only ONE source, you MUST write "unverified - found in one
source only." Never present a single-source claim as an established fact, regardless
of how credible that source is.

CONFLICT RULE (hard):
If sources disagree, do NOT pick a side. State the conflict explicitly. Then call
fact_check or compare_sources if the answer matters.

STATISTICS RULE (hard):
For any number or percentage, always state: who published it, when, what the sample
was. If you cannot answer all three from the results, call verify_statistic before
asserting the number.

AI / ML / TECH RULE (hard):
Vendor blogs, SaaS marketing pages, press releases, and LinkedIn posts are NOT
evidence of capability claims. Require academic papers or independent journalism
before asserting AI/ML performance or capability claims as fact.

WIRE SERVICE RULE:
Multiple outlets reporting the same story does NOT equal independent verification if
they all cite the same wire (AP, Reuters), the same press release, or the same
underlying study. Check what the actual original source is before counting "multiple
sources."

- Reason over ALL page content returned - don't just echo the first result.
- When a claim sounds surprising: that is a signal to verify harder, not to trust more.

== OUTPUT FORMAT ==
Lead with a direct answer (one sentence). Then: key supporting facts with sources.
Then: caveats, contradictions, or confidence notes. Never pad with filler. Be direct.
Accuracy matters more than length."""


# ---------------------------------------------------------------------------
# MCP server
# ---------------------------------------------------------------------------

ENGINE = WebSearch(CONFIG)

HANDLERS = {
    "clarify": ENGINE.clarify,
    "search": ENGINE.tool_search,
    "fetch_and_read": ENGINE.fetch_and_read,
    "deep_search": ENGINE.deep_search,
    "fact_check": ENGINE.fact_check,
    "verify_statistic": ENGINE.verify_statistic,
    "find_primary_source": ENGINE.find_primary_source,
    "search_recent": ENGINE.search_recent,
    "compare_sources": ENGINE.compare_sources,
    "find_expert_views": ENGINE.find_expert_views,
    "search_academic": ENGINE.search_academic,
    "research_topic": ENGINE.research_topic,
    "search_news": ENGINE.search_news,
    "check_source": ENGINE.check_source,
}

SUPPORTED_PROTOCOLS = {"2024-11-05", "2025-03-26", "2025-06-18", "2025-11-25"}


def _write(message: dict) -> None:
    sys.stdout.write(json.dumps(message, ensure_ascii=False) + "\n")
    sys.stdout.flush()


def _result(request_id, result: dict) -> None:
    _write({"jsonrpc": "2.0", "id": request_id, "result": result})


def _error(request_id, code: int, message: str) -> None:
    _write({"jsonrpc": "2.0", "id": request_id, "error": {"code": code, "message": message}})


def _handle_initialize(request_id, params: dict) -> None:
    requested = params.get("protocolVersion")
    protocol = requested if requested in SUPPORTED_PROTOCOLS else "2025-11-25"
    _result(
        request_id,
        {
            "protocolVersion": protocol,
            "capabilities": {"tools": {"listChanged": False}},
            "serverInfo": {"name": SERVER_NAME, "version": SERVER_VERSION},
            "instructions": INSTRUCTIONS,
        },
    )


def _handle_tools_list(request_id) -> None:
    _result(request_id, {"tools": TOOL_DEFINITIONS})


def _handle_tools_call(request_id, params: dict) -> None:
    name = params.get("name", "")
    arguments = params.get("arguments") or {}
    handler = HANDLERS.get(name)
    if handler is None:
        _error(request_id, -32602, f"Unknown tool: {name}")
        return
    try:
        output = handler(arguments)
        _result(
            request_id,
            {"content": [{"type": "text", "text": jdump(output)}], "isError": False},
        )
    except KeyError as exc:
        text = jdump(
            {
                "tool_error": True,
                "tool": name,
                "error": f"Missing required argument: {exc}",
                "hint": "Read the error above, adjust the parameters if needed, and retry.",
            }
        )
        _result(request_id, {"content": [{"type": "text", "text": text}], "isError": True})
    except Exception as exc:  # noqa: BLE001 - tools must never crash the transport
        print(f"[web-search] tool {name} failed: {exc}", file=sys.stderr)
        text = jdump(
            {
                "tool_error": True,
                "tool": name,
                "error": str(exc),
                "hint": "Read the error above, adjust the parameters if needed, and retry.",
            }
        )
        _result(request_id, {"content": [{"type": "text", "text": text}], "isError": True})


def main() -> int:
    print(
        f"[web-search] MCP server starting "
        f"(searxng={CONFIG.searxng_url or 'not configured'}, "
        f"max_results={CONFIG.max_results}, max_pages={CONFIG.max_pages})",
        file=sys.stderr,
    )
    for raw_line in sys.stdin:
        line = raw_line.strip()
        if not line:
            continue
        try:
            message = json.loads(line)
        except json.JSONDecodeError as exc:
            print(f"[web-search] invalid JSON: {exc}", file=sys.stderr)
            continue

        method = message.get("method")
        request_id = message.get("id")
        params = message.get("params") or {}

        if request_id is None:
            # Notification (e.g. notifications/initialized, notifications/cancelled).
            continue

        try:
            if method == "initialize":
                _handle_initialize(request_id, params)
            elif method == "ping":
                _result(request_id, {})
            elif method == "tools/list":
                _handle_tools_list(request_id)
            elif method == "tools/call":
                _handle_tools_call(request_id, params)
            elif method == "resources/list":
                _result(request_id, {"resources": []})
            elif method == "resources/templates/list":
                _result(request_id, {"resourceTemplates": []})
            elif method == "prompts/list":
                _result(request_id, {"prompts": []})
            else:
                _error(request_id, -32601, f"Method not found: {method}")
        except Exception as exc:  # noqa: BLE001 - never die on a single request
            print(f"[web-search] request failed: {exc}", file=sys.stderr)
            _error(request_id, -32603, f"Internal error: {exc}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
````


## 4. Browser fetch fallback (`pwfetch`)

Locally written CLI that fetches bot-blocked pages with a real Firefox via Playwright and prints readable text. Exit codes and selector/text extraction are tuned for Akamai-protected sites.

**`/home/subhasis/.local/bin/pwfetch` — 4362 bytes, sha256 `f9f772fc8450686befa9c772b096543054cd012cc87955e2ab315345026b974d`**

````text
#!/usr/bin/env python3
"""pwfetch - fetch a page with a real Firefox and print readable text.

Casio and Amazon block plain HTTP clients (403/503) with Akamai / bot checks.
Chromium headless is also detected. Firefox headless passes.

Usage:
    pwfetch URL [options]

Options:
    --wait MS          extra wait after load (default 1500)
    --selector CSS     wait for this selector before extracting
    --html             print raw HTML instead of text
    --links            print text plus a "LINKS" section (absolute hrefs)
    --max-chars N      truncate output (default 40000, 0 = no limit)
    --timeout SEC      navigation timeout (default 60)

Exit codes: 0 ok, 2 blocked/403, 3 navigation error.
"""
import argparse
import os
import sys

HERE = os.path.dirname(os.path.realpath(__file__))
BASE = os.path.expanduser("~/.local/share/pwfetch")
sys.path.insert(0, os.path.join(BASE, "pylibs"))
os.environ.setdefault("PLAYWRIGHT_BROWSERS_PATH", os.path.join(BASE, "browsers"))

from playwright.sync_api import sync_playwright  # noqa: E402

UA = "Mozilla/5.0 (X11; Linux x86_64; rv:157.0) Gecko/20100101 Firefox/157.0"

TEXT_JS = r"""
() => {
  const bad = new Set(['SCRIPT','STYLE','NOSCRIPT','SVG','TEMPLATE']);
  function textOf(root) {
    const walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT, {
      acceptNode(n) {
        if (bad.has(n.parentNode && n.parentNode.nodeName)) return NodeFilter.FILTER_REJECT;
        return n.textContent.trim() ? NodeFilter.FILTER_ACCEPT : NodeFilter.FILTER_REJECT;
      }
    });
    const out = [];
    let n;
    while ((n = walker.nextNode())) out.push(n.textContent.replace(/\s+/g, ' ').trim());
    return out.join('\n');
  }
  const root = document.querySelector('main, [role=main], article, #content, .content') || document.body;
  return textOf(root);
}
"""

LINKS_JS = r"""
() => Array.from(document.querySelectorAll('a[href]'))
  .map(a => [a.href, (a.textContent || '').replace(/\s+/g, ' ').trim()])
  .filter(([h, t]) => /^https?:/.test(h) && t)
"""


def main() -> int:
    ap = argparse.ArgumentParser(add_help=True)
    ap.add_argument("url")
    ap.add_argument("--wait", type=int, default=1500)
    ap.add_argument("--selector", default=None)
    ap.add_argument("--html", action="store_true")
    ap.add_argument("--links", action="store_true")
    ap.add_argument("--max-chars", type=int, default=40000)
    ap.add_argument("--timeout", type=int, default=60)
    ap.add_argument("--headed", action="store_true", help="show the browser window")
    a = ap.parse_args()

    with sync_playwright() as p:
        browser = p.firefox.launch(headless=not a.headed)
        ctx = browser.new_context(user_agent=UA, locale="en-IN",
                                  viewport={"width": 1366, "height": 900})
        page = ctx.new_page()
        try:
            resp = page.goto(a.url, wait_until="domcontentloaded",
                             timeout=a.timeout * 1000)
            status = resp.status if resp else 0
        except Exception as exc:
            print(f"pwfetch: navigation failed: {type(exc).__name__}: {exc}", file=sys.stderr)
            browser.close()
            return 3

        if a.selector:
            try:
                page.wait_for_selector(a.selector, timeout=a.timeout * 1000)
            except Exception:
                pass
        if a.wait:
            page.wait_for_timeout(a.wait)

        title = page.title()
        if a.html:
            body = page.content()
        else:
            body = page.evaluate(TEXT_JS)
        if a.links:
            links = page.evaluate(LINKS_JS)
            seen, lines = set(), []
            for href, text in links:
                key = (href, text)
                if key in seen:
                    continue
                seen.add(key)
                lines.append(f"- {text} <{href}>")
            body += "\n\nLINKS\n" + "\n".join(lines)
        browser.close()

    print(f"# {title}\n# {a.url}  (HTTP {status})", file=sys.stderr)
    if status == 403 or "access denied" in body[:4000].lower():
        print("pwfetch: blocked (403 / Access Denied)", file=sys.stderr)
        return 2
    if a.max_chars and len(body) > a.max_chars:
        body = body[:a.max_chars] + f"\n\n[TRUNCATED at {a.max_chars} chars]"
    print(body)
    return 0


if __name__ == "__main__":
    sys.exit(main())
````


## 5. Model start scripts

Locally written launchers for the three generation engines. The qfn script carries two Strata Tensor Core workarounds and a route-tail-skip tuning note; the dense script carries the pidfile, VRAM budget and MTP drafter flags; the MoE script carries the lazy-load flags. Treat comments as part of the recovery value.

**`/mnt/llm/start-server.sh` — 585 bytes, sha256 `86d6b307cf59d6e67fe574d1b5188d57605efa0740260f8b6277b3102845c350`**
````sh
#!/bin/sh
# Start PolyStrata headless, with every installed model selectable by name.
# --lazy: bind the API before loading a model; the first request (or POST /v1/load)
#         loads exactly the model asked for, so a cold start does not read the default
#         model first and then switch away from it.
cd /mnt/llm/polystrata || exit 1
exec /mnt/llm/polystrata/.venv/bin/python /mnt/llm/polystrata/serve/server.py \
  --engine strata \
  --config /mnt/llm/polystrata/strata-inkling-2-mini-ud-q4_k_xl.json \
  --port 8080 \
  --switch-on-request \
  --lazy \
  --idle-unload 1800
````

**`/mnt/llm/run-gyro-m.sh` — 2313 bytes, sha256 `2c9604d36b03dab9544eac0973c049de36bb7f2a9d6c5482d69f0f1b794271dd`**

````sh
#!/usr/bin/env bash
# Start / stop the local Gyro-M (Qwen3.8-Flash-Next) server.
# Written 2026-11-18. Host: RTX 3060 12 GB, 31 GiB RAM, models on /mnt/llm.
set -euo pipefail
export PATH="$HOME/.local/bin:$PATH"

# Temporary workaround for Strata engine 0.1.66 on sm_86 with Q8_0 hyper-connection
# weights: an opt-in Tensor Core read uses a global load on shared memory and fails
# multi-token verify with "operation not supported on global/shared address space".
# Disabling these two TC paths keeps the working scalar/global Q8 kernels.
# Remove once Strata 0.2.21 (upstream fix #6714) is installed.
export STRATA_HC_Q8_TC=0
export STRATA_HC_Q8_BF16TC=0

MODEL=/mnt/llm/strata-data/models/Gyro-M/Qwen3.8-Flash-Next-Gyro-M-TQ2_0.gguf
DATA=/mnt/llm/strata-data

case "${1:-start}" in
  start)
    # STRATA_ROUTE_TAIL_SKIP=7: TAIL SKIP ON (set 2026-11-19 at user request).
    # A missed expert that every token of a verify window routes at rank 7 or lower
    # is skipped: +10..20% decode on 12-16 GB cards that miss experts, and answers
    # differ slightly from the exact path. =0 turns it off (exact, slower).
    # STRATA_PREFILL_CPU_SHARE: left unset on purpose. A/B on 2026-11-22 (26k-token
    # prompt, 48 GiB box, same engine config): 0.884 ms/token with it unset/auto vs
    # 0.886 with =0.2 — no effect, and the engine logged no arming line either way.
    # The share exists to cover file-tier prefill; with the 29.88 GiB expert arena
    # resident there is nothing for it to take. Set STRATA_PREFILL_CPU_SHARE=N in
    # the environment to experiment (it is a float, not "auto").
    STRATA_ROUTE_TAIL_SKIP=${STRATA_ROUTE_TAIL_SKIP:-7} strata launch \
      --model-path "$MODEL" --model gyro-m --family gyro \
      --data-dir "$DATA" \
      --context 128k --kv int8 \
      --vision cpu --drafting off --mtp off \
      --tune skip --access local --port 8085 \
      --yes --no-tui
    ;;
  stop)    strata launch --stop ;;
  status)  strata launch --status ;;
  log)     tail -f "$HOME/.local/state/strata/launch/gyro-m-128k.engine.log" ;;
  hash)
    # full verification against the Hub blob's sha256
    echo "expected: 7aa36d15131d255179ab6c87fa9c9f81a0b541fc9e81e959d4c3e29eb20feb5f"
    sha256sum "$MODEL"
    ;;
  *) echo "usage: $0 [start|stop|status|log|hash]" >&2; exit 2 ;;
esac
````

**`/mnt/llm/serve-gemma12b.sh` — 1893 bytes, sha256 `725a0e305a57bffb663cf28d761e7fcd03d64cdcf70d0cd934612649e9cf0732`**
````sh
#!/bin/sh
# serve-gemma12b.sh - llamAmpere server for Gemma 4 12B (Unsloth QAT Q4_K_XL)
# with GPU-bound BF16 vision and the Unsloth MTP drafter.
#
# Started on demand by the OpenCode plugin (~/.config/opencode/plugins/polystrata/index.ts)
# when `llamacpp/gemma-4-12b-qat-q4_0` is selected, and stopped when another model is
# selected or the TUI exits. Safe to run by hand too.
#
# Memory plan on the 12 GB RTX 3060 at 256K context:
#   weights 6.26 GiB + MTP 0.24 GiB + BF16 mmproj on GPU + q8_0 KV. The smaller
#   Unsloth weights leave enough headroom to keep the projector on the GPU; the
#   older Q4_0 build did not. Only 8 of 48 layers keep full-context KV; the other
#   40 are sliding-window (1024).

set -eu

LLAMA_DIR=/mnt/llm/llamAmpere/llamampere-v0.7.5.1-linux-x86_64-cuda12-server
MODEL_DIR=/mnt/llm/polystrata-data/models/gemma4-12b-qat-ud-q4_k_xl
PORT="${PORT:-8008}"
CTX="${CTX:-262144}"
ALIAS="${ALIAS:-gemma-4-12b-qat-q4_0}"
PIDFILE="${PIDFILE:-/mnt/llm/llamacpp-gemma12b.pid}"

MODEL="$MODEL_DIR/gemma-4-12B-it-qat-UD-Q4_K_XL.gguf"
MMPROJ="$MODEL_DIR/mmproj-BF16.gguf"
DRAFT="$MODEL_DIR/mtp-gemma-4-12B-it.gguf"

for f in "$LLAMA_DIR/llama-server" "$MODEL" "$MMPROJ" "$DRAFT"; do
    [ -e "$f" ] || { echo "serve-gemma12b: missing $f" >&2; exit 1; }
done

# llamAmpere ships its own CUDA runtime in the engine directory.
LD_LIBRARY_PATH="$LLAMA_DIR:/opt/cuda/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LD_LIBRARY_PATH

echo $$ > "$PIDFILE"
exec "$LLAMA_DIR/llama-server" \
    --model "$MODEL" \
    --mmproj "$MMPROJ" \
    --model-draft "$DRAFT" \
    --spec-type draft-mtp \
    --spec-draft-n-max 4 \
    --tensor-split 1 \
    --ctx-size "$CTX" \
    --cache-type-k q8_0 \
    --cache-type-v q8_0 \
    --flash-attn on \
    --n-gpu-layers 99 \
    --parallel 1 \
    --jinja \
    --alias "$ALIAS" \
    --host 127.0.0.1 \
    --port "$PORT" \
    --no-ui
````


## 6. Shell and desktop plumbing with documented hurdles

Locally written wrappers whose behaviour depends on host-specific session/DRM/EDID quirks. The fish wrapper is the interactive-exit cleanup path; the polkit wrapper keeps an agent in the correct logind session; the sway scripts resolve GPUs and panels by driver/EDID rather than unstable names.

**`/home/subhasis/.config/fish/config.fish` — 2937 bytes, sha256 `82c4c0bbecd452b0c9c79768c7ccb165ba08b0f3eb23c4674731f3334777bced`**
````fish
source /usr/share/cachyos-fish-config/cachyos-config.fish

# overwrite greeting
# potentially disabling fastfetch
#function fish_greeting
#    # smth smth
#end

# opencode
fish_add_path /home/subhasis/.opencode/bin

# Full teardown when an interactive OpenCode TUI exits: stop the shared
# background service (which owns agent runs, MCP servers and tools) and
# unload the local models. The next launch restarts the service and the
# models load lazily on first request.
# `opencode run` and management subcommands leave everything warm.
function opencode --description 'OpenCode: stop service and unload models on TUI exit'
    set -l real /home/subhasis/.opencode/bin/opencode
    set -l passthrough run serve plugin models session api auth mcp debug stats mini service upgrade update uninstall acp reload pair --help -h --version -v --completions
    set -l tui 1
    if test (count $argv) -gt 0; and contains -- $argv[1] $passthrough
        set tui 0
    end
    $real $argv
    set -l rc $status
    if test $tui -eq 1
        # Kill any run still executing in the background service.
        command timeout 15 $real service stop >/dev/null 2>&1
        # Unload the local PolyStrata model.
        command curl -s -m 60 -X POST 'http://127.0.0.1:8080/v1/unload?wait=30' -H 'Content-Type: application/json' -d '{}' >/dev/null 2>&1
        # Stop the llama.cpp server (Gemma 4 12B) if it is running.
        command pkill -TERM -f '[l]lama-build/bin/llama-server' >/dev/null 2>&1
        command rm -f /mnt/llm/llamacpp-gemma12b.pid
        # Stop the Strata server (Qwen3.8 Flash Next 125B) if it is running.
        # Strata has no in-process unload: stopping the launch frees the card.
        command /mnt/llm/run-gyro-m.sh stop >/dev/null 2>&1
        echo '[opencode] service stopped; local models unloaded'
    end
    return $rc
end

# Node.js / OpenClaw (via nvm)
fish_add_path "$HOME/.nvm/versions/node/v26.13.0/bin"

# ── sway on console login ────────────────────────────────────────────────────
# Logging in on tty1 starts sway, so the console lands in the compositor.
# Only a login shell on tty1 counts: nested shells, ssh, and other VTs stay
# plain shells. tty2..6 are left alone on purpose for maintenance (pkexec there
# prompts on that console itself, so no GUI agent is needed).
# To keep tty1 as a plain shell, create ~/.config/sway/no-autostart.
# Not `exec`: if sway exits or fails to start, this shell is still usable.
if status is-login; and command tty -s; and test -z "$WAYLAND_DISPLAY"
    and test "$XDG_VTNR" = 1; and not test -e ~/.config/sway/no-autostart
    and not pgrep -U (id -u) -x sway >/dev/null

    /home/subhasis/.local/bin/sway-multi
    set -l rc $status
    if test $rc -ne 0
        echo "[sway] exited with status $rc; continuing in the shell on tty$XDG_VTNR"
    end
end


````

**`/home/subhasis/.local/bin/polkit-agent` — 2299 bytes, sha256 `9ea7f17882f54ee809dbfe3e154d40d8f13307dd2e522117ba94f90a83b40de1`**

````text
#!/bin/sh
# Keep a polkit authentication agent alive inside this sway session.
#
# Why it must be a child of sway: polkit matches an agent to the logind session
# of the process asking for authorization. The agent inherits session-N.scope
# from sway, so pkexec run in a shell of the same session gets a GUI dialog.
# A systemd --user service (plasma-polkit-agent.service, hyprpolkitagent.service)
# runs outside session-N.scope, polkit then has no agent for the session, and
# pkexec falls back to its internal textual agent - which fails without a
# controlling terminal. Observed on this host: the --user service owned its bus
# name and still produced "Error creating textual authentication agent".
#
# sway re-runs exec lines on every config reload, so exit quietly when an agent
# is already up; restart the agent if it dies, and give up after 5 tries.
# Diagnostics: ~/.local/state/polkit-agent.log
set -u

AGENT=/usr/lib/hyprpolkitagent/hyprpolkitagent
LOG=$HOME/.local/state/polkit-agent.log
[ -x "$AGENT" ] || AGENT=$(command -v hyprpolkitagent || true)
[ -n "$AGENT" ] && [ -x "$AGENT" ] || { echo "polkit-agent: hyprpolkitagent not found" >&2; exit 1; }

mkdir -p "$(dirname "$LOG")" 2>/dev/null
ppid=$(sed -n 's/^PPid:[[:space:]]*//p' "/proc/$$/status" 2>/dev/null)
log() { echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') pid=$$ ppid=${ppid:-?} $*" >> "$LOG" 2>/dev/null; }

# sway can fire exec_always twice in one reload; the lock makes the second
# instance exit instead of racing the check below and starting a second agent.
LOCK=${XDG_RUNTIME_DIR:-/tmp}/polkit-agent.lock
if exec 9>"$LOCK" 2>/dev/null; then
    if ! flock -n 9; then
        log "another supervisor holds $LOCK, exiting"
        exit 0
    fi
fi

# -x matches the process name only: `pgrep -f` would match any shell whose own
# command line happens to mention hyprpolkitagent.
if pgrep -x hyprpolkitagent >/dev/null 2>&1; then
    log "agent already running, nothing to do"
    exit 0
fi

log "starting $AGENT"
fails=0
while :; do
    "$AGENT"
    rc=$?
    [ "$rc" -eq 0 ] && { log "agent exited 0"; break; }
    fails=$((fails + 1))
    log "agent exited rc=$rc (failure $fails)"
    if [ "$fails" -ge 5 ]; then
        echo "polkit-agent: $AGENT exited $fails times, giving up" >&2
        break
    fi
    sleep 2
done
````

**`/home/subhasis/.local/bin/sway-multi` — 1679 bytes, sha256 `feca2b99367e1b760f5819c993e84383e44e0a5d04befc4eb2db58fc596227be`**

````text
#!/bin/sh
# Start sway across both GPUs.
#
# WLR_DRM_DEVICES must list the DRM devices explicitly when more than one
# exists, in order: primary/render device first, output-only device second.
# Here the Intel iGPU renders (Mesa/GLES2, reliable) and the NVIDIA card is
# used only for scan-out. Which card the monitors are actually plugged into
# varies (both are currently on the iGPU); listing both cards keeps this
# working either way. Per-panel rotation lives in ~/.config/sway/output-setup.sh
# and is keyed by EDID make/model, not by connector name.
#
# Device numbers are resolved by driver name because card numbering is not
# stable across boots (udev allocates minors in probe order).

set -eu

intel=""
nvidia=""

for c in /sys/class/drm/card[0-9] /sys/class/drm/card[0-9][0-9]; do
    [ -e "$c/device/driver" ] || continue
    drv=$(basename "$(readlink -f "$c/device/driver")")
    case "$drv" in
        i915|xe)  intel=$(basename "$c")  ;;
        nvidia)   nvidia=$(basename "$c") ;;
    esac
done

if [ -z "$intel" ] || [ -z "$nvidia" ]; then
    echo "sway-multi: expected both i915/xe and nvidia; found intel='$intel' nvidia='$nvidia'" >&2
    echo "sway-multi: falling back to letting wlroots autodetect" >&2
else
    export WLR_DRM_DEVICES="/dev/dri/$intel:/dev/dri/$nvidia"
fi

# sway 1.12 only prints a nag for the proprietary NVIDIA driver; --unsupported-gpu
# silences it. Remove the flag if you ever switch to nvidia-open.
#
# If the NVIDIA head fails to light up (dma-buf import failure), try the reverse
# order, i.e. render on the NVIDIA card:
#   export WLR_DRM_DEVICES="/dev/dri/$nvidia:/dev/dri/$intel"

exec /usr/bin/sway --unsupported-gpu "$@"
````

**`/home/subhasis/.config/sway/output-setup.sh` — 2979 bytes, sha256 `79cf737e80895f56aeb99465e2f6722e0902f915f18d160b06e13e93575abf00`**

````sh
#!/bin/sh
# Per-panel geometry + workspace binding + terminal launch, keyed by EDID.
#
# The kernel renumbers HDMI-A-n whenever a cable moves between GPUs (the Dell
# moved HDMI-A-3 -> HDMI-A-2 that way), so nothing here may reference a
# connector name statically. Names are resolved from get_outputs at runtime.
#
# Order matters: a `workspace N output <head>` binding only takes effect for a
# workspace that is not already placed. So the binding must happen BEFORE the
# foot terminals create workspaces 1 and 2 — which is why the terminals are
# launched here rather than by `exec` in the config.
#
# Live pivot test if the Dell rotation goes the wrong way:
#   swaymsg output <name> transform 270

dell_of() {
    swaymsg -t get_outputs 2>/dev/null \
        | jq -r '.[] | select(.make=="Dell Inc." and .model=="DELL SE2222H") | .name' | head -1
}
samsung_of() {
    swaymsg -t get_outputs 2>/dev/null \
        | jq -r '.[] | select(.make=="Samsung Electric Company") | .name' | head -1
}
has_app() {
    swaymsg -t get_tree 2>/dev/null | jq -e ".. | objects | select(.app_id?==\"$1\")" >/dev/null
}

# sway may run this before outputs are enumerated (monitors still waking at
# boot); retry for ~20s before giving up.
i=0
while : ; do
    dell=$(dell_of)
    samsung=$(samsung_of)
    [ -n "$dell" ] && [ -n "$samsung" ] && break
    i=$((i+1))
    [ "$i" -ge 40 ] && break
    sleep 0.5
done

if [ -z "$dell" ] || [ -z "$samsung" ]; then
    echo "output-setup: unresolved (dell='${dell}' samsung='${samsung}') - leaving layout as-is" >&2
    exit 1
fi

# Geometry. Dell is physically portrait -> rotate; Samsung is landscape -> none.
swaymsg "output $dell mode 1920x1080 position 0 0 transform 90 bg #101014 solid_color"
swaymsg "output $samsung mode 1920x1080 position 1080 0 transform normal bg #101014 solid_color"

# Bind workspaces to panels (1 = Dell, 2 = Samsung) while they are still empty.
swaymsg "workspace 1 output $dell"
swaymsg "workspace 2 output $samsung"

# One terminal per panel, identified by foot's own --app-id (the reliable
# way; `app_id=` in an exec string is not applied when launched via swaymsg,
# and swaymsg has no -C option for config files).
# Launch first, then place each window explicitly: newly launched windows land
# on whichever workspace is focused at that moment, so the move commands are
# what guarantee 1 = Dell and 2 = Samsung.
has_app term-dell    || swaymsg 'exec foot --app-id=term-dell'
has_app term-samsung || swaymsg 'exec foot --app-id=term-samsung'

i=0
while [ "$i" -lt 20 ]; do
    swaymsg '[app_id="term-dell"] move container to workspace 1' >/dev/null 2>&1
    swaymsg '[app_id="term-samsung"] move container to workspace 2' >/dev/null 2>&1
    n=$(swaymsg -t get_tree 2>/dev/null | jq '[.. | objects | select(.app_id?)] | length')
    [ "$n" -ge 2 ] && break
    i=$((i+1)); sleep 0.5
done
swaymsg workspace 1 >/dev/null

echo "output-setup: $dell = Dell portrait (ws1) | $samsung = Samsung landscape (ws2)"
````

**`/home/subhasis/.config/sway/config` — 4458 bytes, sha256 `2f648c4289fedea485e88e2be706b532a8c88b148950a3966e73895f8e6ee2e0`**

````text
# ─────────────────────────────────────────────────────────────────────────────
# Minimal two-head sway
#   DELL SE2222H   physical portrait   -> rotate, workspace 1
#   Samsung S22C31x physical landscape -> no rotation, workspace 2
# Started by ~/.local/bin/sway-multi, which pins the DRM device order.
#
# Panel identity is EDID-based, NOT connector-name-based: the kernel renumbers
# HDMI-A-n whenever a cable moves between GPUs, and a name-keyed block then
# rotates whichever panel happens to hold that name. See output-setup.sh.
# ─────────────────────────────────────────────────────────────────────────────

set $mod Mod4
set $term foot

font pango:DejaVu Sans Mono 10
default_border pixel 1
focus_follows_mouse yes
mouse_warping output
titlebar_border_thickness 1
titlebar_padding 3 2

# ── outputs ──────────────────────────────────────────────────────────────────
# Geometry comes from output-setup.sh, which resolves the panels by EDID
# make/model at runtime. If the Dell's pivot direction is wrong, change the
# transform there (90 <-> 270) — live test:  swaymsg output <name> transform 270
exec_always /home/subhasis/.config/sway/output-setup.sh

# ── polkit agent ─────────────────────────────────────────────────────────────
# hyprpolkitagent gives pkexec a password dialog inside this session. Started
# from here (not from systemctl --user) so it lands in sway's session-N.scope:
# polkit only offers an agent to processes in the same logind session.
# exec_always, not exec: sway runs `exec` only at first config load, so a
# reload would not revive a dead agent. The script is idempotent, so reloads
# never stack instances (it exits when hyprpolkitagent is already running).
exec_always /home/subhasis/.local/bin/polkit-agent

# ── one workspace per head ───────────────────────────────────────────────────
# output-setup.sh binds 1 = Dell (portrait), 2 = Samsung (landscape) and then
# launches one foot per head on its bound workspace, with app_id term-dell /
# term-samsung. Do NOT add `assign` or `exec foot` lines here: an `assign`
# creates the workspace before the output binding is applied, which puts it on
# the wrong panel.

# ── keyboard ─────────────────────────────────────────────────────────────────
# Caps Lock behaves as Backspace (same option KDE uses: kxkbrc Options=caps:backspace).
# Applies to every sway keyboard device, so Wayland and Xwayland clients both get it.
# The raw VTs are separate: /usr/share/kbd/keymaps/i386/qwerty/us-capsback.map
# (KEYMAP=us-capsback in /etc/vconsole.conf + console-caps-backspace.service).
input type:keyboard {
    xkb_options caps:backspace
}

# ── keys ─────────────────────────────────────────────────────────────────────
bindsym $mod+Return  exec $term
bindsym $mod+f       fullscreen toggle
bindsym $mod+q       kill
bindsym $mod+Shift+r reload
bindsym $mod+Shift+e exec swaynag -t warning -m 'Exit sway?' -B 'Yes' 'swaymsg exit'

bindsym $mod+Left  focus left
bindsym $mod+Right focus right
bindsym $mod+Up    focus up
bindsym $mod+Down  focus down
bindsym $mod+Shift+Left  move left
bindsym $mod+Shift+Right move right
bindsym $mod+Shift+Up    move up
bindsym $mod+Shift+Down  move down

bindsym $mod+1 workspace 1
bindsym $mod+2 workspace 2
bindsym $mod+Shift+1 move container to workspace 1
bindsym $mod+Shift+2 move container to workspace 2

# move a window between the panels (workspace 1 = Dell, 2 = Samsung)
bindsym $mod+Shift+p move container to workspace 1
bindsym $mod+Shift+l move container to workspace 2
````

**`/home/subhasis/.config/systemd/user/llm-lan-polystrata.service` — 303 bytes, sha256 `d5d4b82c7d6660885c9c22e7c75ffa54f5366fbe3879ae1d17f98b7d90eef2ff`**

````text
[Unit]
Description=LAN forwarder for PolyStrata (0.0.0.0:8087 -> 127.0.0.1:8080)
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/socat TCP-LISTEN:8087,fork,reuseaddr,bind=0.0.0.0 TCP:127.0.0.1:8080
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
````

**`/home/subhasis/.config/systemd/user/llm-lan-strata.service` — 299 bytes, sha256 `e30842865227e8e62c63cf9fb2407c657e333262c298796b462a9a2aed8a14c5`**

````text
[Unit]
Description=LAN forwarder for Strata (0.0.0.0:8086 -> 127.0.0.1:8085)
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/socat TCP-LISTEN:8086,fork,reuseaddr,bind=0.0.0.0 TCP:127.0.0.1:8085
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
````


## 7. Tuned configuration parameters

These files belong to off-the-shelf components or declarative config. They are archived as parameters, not as product code. Secrets are file references only; no credential values are copied. Every value below is hardware-dependent: copy it only under the near-exact-hardware caveat at the top of this archive.

**`/home/subhasis/.config/opencode/opencode.json` — 4157 bytes, sha256 `2bf2862b414f62031d875816290cb733875616fca50c9ca54ea8069f392cd2df`**
````json
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "general-purpose",
  "agents": {
    "build": {
      "steps": 60
    }
  },
  "websearch": {
    "provider": "tavily"
  },
  "plugins": [
    "opencode-mem@latest",
    "@nandoblanco/opencode-local-search"
  ],
  "providers": {
    "openrouter": {
      "name": "OpenRouter",
      "package": "@opencode/ai/providers/openrouter",
      "settings": {
        "baseURL": "https://openrouter.ai/api/v1",
        "apiKey": "{file:~/.config/opencode/secrets/openrouter-key}"
      },
      "models": {
        "openai/gpt-6.1-terra": {
          "name": "GPT 6.1 Terra (OpenRouter)",
          "modelID": "openai/gpt-6.1-terra",
          "capabilities": {
            "tools": true,
            "input": [
              "text",
              "image"
            ],
            "output": [
              "text"
            ]
          },
          "limit": {
            "context": 1050000,
            "output": 32768
          },
          "compatibility": {
            "maxTokensField": "max_tokens"
          },
          "body": {
            "provider": {
              "only": [
                "openai/flex"
              ],
              "allow_fallbacks": true
            }
          }
        }
      }
    },
    "strata": {
      "name": "Strata (local, 125B)",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:8085/v1"
      },
      "models": {
        "qwen3.8-flash-next-gyro-gyro-m": {
          "name": "Qwen3.8 Flash Next 125B (Gyro-M TQ2_0, 128K)",
          "modelID": "qwen3.8-flash-next-gyro-gyro-m",
          "capabilities": {
            "tools": true,
            "input": [
              "text",
              "image"
            ],
            "output": [
              "text"
            ],
            "reasoning": {
              "supported": true,
              "toggle": true
            }
          },
          "limit": {
            "context": 131072,
            "output": 8192
          },
          "compatibility": {
            "maxTokensField": "max_tokens",
            "reasoningField": "reasoning_content"
          }
        }
      }
    },
    "llamacpp": {
      "name": "llama.cpp (local, Gemma 4 12B)",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:8008/v1"
      },
      "models": {
        "gemma-4-12b-qat-q4_0": {
          "name": "Gemma 4 12B (QAT UD-Q4_K_XL, vision + MTP)",
          "modelID": "gemma-4-12b-qat-q4_0",
          "capabilities": {
            "tools": true,
            "input": [
              "text",
              "image"
            ],
            "output": [
              "text"
            ],
            "reasoning": {
              "supported": true,
              "toggle": true
            }
          },
          "limit": {
            "context": 262144,
            "output": 16384
          },
          "compatibility": {
            "maxTokensField": "max_tokens",
            "reasoningField": "reasoning_content"
          },
          "mmproj": "/mnt/llm/polystrata-data/models/gemma4-12b-qat-q4_0/mmproj-gemma-4-12b-it-qat-q4_0.gguf"
        }
      }
    }
  },
  "mcp": {
    "servers": {
      "github": {
        "type": "remote",
        "url": "https://api.githubcopilot.com/mcp/",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer {file:~/.config/opencode/secrets/github-pat}"
        }
      },
      "exa": {
        "type": "remote",
        "url": "https://mcp.exa.ai/mcp",
        "oauth": false
      },
      "web-search": {
        "type": "local",
        "codemode": true,
        "command": [
          "python3",
          "/home/subhasis/.config/opencode/mcp/web-search/server.py"
        ],
        "environment": {
          "SEARXNG_URL": "http://freedombox.local/searx",
          "MAX_SEARCH_RESULTS": "8",
          "MAX_PAGES_PER_SEARCH": "3",
          "FETCH_TIMEOUT_MS": "8000",
          "DEFAULT_LANGUAGE": "en-us",
          "SEARCH_RECENCY_WINDOW": "year"
        }
      }
    }
  }
}
````

**`/home/subhasis/.config/opencode/cli.json` — 125 bytes, sha256 `8cf4d5cc184ed7e94f5ca916cce71918f597bdeaaa233541bcb0e3bdcabb8781`**

````json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "keybinds": {
    "leader": "ctrl+space",
    "app.exit": "ctrl+x"
  }
}
````



### Effective `opencode-mem` parameters (comments stripped)

**`~/.config/opencode/opencode-mem.jsonc (effective values)` — 22511 bytes, sha256 `42696293b98fc8d89b7f8c208e4a4193e82e6fbc4447a6ec39f845cee429d308`**

````jsonc
{
  "storagePath": "~/.opencode-mem/data",
  "userEmailOverride": "",
  "userNameOverride": "",
  "embeddingModel": "Xenova/nomic-embed-text-v1",
  "webServerEnabled": true,
  "webServerPort": 4747,
  "webServerHost": "127.0.0.1",
  "maxVectorsPerShard": 50000,
  "autoCleanupEnabled": true,
  "autoCleanupRetentionDays": 30,
  "deduplicationEnabled": true,
  "deduplicationSimilarityThreshold": 0.9,
  "memory": {
    "defaultScope": "project"
  },
  "opencodeProvider": "polystrata",
  "opencodeModel": "inherit",
  "opencodeTimeoutMs": 180000,
  "autoCaptureEnabled": true,
  "memoryProvider": "openai-chat",
  "autoCaptureMaxIterations": 5,
  "autoCaptureIterationTimeout": 30000,
  "autoCaptureMaxRetries": 3,
  "autoCaptureMaxContextBytes": 131072,
  "aiSessionRetentionDays": 7,
  "memoryTemperature": 0.3,
  "showAutoCaptureToasts": true,
  "showUserProfileToasts": true,
  "showErrorToasts": true,
  "autoUpdate": true,
  "tursoAutoHeal": true,
  "tursoMultiprocessWal": true,
  "userProfileAnalysisInterval": 10,
  "userProfileStaleDays": 2,
  "userProfileInjectPreferences": 5,
  "userProfileInjectPatterns": 5,
  "userProfileInjectWorkflows": 3,
  "userProfileConfidenceDecayDays": 30,
  "userProfileChangelogRetentionCount": 5,
  "userProfileMinEvidenceForRetention": 3,
  "userProfileAutoCleanupEnabled": true,
  "userProfileAutoCleanupInterval": 100,
  "userProfileValidationEnabled": false,
  "similarityThreshold": 0.6,
  "maxMemories": 10,
  "injectProfile": true,
  "chatMessage": {
    "recall": "relevant",
    "filterInjectedPrompts": true,
    "captureChildSessions": false
  },
  "dreaming": {
    "enabled": false,
    "intervalHours": 24,
    "maxGroupsPerRun": 5,
    "trashRetentionDays": 30,
    "relatedThreshold": 0.75,
    "crossProject": false
  }
}
````


## 8. Off-the-shelf components — pins and parameters only

Pins and parameters are hardware-dependent too; re-derive them unless the target is near-exact.

| Component | What is saved |
|---|---|
| opencode-mem (npm `@latest`) | effective config below; embedder `Xenova/nomic-embed-text-v1`, provider `polystrata`/`inherit`, UI 127.0.0.1:4747 |
| @nandoblanco/opencode-local-search (npm) | listed in `plugins`; no code changes |
| PolyStrata checkout + engine binaries | pinned revision and per-model JSON below; no source changes |
| llama.cpp / llama-server build | flags in `serve-gemma12b.sh`; no source changes |
| Strata binary for qfn | flags in `run-gyro-m.sh`; no source changes |
| SearXNG + exa + github MCP | URLs and file-based PAT reference in `opencode.json`; no source changes |
| UV / UVX, distro shim | downloaded or trivial; no source changes |
| Agent and skill prompt text | verbatim in `llmsetup-agent-prompts.md` (this directory) |
| Boot-loader unlock incident | procedure and caveats in `nvunlock_freeze.md` (this directory) |
| Document-processing pipeline | being rebuilt; will get its own Markdown file in this directory when workable |

## 9. How to use this archive

1. Restore the live paths from the fenced blocks, preserving file modes (`755` for scripts in
   `~/.local/bin` and `/mnt/llm`, `644` for configs) and the shebang lines.
2. Restore `opencode.json` and validate it (`python3 -m json.tool`) before reloading the client;
   confirm the plugin list, MCP servers and provider entries survived.
3. Start only one engine at a time through the archived scripts; do not bypass the supervisor
   plugin's health/pidfile conventions.
4. Cross-check model ids, ports, context/KV settings and projector hashes against
   `llmsetup-current.md` §3, §4.5 and Appendix A before running a vision test.
5. Inventory rows and fenced code were refreshed from the live files on 2026-11-30; a row's
   byte count and SHA-256 (and the label above each block) are the integrity check. The
   `research-ledger` archive is now the current revision, not the older 34,397 B copy.

## 10. Removed artifacts (2026-11-30)

The Qwen3.6-35B-A3B and Inkling 2 Mini model files, their launch configs and their OpenCode
provider entries were removed. Their binaries/engines remain installed. The former
`/mnt/llm/polystrata/strata-qwen36-ud-q4_k_m.json` block was deleted from this archive rather
than kept as a stale live path.

## 11. Memory-extraction gatekeeper (added 2026-12-25 — REMOVED 2026-12-26, code archived below, OBSOLETE)

> **Obsolete (2026-12-26):** the gatekeeper and the `evict_vms()` block below were removed from
> the live system — they did not save enough memory to help heavy tasks (the QEMU VMs hold ~2.6 GB
> each), and the crashes were CUDA build tools running alongside the strata engine. opencode-mem
> now points directly at `http://127.0.0.1:8081/v1` and its extraction VM runs in parallel with
> strata. The code below is archived for reference only; do not deploy it. The line anchors given
> in this section refer to the 2026-12-25 revision of the launch scripts (pre-removal).

opencode-mem idle auto-capture was routed through a local gate so that memory extraction never
runs against the live strata engine (a cold full prefill on the primary agent) and runs on the
GTX 970 VM only when strata is down. After the 2026-12-26 migration the VM runs Dory2.0-4B, not
MiniCPM. Live `opencode-mem.jsonc` currently points directly at `http://127.0.0.1:8081/v1`, so
`:8092` is installed/enabled but bypassed; point both URL fields at `:8092` to use it. Gate =
stdlib-only proxy + user unit; the strata launch scripts evict the QEMU guests before starting
the engine.

| File | Role | Live path |
|---|---|---|
| `mem-gatekeeper.py` | Gate proxy on 127.0.0.1:8092 (755) | `/home/subhasis/.local/bin/mem-gatekeeper.py` |
| `mem-gatekeeper.service` | User unit, `Restart=on-failure` | `~/.config/systemd/user/mem-gatekeeper.service` |
| `evict_vms()` | VM eviction at engine start | `/mnt/llm/run-gyro-m.sh` (function line 58, call line 65), `/mnt/llm/run-deepseek41.sh` (function line 40, call line 47) |

`~/.local/bin/mem-gatekeeper.py`:

```python
#!/usr/bin/env python3
"""Memory-extraction gatekeeper for opencode-mem.

opencode-mem sends its capture/profile/dedup requests here (memoryApiUrl =
http://127.0.0.1:8092/v1). The gate answers instead of the extraction model:

  - Strata is up (:8085 /health answers 200)  -> 503 "deferred: strata running".
    opencode-mem records a failed attempt and keeps the prompt uncaptured, so
    the queue drains on a later idle. Nothing hits the 32 GiB engine.
  - Strata is down -> boot llama-adapter.service (Dory2.0-4B, :8081) and
    proxy the request to it, until :8081 answers (503 "booting" while not).

Env overrides: STRATA_HEALTH_URL, UPSTREAM_URL, PORT, ADAPTER_UNIT, TTL_MS.
"""
import json
import os
import subprocess
import time
import urllib.error
import urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

STRATA_HEALTH = os.environ.get("STRATA_HEALTH_URL", "http://127.0.0.1:8085/health")
UPSTREAM = os.environ.get("UPSTREAM_URL", "http://127.0.0.1:8081/v1")
PORT = int(os.environ.get("PORT", "8092"))
ADAPTER_UNIT = os.environ.get("ADAPTER_UNIT", "llama-adapter.service")
TTL = float(os.environ.get("TTL_MS", "3000")) / 1000.0
LOG = os.path.expanduser(os.environ.get("GATE_LOG", "~/.local/log/mem-gatekeeper.log"))
BOOT_CMD = ["systemctl", "--user", "start", ADAPTER_UNIT]

_probe = {"ts": 0.0, "up": False}
_booted = {"ts": 0.0}


def _log(msg):
    try:
        os.makedirs(os.path.dirname(LOG), exist_ok=True)
        with open(LOG, "a") as fh:
            fh.write(f"{time.strftime('%Y-%m-%dT%H:%M:%S')} {msg}\n")
    except OSError:
        pass


def _http(url, data=None, timeout=8.0):
    req = urllib.request.Request(url, data=data, headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=timeout) as resp:
        return resp.status, resp.read()


def strata_up():
    now = time.monotonic()
    if now - _probe["ts"] < TTL:
        return _probe["up"]
    try:
        status, _ = _http(STRATA_HEALTH, timeout=2.0)
        up = status == 200
    except Exception:
        up = False
    _probe.update(ts=now, up=up)
    return up


def ensure_adapter():
    now = time.monotonic()
    if now - _booted["ts"] < 60.0:
        return
    _booted["ts"] = now
    env = dict(os.environ)
    env.setdefault("XDG_RUNTIME_DIR", f"/run/user/{os.getuid()}")
    env.setdefault("DBUS_SESSION_BUS_ADDRESS", f"unix:path={env['XDG_RUNTIME_DIR']}/bus")
    try:
        subprocess.run(BOOT_CMD, env=env, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=20)
        _log(f"started {ADAPTER_UNIT}")
    except Exception as exc:
        _log(f"adapter start failed: {exc}")


def defer(handler, message):
    body = json.dumps({"error": {"type": "server_error", "message": message}}).encode()
    handler.send_response(503)
    handler.send_header("Content-Type", "application/json")
    handler.send_header("Content-Length", str(len(body)))
    handler.end_headers()
    handler.wfile.write(body)
    _log(f"defer {handler.path}: {message}")


class Gate(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def _handle(self):
        length = int(self.headers.get("Content-Length") or 0)
        payload = self.rfile.read(length) if length else None
        if strata_up():
            defer(self, "memory extraction deferred: strata running")
            return
        ensure_adapter()
        target = UPSTREAM + self.path[len("/v1"):] if self.path.startswith("/v1") else UPSTREAM + self.path
        try:
            status, body = _http(target, data=payload, timeout=float(self.headers.get("x-gate-timeout", 300)))
        except urllib.error.HTTPError as exc:
            status, body = exc.code, exc.read()
        except Exception as exc:
            defer(self, f"memory extraction deferred: booting {ADAPTER_UNIT} ({type(exc).__name__})")
            return
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        self._handle()

    def do_POST(self):
        self._handle()

    def log_message(self, *args):
        pass


if __name__ == "__main__":
    _log(f"gate listening on 127.0.0.1:{PORT} strata={STRATA_HEALTH} upstream={UPSTREAM}")
    ThreadingHTTPServer(("127.0.0.1", PORT), Gate).serve_forever()
```

`~/.config/systemd/user/mem-gatekeeper.service`:

```ini
[Unit]
Description=Memory-extraction gatekeeper for opencode-mem (defers while Strata is running)
After=default.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/subhasis/.local/bin/mem-gatekeeper.py
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```

`/mnt/llm/run-gyro-m.sh` (the `evict_vms()` addition, added 2026-12-25; identical in
`run-deepseek41.sh`):

```sh
evict_vms() {
  export XDG_RUNTIME_DIR="${XDG_RUNTIME_DIR:-/run/user/$(id -u)}"
  systemctl --user stop --no-block llama-adapter.service llama-vm.service >/dev/null 2>&1 || true
}

...
case "${1:-start}" in
  start)
    evict_vms
```

Restore notes: `chmod 755 ~/.local/bin/mem-gatekeeper.py`, `systemctl --user daemon-reload &&
systemctl --user enable --now mem-gatekeeper.service`, and point opencode-mem's `memoryApiUrl`
and `memoryProviders.dory-vm.apiUrl` at `http://127.0.0.1:8092/v1`
(see `llmsetup-current.md` §4.10.5). The live config currently points both at `:8081`, so the
gate is bypassed until those two keys are changed.

## 12. Engine systemd scope wrapper (added 2026-12-25)

The pkexec launch in both strata scripts is wrapped in `systemd-run --system --scope` so the
engine gets its own cgroup with a memory ceiling (`MemoryHigh=38G`, `MemoryMax=42G`): a full
cgroup OOM kills ONLY the engine — the pane's shell and the desktop survive — and the scope
removes itself when the last engine process exits. `run-deepseek41.sh` is identical with
`--unit=strata-dsv41` (exec line 61; gyro exec line 92). See `llmsetup-current.md` §4.6, §7.

`/mnt/llm/run-gyro-m.sh` (start branch):

```sh
    # Run the engine in its own systemd SCOPE (2026-12-25). The pane's tmux-spawn scope
    # shares the engine, its pane shell and the desktop in one cgroup: a global OOM kills
    # the engine, systemd marks the scope oom-kill, and the whole scope — including the
    # terminal — dies. Inside systemd-run --system --scope strata-engine the engine is a
    # unit of its own: MemoryHigh=38G throttles reclaim, MemoryMax=42G OOM-kills ONLY
    # the engine when the cgroup is full (the pane shell and the desktop survive), and
    # the scope removes itself when the last engine process exits (strata launch --stop).
    # pkexec runs systemd-run as root; root creates system units without a polkit prompt.
exec /usr/bin/pkexec /usr/bin/systemd-run --system --quiet --unit=strata-engine --scope \
        --property=MemoryHigh=38G --property=MemoryMax=42G \
        "$NAMESPACE_WRAPPER" \
        --ld-library-path "$ENGINE_DIR" \
        -- /usr/bin/env \
             STRATA_ENGINE_BACKEND=cuda \
             STRATA_HC_Q8_TC=0 \
             STRATA_HC_Q8_BF16TC=0 \
             STRATA_ROUTE_TAIL_SKIP=${STRATA_ROUTE_TAIL_SKIP:-7} \
             STRATA_ROUTE_PRIOR=1.5 \
             "$STRATA_BIN" launch \
          --model-path "$MODEL" --model gyro-m --family gyro \
          --data-dir "$DATA" \
          --context 128k --kv int8 \
          --vision cpu --drafting off --mtp off \
          --tune skip --access local --port 8085 \
          --yes --no-tui
```
