# nvunlock freeze — incident report

**Host:** `cachyos-subhasis` (Gigabyte Q570M D3H, i5-11400, 32 GB, RTX 3060 12 GB)
**Report written:** 2026-11-16 07:51 UTC, from the live-USB rescue environment
**Author:** OpenCode session (read-only diagnosis + two boot-configuration changes)
**Status:** System is not yet rebooted. Changes applied are listed in §9; proposals awaiting a decision are in §10.
**Later update:** §16 records the 2026-11-22 A/B test of the unlocker's benefit to
Qwen3.8-Flash-Next and the resulting boot-path decision; §15 records the earlier
verified re-arming. The status above describes the 2026-11-16 incident, not today's state.

---

## 1. Summary

There were **two independent failures**, and the second was a consequence of the first.

1. **A hard freeze** at approximately **2026-11-16 07:06:37–07:06:56 UTC**, while a newly-enabled vision request was being processed by the local `strata` / Gemma 4 26B engine. There is **no OOM kill, no MCE, no Xid, no kernel panic, no thermal event, and no pstore record** — the machine stopped without leaving a crash trace.
2. **Unbootability afterwards**, which is **not** a disk failure and **not** a kernel/initramfs problem. The firmware's default boot entry is the **nvunlock** loader (`Boot0004`) on `/dev/sda3`, which **hung at 3645 ms during the SEC2 scrub**, before it chain-loaded rEFInd. Because the hang happens *upstream* of rEFInd, no boot menu entry can bypass it.

The Intel SSD (`/dev/sda`) is healthy: SMART PASSED, zero reallocated/pending/uncorrectable sectors, btrfs device stats all zero, FAT filesystems clean, kernels and initramfs intact.

Two safe configuration changes were applied (§9). The system has **not** been rebooted since.

---

## 2. Hardware and software inventory

| Item | Detail |
|---|---|
| CPU | Intel Core i5-11400, 6C/12T, 2.60 GHz |
| Mainboard | Gigabyte Q570M D3H |
| RAM | 32 GB = 2 × 16 GB Corsair `CMK16GX4M1E3200C16`, 3200 MT/s |
| GPU | NVIDIA RTX 3060 LHR 12 GB, PCI `10de:2504` (GA106), VBIOS `94.06.2F.40.95`, 170 W limit |
| Boot SSD | `/dev/sda` "Intel SSD" — sda1 ESP, sda2 btrfs root, sda3 nvunlock partition |
| Game disk | `/dev/nvme0n1` |
| Model disk | `/dev/nvme1n1p1` (ext4, mounted at `/mnt/llm`) |
| OS kernel | `7.3.4-1-cachyos` (upgraded 2026-11-14 21:02 local) |
| LTS kernel image | `vmlinuz-linux-cachyos-lts` present, dated 2026-11-09 |
| NVIDIA driver | 620.70.06 (installed 2026-11-14, `linux-cachyos-nvidia-open`) |
| Live-ISO driver | 610.57.04 |
| Swap | zram0 only, zstd, 31.1 G, priority 100, **no disk swap** |
| sysctl | `vm.swappiness=1`, `vm.overcommit_memory=1`, `vm.dirty_background_ratio=5`, `vm.dirty_ratio=10` (`/etc/sysctl.d/99-sysctl-performance.conf`) |

### Disk health (all read-only checks)

| Check | Result |
|---|---|
| `/dev/sda` SMART | PASSED |
| Reallocated / pending / uncorrectable sectors | 0 |
| btrfs device stats (`@`, `@home`, `@log`) | all 0 |
| FAT (sda1, sda3) | clean; `fsck.vfat` no errors |
| `nvme1n1` SMART | PASSED, 100% spare, 0 media/data-integrity errors, 41 °C, 43 unsafe shutdowns |
| `nvme0n1` SMART | PASSED |
| NVMe I/O errors in journal | none |
| pstore | empty (`/sys/fs/pstore`, `/var/lib/systemd/pstore`) |

---

## 3. Boot topology — firmware entries

Partition GUIDs: sda1 = `f1230008-bc53-4986-8989-f076ab23cde2`, sda3 = `d18bcacb-82bf-4d8c-826e-144b9154ef47`.
Root filesystem: `UUID=f9032105-5b5a-4946-bea4-edcd1603611d`, `rootflags=subvol=/@`.

| Entry | Name | Device / path | Nature |
|---|---|---|---|
| `Boot0000` | Windows Boot Manager | — | Windows |
| `Boot0003` | CachyOS rEFInd | HD(1) `\EFI\REFIND\REFIND_X64.EFI` | **rEFInd on the ESP — safe** |
| `Boot0004` | CachyOS nvunlock -> rEFInd | HD(3) `\EFI\NVUNLOCK\BOOTX64.EFI` | **nvunlock loader — the failure point** |
| `Boot0005` | UEFI OS | HD(1) `\EFI\BOOT\BOOTX64.EFI` | same binary as `0003` (rEFInd fallback) |
| `Boot0006` | UEFI OS | HD(3) `\EFI\BOOT\BOOTX64.EFI` | **same binary as `0004` (second nvunlock copy)** |
| `Boot0007` | UEFI: USB, Partition 1 | — | live rescue media |

