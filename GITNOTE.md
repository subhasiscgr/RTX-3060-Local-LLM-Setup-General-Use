# GITNOTE — what this directory is

`/home/subhasis/llmsetup` is the **local working copy** of the public repository
[`subhasiscgr/RTX-3060-Local-LLM-Setup-General-Use`](https://github.com/subhasiscgr/RTX-3060-Local-LLM-Setup-General-Use).

| Item | Value |
|---|---|
| Remote (`origin`) | `https://github.com/subhasiscgr/RTX-3060-Local-LLM-Setup-General-Use.git` |
| Branch | `main` (push here; `git push origin main`, fast-forward only — never force) |
| Identity | `Subhasis Banerjee <subhasiscgr@users.noreply.github.com>` (repo-local, in `.git/config`) |
| Auth | `gh` CLI credentials, via the `gh auth git-credential` helper already in `~/.gitconfig` |
| Ignored | `*.bak`, `*.bak-*`, `*.bak.*`, `*.orig`, `*.rej`, `*.log`, `nohup.out`, `.DS_Store` |

## The rule this directory follows

**Only final versions of the documents are pushed.** Backup copies are never committed and, since
2026-12-23, they are not kept on disk at all — history replaces them (see below). `LICENSE` is
owned by the repository; do not overwrite it locally.

Working flow:

```sh
cd ~/llmsetup
git status --short          # what changed
git add <final files> && git commit -m "…"   # one commit per iteration
git push origin main        # final versions only
```

## Local versioning — how to recover an old revision

Every `.bak` file that used to sit here is now a **commit** in this history, dated by the backup's
own modification time. So `cp x.md x.md.bak-<date>` is no longer needed: commit, and the previous
state is already in the log.

```sh
git log --oneline --follow -- mac_bench.md      # every revision of one file
git log --oneline --since=2026-12-01            # recent history
git show <sha>:mac_bench.md > /tmp/mac_bench-old.md   # an old copy, to a scratch file
git diff <sha> -- README.md                     # what changed since that state
git checkout <sha> -- README.md                 # restore it in place (then commit)
```

Useful anchors:

- `mac_bench.md` 2026-12-21 revision — §9.10 (64 K llama.cpp cap) + §10 (Splash Qwen4-35B-A3B).
  It **supersedes** the 2026-12-20 revision, which is the parent commit; that parent is where the
  dropped **§9A** M6 Mac mini cross-reference and the **"why GGUF over MLX on this machine"**
  subsection still live.
- The 2026-12-15 snapshot of `mac_bench.md`, the 2026-12-20 snapshots of `README.md`,
  `llmsetup-current.md` (×2) and `llmsetup-agent-prompts.md`, plus earlier snapshots of
  `llmsetup-current.md` (2026-12-10, 2026-12-11) and `llmsetup-agent-prompts.md` (2026-12-09 →
  2026-12-13) — all imported from the surviving `.bak` files.
- Files that had no `.bak` on disk enter history from the remote snapshot at merge time
  (`flash_next.md`, `minicpm.md`, `nvunlock_freeze.md`, `qwen27b.md`, `small_model_failure.md`,
  `unsloth.md`, `agent_security_risks_general.md`, `llmsetup-custom-code.md`, `TAGS.md`,
  `prefill.md`).

History was built locally (root commit `96dfccd`) and merged with the remote with
`--allow-unrelated-histories -X ours`, so local file content won any conflict and the remote's
commits remain as ancestors. The push is a fast-forward; the remote tree is the same set of final
documents.

## Read order for the documents themselves

`README.md` (index) → `TAGS.md` (topic matrix) → `llmsetup-onepage.md` (sheet) →
`llmsetup-current.md` (the manifest). Per-topic reports: `mac_bench.md`, `prefill.md`,
`flash_next.md`, `qwen27b.md`, `minicpm.md`, `unsloth.md`, `small_model_failure.md`,
`nvunlock_freeze.md`, `agent_security_risks_general.md`. Recovery archive:
`llmsetup-custom-code.md`. Verbatim prompts: `llmsetup-agent-prompts.md`.
