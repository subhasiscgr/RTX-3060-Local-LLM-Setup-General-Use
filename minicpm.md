# Dory2.0-4B on the VFIO GTX 970 — VM, adapter, and little-coder agent (formerly MiniCPM5-2B)

> **Current (2026-12-26).** **Sharp-MiniCPM5-2B is retired and removed.** The guest serves
> **Dory2.0-4B `BF16-SB-Q3_K_XL` with `dory2.recurrent_kv_cache_mode=last_loop`** as
> `/mnt/models/Dory2.0-4B-last_loop.gguf` (`dory2` architecture, `num_loops=3`, 2,535,025,888 B;
> sha256 `232b1e71be6fa361f1d4b17df7481e83891a90491da8f48021e11407ef9c6f44`). The stock
> `/opt/llama` binary cannot load `dory2`; the guest unit runs the fork
> `/root/llama-fork/build-cuda/bin/llama-server` (`v1.2.0-dev`, build 1, commit `957aeb2`) with
> `LD_LIBRARY_PATH=/root/llama-fork/build-cuda/bin`. Served at `-c 65536` with q8_0 KV, it uses
> **3,443 / 4,096 MiB** VRAM and answered normal chat plus a native `save_memory` tool call.
> The MiniCPM GGUF and its VM unit backups were deleted; see "Change log — 2026-12-26".
>
> **Little-coder** is the selected local agent; it registers the Dory model under provider
> **`llamacpp`** as **`NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf`** at
> `http://127.0.0.1:8081/v1` (`contextWindow=65536`, `recurrent_kv_cache_mode=last_loop`).
> **opencode-mem** uses the same VM endpoint as its memory LLM channel (`memoryProvider:
> "dory-vm"`, `/mnt/models/Dory2.0-4B-last_loop.gguf`). The selected agent remains
> little-coder (chosen over removed **atomic-agent** and **goose** because those agents had
> tool-call complications). `LITTLE_CODER_PERMISSION_MODE=accept-all` removes only
> little-coder's shell-whitelist restriction; **privilege escalation is pkexec-only, never
> `sudo`**, and other guards (read-before-edit, write-refuses-existing, sudo blocking, loop
> guards) remain. Parts below after the 2026-12-26 change log describe the retired MiniCPM
> setup and are kept as history unless stated otherwise.

## Why a VM for this card

The GTX 970 is the one card in this machine the host cannot drive itself:

- **The host kernel module refuses it.** The host runs NVIDIA's *open* kernel
  modules (620.73.04) for the RTX 3060. The open modules require the GSP (GPU
  System Processor), which only Turing-and-newer have, so `nvidia.ko` rejects
  GM204 outright ("does not include the required GPU System Processor").
- **The legacy proprietary driver can't go on the host either.** Maxwell's last
  driver branch is R580 (590+ dropped it). Installing it would mean a reboot,
  moving the 3060 off 620.x, and downgrading the module set that carries the
  resident agent runtime — all rejected: no host driver changes, one NVIDIA
  module set per host.
- **nouveau/NVK is not an inference path.** GM204 requires NVIDIA-signed
  firmware; only the ACR loader and GR (graphics) firmware were ever released —
  the PMU firmware needed for reclocking never was — so nouveau is pinned to
  base clocks: compute runs on hardware, but with no clock control, no fp16,
  no cooperative matrix. Display-grade, not inference-grade.

So the card gets its own kernel: VFIO passthrough of `0000:06:00.0/.1` (IOMMU
group 19 contains exactly these two devices) to a minimal headless Debian 13
guest, which runs the official proprietary driver 580.126.09 and CUDA 12.4 for
sm_52. The host driver stack stays untouched; the 3060 and the agent runtime
keep running through bind and boot; binding is the only privileged step. Full
measured history of all three routes: `~/gtx_970.md`.

## Architecture

```
agent / CLI  ──HTTP──>  llama-adapter.py  (host, 127.0.0.1:8081)
                         │  systemd --user llama-adapter.service
                         │  pkexec bind-gpu.sh  (vfio-pci bind)
                         │  systemctl --user start/stop llama-vm.service
                         ▼
                     QEMU/KVM guest  (-m 2646 -smp 2, VFIO GTX 970)
                         │  hostfwd 2222 -> guest sshd (management)
                         │  hostfwd 8080 -> guest llama-server:8080
                         ▼
                     /root/llama-fork/build-cuda/bin/llama-server
                         │  Dory2.0-4B last_loop, -c 65536, q8_0 KV
                         │  -ngl 99, flash-attn on
                         ▼
                     GTX 970 4 GB (3443 MiB used at -c 65536)
```