Binary identity (MD5):

```
3c569b1a8061712456c000335e4243bc  sda3:\EFI\BOOT\BOOTX64.EFI
3c569b1a8061712456c000335e4243bc  sda3:\EFI\NVUNLOCK\BOOTX64.EFI
d9e4394754a91e2f5ee5894daea25682  sda1:\EFI\BOOT\BOOTX64.EFI
d9e4394754a91e2f5ee5894daea25682  sda1:\EFI\refind\refind_x64.efi
```

So `Boot0006` is a second nvunlock entry, not a rEFInd one — it would have hung the same way.

### Effective chain

```
firmware → Boot0004 nvunlock (sda3) → \chain-target.txt → rEFInd (sda1) → kernel
```

`/sda3/chain-target.txt` contains `\EFI\refind\refind_x64.efi` (27 bytes).

---

## 4. Incident timeline (UTC, 2026-11-16)

| Time | Event |
|---|---|
| 06:27:10 | Boot (`Boot0004`… `7.3.4-1-cachyos`). Previous boot (Nov 15) had ended cleanly at 17:19:15. |
| 06:47:58 | `Compositor: page allocation failure: order:0` in cgroup `app-brave…` — only ~17 MB free in Normal zone |
| 07:00:18 | Kernel logs `Memory cgroup min protection 0kB -- low protection 0kB` |
| 07:05:34 | `/mnt/llm/polystrata/strata-gemma4-qat-ud-q4_k_xl.json` edited: `min_tokens` 1024 → 768 |
| 07:05:42 | PolyStrata server restarted to pick up the config |
| 07:05:47 | Last OpenCode tool call issued — a vision test posting `/tmp/opencode/vision-test/test.png` to Gemma 4 26B; recorded with `"status": "running"` and never completed |
| 07:05:53 | `strata-vision`: "the vision encoder starts with the first picture (elastic)" — last server log line |
| **07:06:37** | **Last journal entry** |
| **07:06:56** | **Last file writes by live processes (Brave session files)** — freeze window |
| 07:16:06 | Next boot attempt — nvunlock hung ~3.6 s into the load, blank screen |
| 07:17:38 | Live USB boot (current rescue session) |

The 33-second gap between the last journal write (07:06:37) and the last file mtime (07:06:56) indicates the journal stopped being flushed before the processes themselves stopped — consistent with a hard freeze rather than an orderly shutdown.

---

## 5. Analysis A — why it crashed

### What was running

- **Brave** under memory pressure (see 06:47:58 allocation failure).
- **PolyStrata `strata` engine**, Gemma 4 26B-A4B QAT-UD-Q4_K_XL, launched as:

```
/mnt/llm/polystrata/engine-poly/strata-poly
  --model …/gemma-4-26B-A4B-it-qat-UD-Q4_K_XL.gguf
  --max-context 131072
  --kv int8
  --expert-profile …/expert-profile.txt
  --draft-model …/mtp-gemma-4-26B-A4B-it-Q8_0.gguf
  --conversation-cache-mib auto      # resolved to ~8 GB
  --vram-reserve-mib 512
```

Engine log: **2580 of 3840 experts resident in 8 GB VRAM**, conversation cache 8 GB, leaving roughly **300–500 MB VRAM free**.

> **Cross-doc note:** the `auto` resolution here (~8 GB) is what this Gemma 26B `strata-poly`
> engine actually logged on 2026-11-16. It is not the qfn engine's auto default: `flash_next.md`
> §7.3 records that engine's pre-2026-11-22 auto default as 2,560 MiB / 4 slots (changed to
> 4,096 MiB / 2 slots on 2026-11-22). Different engines, different auto resolutions — neither
> figure corrects the other.

- **New `vision` section**, added that morning, with `"gpu": false` and `"min_tokens": 768`:

```json
"vision": {
  "exe": "/mnt/llm/polystrata/engine-poly/strata-vision",
  "mmproj": "…/mmproj-F16.gguf",
  "gpu": false,
  "max_tokens": 1024,
  "min_tokens": 768
}
```

### What points to the vision path

- The freeze occurs **within seconds of the first image request** through the newly-enabled encoder.
- Earlier in the same session the server had already rejected an image:

```
a picture of 1058 rows is more than a prompt batch (1024):
raise --prompt-batch or lower the picture's tokens
```

That is the same code path, with `min_tokens` subsequently lowered from 1024 to 768 at 07:05:34 to try to get under the batch limit.

### What the crash was *not*

Searched boot 0 for: `out of memory`, `oom-kill`, `killed process`, `machine check`, `mce:`, `Hardware Error`, `AER`, `PCIe Bus Error`, `thermal`, `throttl`, `Xid`, `NVRM`, `GPU has fallen`, `soft lockup`, `rcu stall`, `watchdog`.

- **No OOM kill** — the kernel never got to invoke the OOM killer.
- **No MCE / hardware error.**
- **No Xid / NVRM message** from the NVIDIA driver.
- **No thermal or throttle event.**
- **No panic, no pstore record** — so no post-mortem capture.

### Other anomalies noted

- 2026-11-15 16:46:56, previous boot: `nv_drm Flip event timeout on head 0/1`, then
  `WARNING: nvidia-drm/nvidia-drm-crtc.h:371 at __nv_drm_handle_flip_event+0x1e4/0x1f0 [nvidia_drm]`
  (`nv_flip == NULL`). The session recovered, but it shows the display path was already fragile.
- 43 unsafe shutdowns recorded on `nvme1n1` (model disk), i.e. this is not the first hard stop on this machine.

### Assessment

**Most probable trigger:** the first image request through the new `strata-vision` path, on a GPU with minimal headroom, on a host already under memory pressure (Brave + `overcommit_memory=1` + zram-only swap at `swappiness=1`).

**Not proven:** whether the immediate cause was VRAM exhaustion, a bug in the new vision code path, the 620.70.06 driver, the modified GPU firmware, or a PSU/RAM fault. No artifact on disk distinguishes these.

---

## 6. Analysis B — why it became unbootable

### Loader identity

```
nv-uefi-unlocker v2.1.10
built Wed 2026-11-04 03:22:50 +08:00
"M0 skeleton: read-only"
```

### `loader.log` — the failed boot

Complete relevant sequence (file is 22,284 bytes; the run ends at 3645 ms):

```
[  126ms] INFO : loader::logging: log file \loader.log opened on boot volume
[  135ms] INFO : loader::logging: nv-uefi-unloader v2.1.10 (M0 skeleton: read-only)
[  161ms] INFO : loader: QUIET: \tx-quiet.txt present - console shows verdict lines only;
                every line still lands in \loader.log
[  169ms] INFO : loader: WATCHDOG: disabled
[  176ms] INFO : loader::banner: ** TX BUILD: CONTAINS GPU-WRITE PATHS **
[  186ms] INFO : loader::banner: PROMPT: PRESS SPACE or ENTER to CONTINUE;
                other key / 30s no-key = ABORT (unlocks NOTHING)
[  193ms] INFO : loader::banner: PROMPT: armed \i_know_what_i_am_doing.txt = 5s auto-run,
                any key aborts
[  206ms] INFO : loader::banner: PHASE: CONFIRM
[  237ms] INFO : loader: CONFIRM: \i_know_what_i_am_doing.txt present - ARMED:
                3s countdown auto-runs, ANY key aborts
[  263ms] INFO : loader::pci: PCI 0000:01:00.0 10de:2504 class 000300
[ 3261ms] INFO : loader::tx_prep: CONFIRM: 3s armed countdown elapsed - PROCEED
                (marker file opted in)
[ 3591ms] INFO : loader::tx: AUTH-SCAN falcon +0x0d0 EXCI  gsp=0x00900000[ok] sec2=0xbadf5620[BADF]
[ 3603ms] INFO : loader::tx: AUTH-SCAN falcon +0x3c4 RESET_PLM? gsp=0xfffffbff[BADF] sec2=0xffffffff[FFFF]
[ 3611ms] INFO : loader::tx: AUTH-SCAN end
[ 3618ms] INFO : loader::tx_fwsec: SCRUB: BSI_SCRATCH15=0x201011bf handoff=1 (DONE=3)
[ 3627ms] INFO : loader::tx: TX-ASSET-DIAG: \scrubber_ad10x.bin loaded 8264/8264 bytes
[ 3634ms] INFO : loader::tx_fwsec: SCRUB: bundle ok - code 0x100+0x1900@va0x100
                data 0x1a00+0x300 patch 0x1a00 ucode 0xd
[ 3634ms] INFO : loader::tx_fwsec: SCRUB: fuse_raw=0x00000001 version=1 sigs=2
[ 3635ms] INFO : loader::tx: Falcon reset done: base=0x840000 hwcfg=0x67f7 chip=0xb76000a1
[ 3635ms] INFO : loader::tx: FALCON-UNBLOCK: FBIF_CTL=0x00000190 TRANSCFG0=0x00000115
                DMACTL=0x00000000
[ 3635ms] INFO : loader::tx_portal: PORTAL: IMEM loaded - 25 blocks, 6400 bytes,
                dest=0x0 va=0x100 secure=true
[ 3635ms] INFO : loader::tx_portal: PORTAL: DMEM loaded - 768 bytes at dest=0x0
[ 3644ms] INFO : loader::tx_fwsec: SCRUB start: cpuctl=0x10
[ 3645ms] INFO : loader::tx_fwsec: SCRUB forensic: CPUCTL=0x00000010 MAILBOX0=0x00000000
                EXCI=0x00900100 TRACEPC=0x00000000 IMEMC0=0x81001900 DMACTL=0x00000080
[ 3645ms] INFO : loader::tx_fwsec: SCRUB forensic: SEC2 DMEM@0x0 nonzero words = 32/32
[ 3645ms] INFO : loader::tx_fwsec:   DMEM[0..7] = 0xdead5ec2
[ 3645ms] INFO : loader::tx_fwsec: SCRUB forensic: SEC2 DMEM top window @0x2c0: nonzero 16/16
[ 3645ms] INFO : loader::tx_fwsec:   TOP[0..3] = 0xdead5ec2
                                  ← log ends here
```

### Reading of the log