The agent only needs `http://127.0.0.1:8081`. The adapter owns GPU binding, VM
lifecycle, model warm-up, release, and HTTP proxying.

## Hardware / allocation

| resource | allocation | notes |
|---|---|---|
| host | i5-11400, 12 threads, 46 GiB RAM, CachyOS | 12 cores total |
| guest RAM | **2646 MiB** (`-m 2646` → 2.50 GiB MemTotal, 2559 MiB usable) | raised from 2560 MiB on 2026-12-02; ~85 MiB firmware/kernel reservation; QEMU RSS ~2.7 GiB when running |
| guest CPU | **2 vCPU** (`-smp 2`, `-cpu host`, KVM) | llama-server runs `-t 2`; decode is GPU-bound |
| root disk | `disk.qcow2`: 5.56 GiB virtual, ~3.7 GiB allocated | single GPT partition, ext4, `discard=unmap` |
| scratch disk | removed (`work.qcow2` deleted 2026-12-01) | guest has only `/dev/vda1` |
| GPU | GTX 970 GM204, sm_52, 4096 MiB (4030 MiB seen by CUDA) | PCIe link is **x4** (max x16), so no CPU offload |
| guest OS | Debian 13, kernel `6.12.118+deb13-amd64` | direct kernel boot (no GRUB/UEFI vars) |
| driver | NVIDIA 580.126.09 | `nvidia.ko`, `nvidia_uvm.ko` |
| llama.cpp | fork `v1.2.0-dev` (build 1, commit `957aeb2`, branch `nemotron-academia`) at `/root/llama-fork/build-cuda/bin/llama-server` | `dory2` + `last_loop` support; stock `/opt/llama` b12845 rejects `dory2`; guest CUDA toolchain is the retained CUDA 12.4.131 / sm_52 setup |

## Model and server

| | |
|---|---|
| file | `/mnt/models/Dory2.0-4B-last_loop.gguf` (~2.36 GiB; 2,535,025,888 bytes) on the models disk |
| sha256 | `232b1e71be6fa361f1d4b17df7481e83891a90491da8f48021e11407ef9c6f44` |
| source | `nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF` (`BF16-SB-Q3_K_XL`), saved with corrected `last_loop` KV metadata |
| architecture | `dory2`; 4B-class looped model; GGUF `block_count 52`, `num_loops 3`, native `context_length 262144` |
| KV mode | `dory2.recurrent_kv_cache_mode=last_loop`: attention KV shared across repeated loops; GDP/convolution recurrent state remains per-loop |
| quantization | BF16-SB-Q3_K_XL; K/V `q8_0` at `-c 65536` |

Live unit (`/etc/systemd/system/llama-server.service`, enabled):

```ini
[Unit]
Description=llama.cpp server (Dory2.0-4B BF16-SB-Q3_K_XL last_loop, GTX 970)
After=network.target
[Service]
Environment=LD_LIBRARY_PATH=/root/llama-fork/build-cuda/bin
Type=simple
ExecStart=/root/llama-fork/build-cuda/bin/llama-server \
  -m /mnt/models/Dory2.0-4B-last_loop.gguf \
  --host 0.0.0.0 --port 8080 \
  -ngl 99 -np 1 -c 65536 -t 2 \
  --cache-type-k q8_0 --cache-type-v q8_0 --flash-attn on \
  --no-mmproj --no-webui \
  --repeat-penalty 1.10 --repeat-last-n 256 \
  --presence-penalty 0.10 \
  --dry-multiplier 0.8 --dry-base 1.75 --dry-allowed-length 2 \
  --dry-penalty-last-n 256
Restart=on-failure
RestartSec=3
```

Hard rules embedded in that configuration:

- **Use the fork binary for `dory2`.** Stock `/opt/llama/bin/llama-server` fails with
  `unknown model architecture: 'dory2'`; `/root/llama-fork/build-cuda/bin/llama-server`
  supplies the architecture. Keep `LD_LIBRARY_PATH=/root/llama-fork/build-cuda/bin` so its
  matching shared libraries load.
- **`last_loop` metadata must be structurally correct; the GGUF needs to be rebuilt.**
  To change `per_loop`→`last_loop`, rebuild/re-package the GGUF with correct metadata
  length and alignment (or use the corrected aligned file with the recorded sha256). A naive in-place
  string edit grows the GGUF by one byte and misaligns tensor data, making the server emit
  reserved token 38 (`<SPECIAL_38>`) instead of text. The working file preserves the original
  tensor data at offset 7,931,872.
- **All 99 layers on GPU; no CPU offload.** The x4 PCIe link would cost far more
  than the GTX 970's slow 512 MB tail.