- The loader is **auto-armed every boot** by the presence of `/sda3/i_know_what_i_am_doing.txt`.
- It **completed** CONFIRM, ENUMERATE, AUTH-SCAN, the Falcon reset and the IMEM/DMEM portal load.
- It **started the SEC2 scrub** at 3644 ms and emitted one forensic dump at 3645 ms, then **stopped**.
- It **never reached** `PHASE: CHAIN`, never printed `CHAIN: StartImage -> handing control to the OS loader`, and never wrote a handoff `DONE` for the transaction.
- Therefore **rEFInd was never executed**, which is why the screen stayed blank and no menu appeared.

Forensic state at the stop point:

| Field | Value |
|---|---|
| `EXCI` | `0x00900100` |
| `TRACEPC` | `0` (no progress) |
| `CPUCTL` | `0x10` |
| `DMEM` (32/32 words) | `0xdead5ec2` |
| DMEM top window @0x2c0 (16/16) | `0xdead5ec2` |
| `IMEMC0` | `0x81001900` |
| `DMACTL` | `0x80` |
| `handoff` | 1, `DONE=3` |

`0xbadf5620` ("BADF") repeated across most SEC2-scope registers indicates the second Falcon (SEC2) was not accepting or executing the loaded portal. Combined with a previous hard freeze, the most plausible reading is that **the GPU was left in a dirty/uninitialised state**, and the loader's SEC2 path could not recover from it.

### Secondary concerns in the loader configuration

- **Asset-family mismatch.** The GPU is `10de:2504`, an **GA106** part, but the loader maps it to the **`ga102`** asset family and loads `scrubber_ad10x.bin`, `booter_load_ga102.bin`, `fwimage_ga102.bin`, `fwsignature_ga102.bin`, `gsp_boot_ga102.bin`, `v67-ga102-four-plm.bin`.
- **Console suppression.** `tx-quiet.txt` exists (0 bytes) and reduces the console to "verdict lines only", hiding the banner, the prompt and the countdown. This is why the hang looked like a dead machine rather than an error.
- **The loader has no visible safe-mode entry in the UI**, but it does have a keypress abort window (see §8) that was hidden by the quiet flag.

---

## 7. Root cause assessment

| Question | Finding | Confidence |
|---|---|---|
| Is the SSD failing? | No. SMART clean, btrfs stats zero, FAT clean. | High |
| Is the OS/boot data damaged? | No. Kernel, initramfs, fstab, rEFInd config all intact. | High |
| Why did it stop booting? | nvunlock hung at 3645 ms in the SEC2 scrub, before chainloading rEFInd. | High |
| Did nvunlock cause the crash? | No. The crash happened at 07:06, during the LLM vision request; nvunlock only runs at boot. | High |
| What caused the crash? | Vision request on a near-full GPU under host memory pressure. | Medium |
| Exact crash mechanism | VRAM exhaustion vs. vision-path bug vs. driver vs. PSU/RAM — unresolved. | Low |

**Chain of events:** hard freeze → GPU left dirty → next boot the auto-armed nvunlock can no longer complete its SEC2 scrub → hang before rEFInd → machine appears unbootable, with a blank screen because of `tx-quiet.txt`.

---

## 8. The loader's built-in abort path (discovered)

The loader **does** provide a safe escape, but it was invisible on screen.

From the binary and the log:

```
PROMPT: PRESS SPACE or ENTER to CONTINUE; other key / 30s no-key = ABORT (unlocks NOTHING)
PROMPT: armed \i_know_what_i_am_doing.txt = 5s auto-run, any key aborts

CONFIRM: \i_know_what_i_am_doing.txt present - ARMED: 3s countdown auto-runs, ANY key aborts
CONFIRM: 3s armed countdown elapsed - PROCEED (marker file opted in)
```

Behaviour:

- **Armed** (marker present): **3-second** countdown, then proceed. **Any keypress aborts** — zero GPU writes — and control falls through toward the chain/OS boot.
- **Unarmed** (no marker): Space/Enter to continue; any other key, or 30 s with no key, aborts (unlocks nothing).

**Why you could not find it:** `tx-quiet.txt` suppresses the banner and the countdown from the console. The prompt only ever appeared in `loader.log`.

**Why it would have helped:** the hang occurred at 3645 ms, *after* the countdown had already elapsed at 3261 ms. A keypress during the first ~3 s would have aborted before the scrub began and booted normally.

**Limitation:** a 3-second window is short and easy to miss on a cold boot, and it does not repair the underlying loader fault — it only avoids it.

---

## 9. Changes applied (2026-11-16, live-USB session)

All changes are boot-configuration only. No firmware was rewritten. No files on the OS root were modified.

### 9.1 Auto-arm marker disabled

`/dev/sda3` was mounted read-only at `/mnt/esp3`, remounted `rw`, edited, `sync`ed, remounted `ro`.

```
/mnt/esp3/i_know_what_i_am_doing.txt  →  i_know_what_i_am_doing.txt.disabled
```

The file is retained (2 bytes) so the behaviour can be restored. With the marker absent, the loader no longer arms itself.

### 9.2 Boot order changed

```
before: 0004,0003,0005,0006,0007,0000
after:  0003,0005,0007,0000,0004,0006
```

| Position | Entry | Reason |
|---|---|---|
| 1 | `0003` CachyOS rEFInd (sda1) | safe default |
| 2 | `0005` UEFI OS (sda1, rEFInd binary) | safe fallback |
| 3 | `0007` USB | rescue media |
| 4 | `0000` Windows | unchanged |
| 5 | `0004` nvunlock | retained, manual only |
| 6 | `0006` UEFI OS (sda3, nvunlock binary) | retained, manual only |

`Boot0004` and `Boot0006` were **not deleted**, so a deliberate unlock remains possible.

### 9.3 Transient `BootNext` (not intentional, harmless)

During verification, `efibootmgr -n 0003` was issued and left set. The removal flag is broken in this build:

```
$ sudo efibootmgr -N
Boot entry 0001 does not exist        (exit 17)
$ sudo efibootmgr --delete-bootnext
Boot entry 0001 does not exist        (exit 17)
```

`BootNext` is one-shot and is cleared by the firmware after a single boot, so this is harmless. It means the next boot goes to `0003` once.

### 9.4 What was *not* changed

- `refind.conf` / `refind_linux.conf` — untouched.
- Kernel, initramfs, `/etc/fstab` — untouched.
- No package installed or removed.
- No firmware / vBIOS write performed.
- `tx-quiet.txt` — still present (proposal in §10).

---

## 10. Proposals — **not applied**, awaiting decision

### 10.1 Make the abort prompt visible (recommended, low risk)

```
/mnt/esp3/tx-quiet.txt  →  tx-quiet.txt.disabled
```

Only affects console verbosity; `loader.log` continues to receive every line. Effect: the banner, the 3-second countdown and any failure verdict become visible instead of a blank screen.

### 10.2 Restore nvunlock as default, with a visible abort window

```
sudo efibootmgr -o 0004,0003,0005,0007,0000,0006
```

Combined with 10.1, this gives: default = auto-unlock after 3 s, with a visible prompt where any key aborts and boots normally.

Risk: a 3-second window is easy to miss; the firmware `F12` menu (§11) remains the dependable escape.

### 10.3 First-stage menu before the unlock (larger change)

If an actual *menu entry* is required rather than a keypress race:

1. Point `Boot0004` at a **first-stage rEFInd** offering *Unlock (nvunlock)* and *Safe boot (kernel directly)*.
2. Repoint `chain-target.txt` to a **separate** rEFInd instance (e.g. `\EFI\refind-boot\refind_x64.efi`) so the unlock path does not loop back into the first-stage menu.

Not implemented. Requires writing a second rEFInd tree and editing `chain-target.txt`.

---

## 11. Bypass options reference

| Method | How | Works if nvunlock hangs? |
|---|---|---|
| Firmware one-time boot menu | **F12** at power-on (Gigabyte Q570M D3H; `Del` = BIOS setup, `End` = Q-Flash), select "CachyOS rEFInd" | **Yes** — nvunlock is never launched |
| Loader abort window | Any key during the first ~3 s (needs `tx-quiet.txt` removed to be visible) | Yes, if caught in time |
| Planned one-shot | `sudo efibootmgr -n 0003` before risky work; auto-clears after one boot | Yes |
| Current configuration (since 2026-11-22) | `BootOrder: 0003,0005,0004,0006,0000` (rEFInd first; loader manual), marker armed | Yes — nvunlock is not in the default path |

**Note:** a rEFInd menu entry cannot serve as the bypass, because rEFInd executes *after* nvunlock.

---

## 12. Open questions / unproven items

1. **Exact freeze mechanism.** No OOM, MCE, Xid, panic or pstore. Candidate causes not separable from on-disk evidence:
   - VRAM exhaustion in `strata-vision` / `strata-poly`
   - bug in the newly-enabled vision encoder path
   - NVIDIA 620.70.06 driver
   - modified GPU firmware (nvunlock path)
   - PSU or RAM instability under sustained GPU load
2. **Why SEC2 rejects the scrub.** `0xbadf5620` across the SEC2 register window, `TRACEPC=0`. Was this caused by the dirty post-freeze GPU state, the `ga102`-on-GA106 asset mismatch, or something else? Not determined.
3. **Whether the unlock ever worked post-freeze.** ~~The log shows a hang, not a completed run; no successful post-freeze transaction exists in `loader.log`.~~ **Resolved by §15:** the 2026-11-16 14:17 IST boot ran `Boot0004` to completion (`loader.log` grew to 44,142 bytes); the 3645 ms hang was transient.
4. **Concurrency in the vision test.** The last tool call sent the same image three times to `/v1/chat/completions`. Whether the requests overlapped is not established.
5. **`min_tokens` change.** It was lowered 1024 → 768 four minutes before the freeze, apparently to get under the `prompt batch (1024)` limit. Whether 768 was already in effect for the fatal request is not proven.

---

## 13. Recommended next steps

### Immediate

1. Reboot into `0003` (rEFInd) and confirm the system comes up.
2. Confirm `efibootmgr` shows no `BootNext` after the first boot.
3. Decide on §10.1 (visible prompt) — recommended regardless.

### Before re-running the vision test