- **No `-nkvo`.** In this build `offload_kqv` means "KQV ops (including the KV
  cache) on GPU"; the default is ON. `-nkvo` would put KV in host RAM.
- **`--fit on` is harmless here** because `-ngl 99` makes fit abort
  (`fit.cpp:550` throws "n_gpu_layers already set by user"), so it cannot inject
  its CPU `tensor_buft_overrides`.
- **q8 KV forces flash attention**: without `-fa on` the build errors with
  `quantized V cache requires flash_attn to be enabled`. `-fa on` is fine on
  sm_52 (only *quantized* FA needs sm_86+).
- **CUDA graphs on (2026-12-02).** `GGML_CUDA_DISABLE_GRAPHS=1` was removed; it
  cost ~3× prompt throughput. Re-add only if graphs prove unstable.
- No `--spec-draft-*` (drafting off), `--no-mmproj` (vision off), no web UI.

## Context and performance

**Currently served: Dory2.0-4B `last_loop` at `-c 65536`.** Guest `nvidia-smi` showed
**3,443 / 4,096 MiB** used after load; served `n_ctx=65536`; native model context is 262,144.
Little-coder reads live `/props`, falling back to its configured `contextWindow` (65536).
Verified through host adapter `:8081`: normal chat completion (`OK`), a native
`save_memory` tool call, and `little-coder --list-models`. Observed decode is ~14–15 tok/s
with q8_0 KV; no full Dory benchmark set has been recorded yet. The Q5 measurements below
are **historical MiniCPM5-2B** data, not Dory.

### Context and performance — historical Q5 measurements

`-c` is **capacity** allocated up front; it does not change speed for a short
prompt. Depth `d` (tokens actually cached when generation starts) is what costs
decode time. With `-np 1`, measured VRAM is linear: `2031 MiB + 22 KiB × ctx`.

| `-c` | VRAM | inside fast 3.5 GiB pool? |
|---|---|---|
| **16384 (served)** | **2383 MiB (2484 measured)** | **yes, ~1.1 GiB margin** |
| 32768 | 2735 MiB | yes |
| 49152 | 3087 MiB | yes |
| 65536 (previous) | 3439 MiB | yes, 145 MiB margin inside the pool |
| 73728 | 3615 MiB | first size that enters the slow tail |
| 98304 | 4143 MiB | does not fit |

Decode speed vs actual depth (same flags, all layers on GPU):

| depth | 0 | 2k | 8k | 16k | 32k | 65k |
|---|---|---|---|---|---|---|
| t/s | 23.55 | 19.70 | 16.74 | 14.01 | 10.64 | 6.88 |

`llama-bench -ngl 99 -pg "512,128"`, build 12845: pp512 **302.23 t/s**,
tg128 **23.52 ± 0.99 t/s**, mixed pp512+tg128 **79.34 t/s**. End-to-end through
the adapter: ~24 t/s decode, ~40 t/s prompt for a short prompt.

Host RAM while running: QEMU RSS ~2.7 GiB (its whole allocation is backed);
guest llama-server RSS ~1.0 GiB steady, **VmHWM 2 187 412 kB (≈ 2.09 GiB) peak
during prompt processing** (not just model load); guest page cache ~1.6 GiB is
the mmap'd GGUF. No swap. That peak is what made the 2560 MiB guest OOM.

## Change log — 2026-12-26: Sharp-MiniCPM5-2B → Dory2.0-4B (`last_loop` KV)

The GTX 970 guest and host client configuration moved permanently to Dory2.0-4B, a looped
model running with `last_loop` attention KV. MiniCPM5-2B is retired.

| area | change |
|---|---|
| guest `/mnt/models` | `Sharp-MiniCPM5-2B-Q6_K_XL.gguf` (2,198,473,312 B) deleted; only `Dory2.0-4B-last_loop.gguf` (2,535,025,888 B) remains |
| GGUF fix | source `NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf` declared `per_loop`; a corrected aligned copy sets `last_loop` (string length 8→9, metadata shifted, original tensor data preserved at offset 7,931,872). **Changing this metadata requires rebuilding/re-packing the GGUF with aligned offsets; do not hand-edit it in place.** The malformed naive 1-byte edit emitted token 38 and was discarded |
| guest unit | `ExecStart` → `/root/llama-fork/build-cuda/bin/llama-server`, `LD_LIBRARY_PATH=/root/llama-fork/build-cuda/bin`, `-m /mnt/models/Dory2.0-4B-last_loop.gguf`; stock `/opt/llama` cannot load `dory2`. MiniCPM unit backups deleted |
| host little-coder | `~/.config/little-coder/models.json`: default `llamacpp/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf`, `contextWindow=65536`, `maxTokens=4096`, `recurrent_kv_cache_mode=last_loop`; MiniCPM entry removed. `~/.pi/agent/settings.json` defaults to Dory |
| `opencode-mem` | provider `dory-vm`, model `/mnt/models/Dory2.0-4B-last_loop.gguf`, API `http://127.0.0.1:8081/v1`, `memoryExtraParams` sets `enable_thinking:false` and `max_tokens:1024`; stale MiniCPM references removed |
| host routing | `plugins/polystrata/index.ts` obsolete `minicpm` provider constant/function/branches removed |
| verified | guest and host `:8081` chat returned real content (`OK`), native tool call succeeded, `llama-server` active/healthy, `little-coder --list-models` showed Dory at 65.5K |