- Close Brave (source of the 06:47 allocation failure).
- Reduce engine footprint: `--max-context 32768`, `--conversation-cache-mib 512–2048`.
- Keep `vision.min_tokens` around 384–512 rather than 768–1024.
- Send **one** image request, not three.
- Monitor concurrently: `nvidia-smi dmon -s mu`, `free -m`, `dmesg -w`.

### Memory policy

`vm.overcommit_memory=1` + `vm.swappiness=1` with zram-only swap is aggressive for this workload. Consider `vm.overcommit_memory=0` and a higher swappiness, or add disk swap.

### If it recurs

- A/B test with stock GPU firmware (bypass nvunlock entirely) — **done 2026-11-22, see §16**; the unlock helped prefill by 14.4% but did not affect decode.
- Try the LTS kernel (`vmlinuz-linux-cachyos-lts`).
- RAM test (memtest86+) and PSU load test.
- Consider `tx-require-d0.txt` (abort before any GPU write on a non-D0 entry) and `tx-no-gsp-halt-gate.txt` (legacy path) as loader diagnostics.

---

## 14. Rollback

> **Historical procedure only.** This restores the pre-incident nvunlock-first order that §16
> deliberately demoted on 2026-11-22; `0007` (USB) is no longer a firmware entry. Do not run it
> now — use `pkexec efibootmgr -n 0004` for a one-shot unlock. Current manual order:
> `BootOrder: 0003,0005,0004,0006,0000`.

Restore the pre-incident boot order (as it was before 2026-11-16):

```bash
sudo efibootmgr -o 0004,0003,0005,0006,0007,0000
```

Re-arm the loader:

```bash
sudo mount -o remount,rw /mnt/esp3
sudo mv /mnt/esp3/i_know_what_i_am_doing.txt.disabled /mnt/esp3/i_know_what_i_am_doing.txt
sync && sudo mount -o remount,ro /mnt/esp3
```

If §10.1 was applied, restore the quiet flag the same way:

```bash
sudo mv /mnt/esp3/tx-quiet.txt.disabled /mnt/esp3/tx-quiet.txt
```

---

## 15. Re-enabling the automatic unlock — procedure and state (2026-11-16 14:10 IST)

§9.1 and §9.2 took the loader out of the automatic path to make the machine bootable again.
This section is the reverse operation, recorded because arming is a deliberate act, **not a
default**.

### When it is not needed

If the setup is done with the precautions in place — firmware assets matching the card, the OS
entry first in `BootOrder`, `tx-quiet.txt` absent so failures are visible, and the unlock used
one boot at a time via `BootNext` — the marker can stay absent indefinitely and the unlock
stays reachable from the firmware menu. Arming changes only whether the loader runs
*automatically* on every boot.

### Preconditions

1. **Asset/card match.** This partition carries `ga102` images while the GPU is a GA106
   (RTX 3060) — a real mismatch and worth knowing, but **not a blocker**: the same payload
   completed a transaction on 2026-11-16 14:17 IST (see the result below), which points to the
   earlier `0xbadf5620` hang being state-dependent (a dirty GPU after the freeze) rather than
   the assets being wrong for the card. Check what the assets are before arming.
2. **Escape known.** Firmware one-time boot menu (F12 on this board) — it never launches the
   loader. A rEFInd entry cannot help; rEFInd runs after nvunlock.
3. **Console visible.** `tx-quiet.txt` must be renamed, or a hang shows a blank screen with no
   banner, countdown or verdict (this is why §6 looked like a dead machine).
4. **Accept the failure mode.** A failed scrub hangs before rEFInd; recovery is power-off + F12.

### Steps, as executed

Mount read-only and inspect first — the filenames are the evidence:

```bash
pkexec bash -c 'mkdir -p /mnt/esp3; mount -o ro /dev/sda3 /mnt/esp3
  ls -l /mnt/esp3/*.txt /mnt/esp3/*.bin; cat /mnt/esp3/chain-target.txt'
```

Arm the marker and unsuppress the console (the `test` line aborts rather than arming twice):

```bash
pkexec bash -c '
  mountpoint -q /mnt/esp3 && umount /mnt/esp3
  mount /dev/sda3 /mnt/esp3
  cd /mnt/esp3
  test -f i_know_what_i_am_doing.txt.disabled || { echo "marker backup missing"; exit 1; }
  test ! -e i_know_what_i_am_doing.txt        || { echo "already armed"; exit 1; }
  mv i_know_what_i_am_doing.txt.disabled i_know_what_i_am_doing.txt
  [ -f tx-quiet.txt ] && mv tx-quiet.txt tx-quiet.txt.disabled
  sync; ls -l i_know_what_i_am_doing.txt* tx-quiet.txt*; cd /; umount /mnt/esp3'
```

Set a **one-shot** test boot, leaving `BootOrder` OS-first:

```bash
pkexec efibootmgr -n 0004
efibootmgr | head -3      # expect: BootNext: 0004, BootOrder: 0003,0005,…
```

`BootNext` clears itself after one boot. The removal flags (`-N`, `--delete-bootnext`) are
broken in this firmware's tooling (§9.3), so do not rely on them.

### On the next boot