## Change log — 2026-12-02 (evening): why "simple" questions took minutes

### Symptom

A trivial question to the `qwen-4b` agent could take 4–9 minutes. Session
`NVIDIA NIM endpoints` (`ses_dc8dec635ffeQmPUvZ9UZDtocf`) recorded:

| prompt tokens | time to first token | effective prompt speed |
|---|---|---|
| 11,553 | 232 s | ~50 t/s |
| 22,859 | 378 s | ~60 t/s |
| 33,516 | 528 s | 63.5 t/s |

Decode was 11 t/s. The GPU was at 100 % utilisation with all 99 layers
offloaded, so the VM, the VFIO passthrough and the adapter were not the
bottleneck.

### Root cause

Two compounding factors:

1. **`GGML_CUDA_DISABLE_GRAPHS=1` in the serving unit.** CUDA graphs were off
   for the server only. `llama-bench` (run without that variable) had measured
   **302 t/s pp512**; the server did **~94 t/s** at 2 K depth. That ~3× gap is
   kernel-launch overhead on the old Maxwell card, and it was the dominant
   cause.
2. **`-c 65536`.** It allocated 3439 MiB of VRAM (3540 MiB measured with the
   CUDA context), leaving the 4 GB card at the edge of its fast 3.5 GiB pool.
   It also let sessions grow to 33 K tokens; at ~64 t/s a 33 K prompt costs
   ~520 s before the first token.

The agent's ~11.5 K-token baseline (tool definitions + `AGENTS.md`) made even
the first question pay for 11.5 K tokens of prompt processing.

### Changes

| file | change |
|---|---|
| guest `/etc/systemd/system/llama-server.service` | `-c 65536` → `-c 16384`; removed `Environment=GGML_CUDA_DISABLE_GRAPHS=1` |
| `~/.config/opencode/agents/qwen-4b.md` | system-prompt body deleted; frontmatter kept |
| backups | `llama-server.service.bak.2026-12-02-155931`, `qwen-4b.md.bak.2026-12-02-212930` |

The agent body was only ~550 of the ~11.5 K floor; the rest is tool
definitions and `AGENTS.md`, so deleting it is a small win.

### Result (same card, same model, after restart)

| metric | before (64 K, graphs off) | after (16 K, graphs on) |
|---|---|---|
| VRAM used | 3540 MiB | **2484 MiB** |
| prompt eval, ~4 K prompt | ~94 t/s at 2 K depth | **239.1 t/s** (4,017 tok / 16.8 s) |
| prompt eval, ~13 K prompt | ~64 t/s at 33 K depth | **222.5 t/s** (12,896 tok / 58.0 s) |
| decode, ~13 K depth | — | 14.8 t/s |
| GPU power at 100 % util | 90 W | 113 W |

The changes were applied together, so the split is inferred, not A/B-tested:
the graphs change accounts for most of the prompt-processing gain, while the
context cut frees ~1.1 GiB of VRAM and caps the worst-case prompt at 16 K.
Decode is depth-driven (see the table above) and unchanged per depth; the 16 K
cap keeps it at ≥14 t/s instead of ~11 t/s at 33 K.

### Caveats / follow-ups

- **`opencode.json` still advertises `limit.context: 65536`** for `qwen4b`.
  With the server at 16384, OpenCode can build a prompt larger than the server
  accepts; the server logs `request (N tokens) exceeds the available context
  size (16384 tokens)`. Set `limit.context` to `16384` to match.
- The existing 33 K-token `NVIDIA NIM endpoints` session cannot continue at
  16 K; compact it or start a new session.
- `-np 1` still serialises requests; a long prompt blocks others.
- If CUDA graphs prove unstable, re-add `Environment=GGML_CUDA_DISABLE_GRAPHS=1`
  and expect the old ~3× slower prompt processing.

## Change log — 2026-12-04: Qwen3.5-4B → Sharp-MiniCPM5-2B

The appliance was switched to a single MiniCPM5-2B model at a 64 K context with q8 K/V.

| file | change |
|---|---|
| guest `/opt/llama/models/` | `Qwen3.5-4B-UD-IQ3_XXS.gguf` deleted (1.815 GiB) |
| guest `/etc/fstab` | added `LABEL=models /mnt/models ext4 rw,relatime,discard 0 2` |
| guest `/etc/systemd/system/llama-server.service` | model → `/mnt/models/Sharp-MiniCPM5-2B-Q5_K_XL.gguf`; `-c 16384` → `-c 65536`; K/V stay `q8_0`; backup `…bak.<ts>` |
| host `vms/boot.sh` | added `-drive file=…/models.qcow2` (8 GiB, ext4, `/dev/vdb`) so models never consume the 5.56 GiB root |
| host `vms/models.qcow2` | new 8 GiB qcow2, holds the 1.76 GiB GGUF |
| host `vms/disk.qcow2` | **backed up** to `disk.qcow2.bak.20261204-181732` before any guest change |
| `~/.config/opencode/opencode.json` | `providers.qwen4b` removed; `providers.minicpm` added (`minicpm/sharp-minicpm5-2b-q5_k_xl`, context 65536, adapter :8081); backup `opencode.json.bak.<ts>` |
| `~/.config/opencode/agents/qwen-4b.md` | → `agents/secondary.md`, model repointed to `minicpm/sharp-minicpm5-2b-q5_k_xl` |
| `plugins/polystrata/index.ts` | `QWEN4B_PROVIDER` `"qwen4b"` → `"minicpm"` so the co-resident rule still matches |

Result: `n_ctx_slot = 65536`, VRAM **3269 / 4096 MiB** at idle, server listening on
:8080. The 64 K q8 KV fits the 4 GB card with ~800 MiB headroom.

## The guest OOM — precise cause

**System RAM must also be able to hold the model while it loads into VRAM.** The
GGUF is mmap'd from the guest's page cache and read into VRAM at start-up, so the
guest needs enough RAM for the whole file plus the driver's host allocations on top
of the model's steady-state footprint — not just enough for the model once it is
resident on the GPU. With a 1.8 GiB GGUF and a 2.5 GiB guest this is the margin that
makes the difference between a clean load and an OOM kill mid-load.

`llama-server` was OOM-killed twice on 2026-12-02, both times mid-request. A kill
truncates the SSE stream with no `finish_reason`, so from the client it looks
like "generation stopped" rather than an error.

| when (UTC) | `-c` | victim | state at kill |
|---|---|---|---|
| 11:11:15 | 65536 | pid 508, task 625 | `n_tokens = 17890`, 359 s uptime |
| 11:57:22 | 32768 | pid 503 | `anon-rss 2099104 kB`, 361 s uptime |

systemd logs `A process of this unit has been killed by the OOM killer` →
`Failed with result 'oom-kill'`; `Restart=on-failure` brings the server back in
3 s. Both times the kernel stack is identical:

```
llama-server invoked oom-killer: gfp_mask=0x140dc2(GFP_HIGHUSER|__GFP_COMP|__GFP_ZERO)
  do_anonymous_page            ← faulting in a fresh anonymous page
  __get_user_pages
  __gup_longterm_locked
  pin_user_pages
  os_lock_user_pages [nvidia]
  _nv000732rm [nvidia] → rm_ioctl [nvidia] → nvidia_unlocked_ioctl
```