Firmware → `Boot0004` → nvunlock banner, **armed** 3-second countdown (any key aborts with zero
GPU writes and falls through to the OS) → `\EFI\refind\refind_x64.efi`. Then read
`loader.log`: a completed transaction continues past 3645 ms; a repeat hang stops at the SEC2
scrub with `0xbadf5620`. If it hangs, power off and use F12.

### Making it permanent — only after a completed transaction

```bash
pkexec efibootmgr -o 0004,0003,0005,0006,0000     # add 0007 (USB) only if efibootmgr still lists it
```

### Result of the test boot — **verified working**

Boot at **2026-11-16 14:17 IST** went through `Boot0004` (`BootCurrent: 0004`) and `BootNext`
cleared itself. `loader.log` grew from 22,284 to **44,142 bytes** with a completed run that
passes the point where the previous boot stopped:

```
[  11114ms] INFO : loader::tx: FINAL: transaction complete, all DMA released
[  11138ms] INFO : loader: SELECTOR RESULT: transaction complete
[  11151ms] INFO : loader::tx: HANDOFF-OUT: … feat_plm=0xffffffff … pmcsr=0x0008 dstate=D0
[  11194ms] INFO : loader::chainload: PHASE: CHAIN
[  11206ms] INFO : loader::chainload: CHAIN-PRE: … StartImage the preloaded '\EFI\refind\refind_x64.efi'
```

So the freeze-induced hang at 3645 ms was **transient**, not a permanent failure of the loader
or of the GA102 payload on this GA106 card. The OS came up normally afterwards: no `Xid`, no
`NVRM` error, GPU idle at P8, 43 °C.

### State after the result

> **Superseded 2026-11-22 (§16):** this was the state after the 2026-11-16 test boot. The loader
> was then demoted to manual boot; current `BootOrder: 0003,0005,0004,0006,0000` (rEFInd first,
> `0004` one-shot only). Everything below describes 2026-11-16, not today's state.

- Marker still **armed**; `tx-quiet.txt` still renamed `.disabled` (the visible countdown is
  what makes the abort window usable — leave it that way).
- **Permanent boot order applied and verified 2026-11-16 14:20 IST:**
  `BootOrder: 0004,0003,0005,0006,0000` — nvunlock first, rEFInd second as the direct fallback,
  then the two UEFI OS entries and Windows. `0007` (USB) is absent from the firmware's entry
  list, so it is not in the order; add it if a rescue stick is registered again.
- The precaution from §13 still applies: a *future* hard freeze can leave the GPU dirty enough
  that this loader hangs again, and with it first in the order every boot would hang before
  rEFInd. Use F12 (or re-disarm, §14) after any unexplained freeze.
- Undo: §14.

## 16. A/B test — does the unlock benefit Qwen3.8-Flash-Next? (2026-11-22)

This closes the "if it recurs" A/B item in §13 and supplies the risk/benefit number
that the incident report lacked. Tested in OpenCode session
`ses_e0c7ccbfbffesm43ersyyipeoR` ("Strata session expert-streaming delays"),
2026-11-22 18:36–18:44 IST.

**Harness and controls.** `/tmp/opencode/bench_prefill.py`: 800-line synthetic prompt
with a unique prefix per run, `max_tokens=1`, timings read from
`/v1/status.last_timings`, first run of each arm discarded as warm-up. Four runs per
arm; ~26,28x tokens; `cache_n: 0` on every run (genuine full prefill, no parking
reuse). Identical model, script and engine arguments in both arms —
`--max-context 131072 --kv int8 --kv-resident 32768`, expert cache auto, 29.88 GiB
host arena at ~1.78 GiB/s, 1,912 MHz boost. The **only** variable was the boot path:

| Arm | Boot | run 1 / 2 / 3 ms/token | median ms/token | prefill tok/s | decode tok/s |
|---|---|---|---|---|---|
| A — unlock ON | `BootCurrent 0004` (loader ran) | 0.769 / 0.773 / 0.777 | **0.773** | 1,290 | 23.9–27.2 |
| B — unlock bypassed | `BootCurrent 0003` (`efibootmgr -n 0003`) | 0.879 / 0.884 / 0.887 | **0.884** | 1,131 | 23.8–26.8 |

Decode ranges above cover the three scored runs only; `flash_next.md` §7.1 quotes 23.1–27.2
for arm A because it includes the discarded 23.1 ms/token warm-up run.

Warm-ups were 0.775 (A) and 0.884 (B) ms/token; prompt times were 20.3 s (A) vs
23.2 s (B) for the same ~26k-token prompt. GPUs at the end: 1912 MHz / 7301 MT/s,
123 W (A) vs 153 W (B). Expert slots 3,928 (A) vs 3,919 (B) — effectively equal.

**Result: the unlock does benefit Flash-Next, but by 14.4% of prefill, not the 1.8×
of the GEMM microbenchmark.** B was 14.4% slower per prefill token (−12.4% prefill
throughput, +2.9 s per 26k prompt). The ranges (0.769–0.777 vs 0.879–0.887) do not
overlap and within-run spread was ±0.5%, so the difference is not noise. Decode was
unchanged, as predicted for a bandwidth-bound phase, and serves as the control. The
higher locked-state power draw at the same clock/frequency is consistent with the
locked tensor path doing more work per result. The small translation of the 1.8×
FP16 GEMM gain (26.9 → 46–51 TFLOPS in `~/nv-unlock-verify/verify.sh`) is consistent
with Strata's expert path being quantized MMVQ/dequant-heavy rather than dominated
by FP16-with-FP32-accumulate tensor GEMM.

**Decision and consequences for this incident report.** A 14.4% prefill gain is
roughly 4–5% of end-to-end wall time on long-context work (prefill was 28% of
request time in the earlier census). That is real but too small to justify an
automatic loader that has hung once at 3,645 ms before rEFInd (blank screen,
power-cycle + F12 required) and that carries GA102 firmware assets on this GA106
card. On 2026-11-22 the loader was therefore **demoted to manual**, not removed:

```
BootOrder: 0003,0005,0004,0006,0000     # rEFInd first
pkexec efibootmgr -n 0004               # one-shot unlock when wanted
```

Nothing was deleted; `0004` and `0006` remain selectable from the firmware menu.
The freeze cause itself is still unresolved (§12) — this test measures the unlock's
value, it does not prove the unlock caused or did not cause the 2026-11-16 freeze.
See `~/flash_next.md` §7.1/§9 for the full per-run table and the engine-side context.

---

## Appendix A — nvunlock partition (`/dev/sda3`, vfat) inventory

```
       27  chain-target.txt              ("\EFI\refind\refind_x64.efi")
       84  gsp_boot_desc_ga102.bin
    8,264  scrubber_ad10x.bin
   24,576  gsp_boot_ga102.bin
   22,284  loader.log
   61,256  booter_load_ga102.bin
   64,000  v67-ga102-four-plm.bin
   84,226,048  fwimage_ga102.bin
    4,096  fwsignature_ga102.bin
        2  i_know_what_i_am_doing.txt            → .disabled at freeze time; re-armed 2026-11-16 14:17 (§15)
        0  tx-quiet.txt                          (present at freeze time; renamed .disabled per §15)
  410,624  EFI\BOOT\BOOTX64.EFI                  (= nvunlock, md5 3c569b1a…)
  410,624  EFI\nvunlock\BOOTX64.EFI              (= nvunlock, md5 3c569b1a…)
```

## Appendix B — ESP (`/dev/sda1`, vfat) inventory (relevant)

```
  317,952  EFI\refind\refind_x64.efi            (= rEFInd, md5 d9e43947…)
  410,624  EFI\BOOT\BOOTX64.EFI                 (= rEFInd, md5 d9e43947…)
   36,550  EFI\refind\refind.conf
      461  refind_linux.conf
17,804,928  vmlinuz-linux-cachyos-lts
17,604,608  vmlinuz-linux-cachyos
19,760,299  initramfs-linux-cachyos.img
19,824,311  initramfs-linux-cachyos-lts.img
16,774,144  intel-ucode.img
```

`refind.conf`: `timeout 5`, `use_nvram false`, no `default_selection`; "NVIDIA Tensor Unlock (one-shot)" is a manual menu entry (line 752), not the default.

`refind_linux.conf`:

```
"Boot with standard options"  "quiet nowatchdog splash rw rootflags=subvol=/@ \
    root=UUID=f9032105-5b5a-4946-bea4-edcd1603611d lockdown=integrity \
    mem_sleep_default=s2idle intel_iommu=on"
```

## Appendix C — engine configuration at time of freeze

```
/mnt/llm/polystrata/strata-gemma4-qat-ud-q4_k_xl.json
  --max-context 131072
  --kv int8
  --conversation-cache-mib auto        (~8 GB for this Gemma 26B engine on 2026-11-16; see cross-doc note in §5.1)
  --vram-reserve-mib 512
  vision.gpu false
  vision.max_tokens 1024
  vision.min_tokens 768               (edited 07:05:34; was 1024)
```

Engine log: 2580 / 3840 experts resident in 8 GB VRAM.

## Appendix D — key paths

| Path | Purpose |
|---|---|
| `/sda3/loader.log` | nvunlock transaction log (ends 3645 ms) |
| `/sda3/i_know_what_i_am_doing.txt` | auto-arm marker (disabled at freeze; re-armed 2026-11-16 14:17 — §15) |
| `/sda3/tx-quiet.txt` | suppresses console output (present at freeze; `.disabled` since 2026-11-16 — §15) |
| `/sda3/chain-target.txt` | `\EFI\refind\refind_x64.efi` |
| `/sda1/EFI/refind/refind.conf` | rEFInd config |
| `/sda1/refind_linux.conf` | kernel cmdline |
| `/mnt/intel/@log/journal/` | systemd journal (boot 0 ends 07:06:37) |
| `/mnt/llm/polystrata-server.out` | server log (last line 07:05:53) |
| `/mnt/llm/polystrata/strata-gemma4-qat-ud-q4_k_xl.log` | engine log |
| `/mnt/intel/@home/subhasis/.local/share/opencode/opencode.db` | session DB (last tool call `running`) |
| `/mnt/intel/@home/subhasis/llmsetup-current.md` | setup notes (06:59) |
| `/mnt/intel/@home/subhasis/llmsetup-onepage.md` | setup notes (07:01) |

---

*End of report.*