That is the NVIDIA resource manager **pinning user pages** for a userspace
ioctl — the `cudaHostAlloc` / `cudaHostRegister` path, reached from
`ggml_cuda_host_malloc` / `ggml_backend_cuda_host_buffer_type_alloc_buffer`
(both symbols exist in the guest's `libggml-cuda.so.1`). The driver was locking
a **host** buffer; no VRAM allocation was involved.

Why it is fatal here:

- MemTotal was 2474 MiB (`-m 2560`) with **no swap**.
- At the kill `llama-server` held `anon-rss ≈ 2.00 GiB`; MemAvailable was
  measured at **20 164 kB** while a ~30 k-token prompt was being evaluated.
- Pinned pages are unreclaimable, so the allocation cannot be satisfied by
  reclaim and the OOM killer picks the allocating process.

What it is **not**:

- **Not VRAM.** With `-c 65536`, `nvidia-smi` showed 3540 / 4096 MiB used and
  the allocation had already succeeded; the 512 MiB slow tail was still free.
- **Not the KV cache.** KV is in VRAM (`offload_kqv` default ON; no `-nkvo`).
  At `-c 32768` VRAM was 2735 MiB while host RSS was ~1.0 GiB — the reverse of
  KV-in-host.
- **Not the host buffer's size.** That buffer is bounded by the boundary
  tensors (token IDs + logits + mask) and is ~1 MB here. The ~2.09 GiB peak is
  the CUDA driver's host allocations/workspaces plus the mmap'd GGUF page cache.

**Context is the wrong lever — for the OOM.** Cutting `-c` 65536→32768 took
VRAM from 3439 to 2735 MiB but added zero host RAM, and the OOM recurred 361 s
into the next big prompt. The OOM fix is the guest RAM increase, not `-c`.
(Context was later cut to 16384 for latency and VRAM headroom — see the change
log — which also lowers the peak prompt size.)

Applied 2026-12-02: guest RAM `-m 2560` → `-m 2646` (MemTotal 2.50 GiB, 2559 MiB
usable; `boot.sh:19`). Not yet applied: `GGML_CUDA_NO_PINNED=1` in the guest
unit, which forces pageable host buffers and removes this exact pin path at the
cost of slower host↔device copies. Real headroom (4–6 GiB guest) remains the
durable fix.

## Adapter

Script: `/home/subhasis/hwbench/vms/llama-adapter.py` (stdlib only).
Unit: `~/.config/systemd/user/llama-adapter.service` (**enabled**, always on).
VM unit: `~/.config/systemd/user/llama-vm.service` (on demand, not enabled).
Keeping them separate means restarting the adapter does not kill the VM.

| endpoint | behavior |
|---|---|
| `POST /v1/chat/completions`, `/completion`, `/v1/models`, etc. | ensure ready, then proxy to guest:8080 (SSE streamed line by line) |
| `GET /_adapter/status` | read-only state; never boots, never resets idle timer |
| `GET /_adapter/start` | force bind + boot + warm |
| `GET /_adapter/release` | guest `systemctl poweroff`, then stop `llama-vm.service` |

`LLAMA_ADAPTER_IDLE_S=3600` (in the adapter unit) releases the VM after 1 h without
real traffic. Current status is `vm_running: true`, `guest_healthy: true`; Dory chat
goes through `:8081` and the adapter warm-up uses `enable_thinking:false`.

Historical MiniCPM lifecycle measurements (same adapter): cold start with GPU unbound
and VM off **~9.7–12.8 s**; explicit release **~2.6 s**; warm completion **~0.6 s**;
SSE stream terminates correctly. Dory cold/warm timings have not been separately
benchmarked.

## GPU binding / privileges

The only root operation is `vms/bind-gpu.sh`: `modprobe vfio-pci`, unbind
`0000:06:00.0/.1` from their current drivers, set `driver_override`, bind to
vfio-pci, and `chown` `/dev/vfio/19` to uid 1000. The adapter invokes it through
**one** `pkexec` call with a fixed program path.

`/etc/polkit-1/rules.d/40-llama-vm-bind.rules` grants `polkit.Result.YES` for
exactly that program and local user `subhasis`. It sorts before the broad
`49-agent-exec.rules`, which returns `AUTH_ADMIN_KEEP` for all other pkexec
calls. No `sudo`, no password, no stored credential. Do not retry a dismissed
polkit dialog (pam_faillock deny=3).

## Agent choice: little-coder, not atomic-agent or goose

**Little-coder** is the selected local coding agent. It was chosen over
**atomic-agent** and **goose** due to complications with tool calls. This is not
merely a provider swap inside another agent: Atomic Agent and Goose installs
were removed.

- **Atomic Agent removed:** `~/.local/bin/atomic-agent`, `atag`, `~/.atomic-agent`;
  `~/.config/Atomic Agent`, `~/.config/chat.atomic.app`, `~/.atomic-agent-install-id`;
  `~/.local/share/Atomic Chat`, `~/.local/share/chat.atomic.app`,
  `~/.local/share/atomic-managed-runtimes`, related Atomic Chat launcher; no
  running process, service, or active reference remained.
- **Goose removed:** `~/.local/bin/goose`; `~/.config/goose`; `~/.local/share/goose`;
  `~/.local/state/goose`. No active OpenCode reference or process remained.
- **Little-coder registered model:** `llamacpp/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf`;
  `~/.config/little-coder/models.json`, `baseUrl=http://127.0.0.1:8081/v1`,
  `id` `NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf`, `contextWindow=65536`,
  `maxTokens=4096`, text in/out, `reasoning=false`, `recurrent_kv_cache_mode=last_loop`,
  zero local cost.
- **Pi persisted selection:** `~/.pi/agent/settings.json`,
  `defaultProvider=llamacpp`, `defaultModel` `NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf`.
- **System prompt source:** little-coder `AGENTS.md`, passed as `--system-prompt`;
  **verbatim current effective prompt appended at the end**. The launcher adds
  `Current working directory`. `--no-context-files` prevents project
  AGENTS/CLAUDE context files from overriding this prompt; per-turn injected
  skill/evidence/search messages are separate, not rewrites of the base system.
- **Current little-coder configuration:** `LITTLE_CODER_PERMISSION_MODE=accept-all`
  in `~/.config/fish/config.fish` and
  `~/.config/environment.d/90-little-coder.conf`. `pkexec-policy` user extension
  sets accept-all only when unset, checks for pkexec-only instructions, and
  mechanically refuses `sudo`. Existing `permission-gate` in accept-all mode
  returns before `isSafeBash`, `SAFE_PREFIXES`, shell-write restrictions imposed
  by permission-gate, or permission confirmations; **shell whitelist restriction
  is removed for these sessions**. User can explicitly launch with
  `LITTLE_CODER_PERMISSION_MODE=manual` or `=auto` per session. Other mechanical
  guards remain: read-before-edit, write-refuses-existing, write-guard,
  sudo blocking, output-parser, loop guards where applicable; none means tools
  are guaranteed correct, only restrictions imposed by permission-gate are not.
- **pkexec-only rules:** never run `sudo`; no password in command/pipe/file/reply;
  root uses one checked `pkexec /usr/bin/bash -c '...'` with absolute paths,
  sanitized environment, `--keep-cwd`, explicit variables as needed. Pkexec uses
  polkit and forwards/chooses user-facing authentication; it is not passwordless.
  Do not infer authorization status from missing output; distinguish pkexec
  dismissal/unauthorized (126/127) from PROGRAM output/status. If pkexec is
  dismissed or not authorized, stop; no retry, sudo, ssh-root, or helper.
  Package checks and `pkexec` usage must not replace pkexec's own user approval.
- `sensors` / `lm_sensors` on CachyOS needs no root; check `command -v sensors`,
  `pacman -Q lm_sensors`, `pacman -Si lm_sensors` before installing.

## OpenCode integration

OpenCode's interactive session is not wired directly to the GTX 970 guest model.
**opencode-mem** is the active consumer: provider `dory-vm`, protocol `openai-chat`,
`apiUrl`/`memoryApiUrl` `http://127.0.0.1:8081/v1`, `memoryModel`
`/mnt/models/Dory2.0-4B-last_loop.gguf`, `memoryApiKey: "local-vm-no-auth"`, and
`memoryExtraParams: {"chat_template_kwargs":{"enable_thinking":false},"max_tokens":1024}`.
The `mem-gatekeeper.service` on `127.0.0.1:8092` is installed/enabled; the live
`opencode-mem.jsonc` currently points directly at `:8081`, so the gate is bypassed
until its two URL keys are pointed at `:8092`.

Legacy MiniCPM entries remain removed: `providers.minicpm` and `agents/secondary.md`
were retired earlier, and `opencode models` / `opencode debug agents` showed no `minicpm`
or `secondary`. Old timestamps backups and entries in historical change logs are not
active configuration. PolyStrata's obsolete `minicpm` provider branches were removed on
2026-12-26.

---

## Quick reference

```sh
# state / manual lifecycle
curl -s http://127.0.0.1:8081/_adapter/status
curl -s http://127.0.0.1:8081/_adapter/start
curl -s http://127.0.0.1:8081/_adapter/release

# direct completion (thinking off and output capped for the single-slot server)
curl http://127.0.0.1:8081/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"/mnt/models/Dory2.0-4B-last_loop.gguf","messages":[{"role":"user","content":"hi"}],"chat_template_kwargs":{"enable_thinking":false},"max_tokens":128}'

# logs
journalctl --user -u llama-adapter.service --no-pager
journalctl --user -u llama-vm.service --no-pager
journalctl --user -u llama-server.service --no-pager   # inside guest via ssh -p 2222

# one-off little-coder run
little-coder --model llamacpp/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16-SB-Q3_K_XL.gguf -p "..."

# service control
systemctl --user restart llama-adapter.service   # VM survives
systemctl --user restart llama-vm.service        # cold reboot of the guest
```

## Gotchas and maintenance

- The VM is off by default; the adapter boots it on the first request. The GPU
  stays bound to vfio-pci after release (no RAM cost, faster next boot).
- Guest 9p shares, `/mnt/work`, `work.qcow2`, and `guest_setup.sh` were removed.
  The kernel still contains `9p.ko` from the earlier repair, but it is unused.
- `backup/` images reference `../debian-13-nocloud-amd64.qcow2` through a symlink
  `backup/debian-13-nocloud-amd64.qcow2`; don't delete the base image without
  flattening those backups first.
- Build inputs (CUDA debs, source, driver runfile) remain on the host in
  `~/hwbench/gpu9p/build-archive/` and `~/hwbench/gpu9p/driver/`; the guest has
  no compiler. Details are in `~/hwbench/vms/README-headless-llama.md`.
- Do not use `pkill -f` from an agent shell — the pattern can match the caller's
  own command line. Track PIDs instead.
- **Dory2.0-4B runtime:** the guest unit must run `/root/llama-fork/build-cuda/bin/llama-server`
  with `LD_LIBRARY_PATH=/root/llama-fork/build-cuda/bin`; `/opt/llama` cannot load `dory2`.
  **The GGUF needs to be rebuilt** to change metadata safely — do not hand-edit GGUF metadata
  strings in place; use a rebuilt/re-packed aligned `last_loop` GGUF with the recorded sha256.
  A shifted GGUF emits token 38 instead of text.
- `/dev/nbd0` was wedged in earlier work; use fresh indices if attaching images.
- TypeScript validation: `tsc` is not installed and `node --check` does not strip
  TS types; plugin changes were validated by `opencode reload` and the live
  plugin-load log line.

## Appendix — nvdriver may eventually remove the need for this VM

The VM exists only because no host driver can drive GM204: the open kernel modules
need a GSP that Maxwell lacks, the legacy R580 branch can't be installed beside the
3060's 620.x stack, and nouveau has no PMU firmware for reclocking (see "Why a VM
for this card").

The clean-room `nvdriver` (`nvidia_rs.ko`, `~/hwbench/nvdriver`) targets exactly this
gap: one driver covering pre-GSP Maxwell/Pascal/Volta alongside GSP-RM parts. As of
2026-12-04, on this host:

- **Ampere (3060) works today** — GSP-RM boots, CUDA contexts are created, and
  performance is at stock parity (fp16 47.46 TFLOPS with the UEFI tensor unlock,
  pp512 3397 tok/s, tg128 94.6 tok/s). It is the host's default driver.
- **Maxwell (970) does not yet** — the module loads, loads `gm20x.fw`, and NVML
  reports the card, but `cuCtxCreate` returns 801 because the per-context
  USERD/memory path is wired only for GP100/GP104 (`rmapi_node.c:4364`). Maxwell is
  HAL-complete and offline-verified, not silicon-ready.

If nvdriver reaches parity on GM204, the 970 could run on the host like the 3060
does now, and this appliance would collapse to a plain `llama-server` unit — no QEMU,
no VFIO bind, no adapter, no 2.5 GiB guest RAM ceiling. The `nv-uefi-unlocker` is
orthogonal and would keep working (it is a UEFI-time loader and only touches the
3060). Until then, the VM remains the only inference path for this card. Evidence and
the full test matrix are in `~/hwbench/nvdriver/RESULTS.md` and
`~/nvdriver_maxwell.md`.


---

## Appendix — little-coder system prompt reference

The full verbatim system prompt for little-coder (v1.20.0; captured while `Sharp-MiniCPM5-2B-Q6_K_XL.gguf` was the model) is captured in **`llmsetup-agent-prompts.md` → Part 3**. That file is the single source of truth for external agent prompts; the prompt is independent of the current Dory model, and this document only retains the pointer.

Key little-coder rules relevant to this appliance:

- **Privilege escalation: pkexec only** — never `sudo`; no password in command/pipe/file; one checked `pkexec /usr/bin/bash -c '...'` call for root work.
- **Non-interactive yay (AUR helper) on Arch/CachyOS** — Yay prompts at least 4 times by default (cleanBuild, diff, edit, confirm). **Always run with:**
  - `yay -S --needed --noconfirm --answerclean None --answerdiff None --answeredit None --noprovides <package>`
  - Or persist once: `yay --save --answerclean None --answerdiff None --answeredit None --nocleanmenu --nodiffmenu --noeditmenu` then just `yay -S --needed --noconfirm --noprovides <package>`
  - **Never pipe `tail`/`head`/`grep` into yay** — they close stdin and cause `EOF` at the first menu.
  - **Never run yay as root** (yay warns against it); run as the normal user. Root installs via `pacman` only.
- **Runtime invariants** — `write` refuses existing files (use `edit`), `edit` refuses unread files (read first), tool names are case-sensitive, default `bash` timeout 30s (120–300 for slow commands).
- **Search before you deliberate** — mandatory `websearch` before multiple thinking turns or after two failed tool calls.
- **Per-turn context augmentation** — tool skill cards and algorithm cheat sheets injected after each message, not in the base prompt.