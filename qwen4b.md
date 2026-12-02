# Qwen3.5-4B on the VFIO GTX 970 — VM, adapter, and OpenCode agent

Documented 2026-12-01. This is the small appliance that replaced the earlier
`qwen2.5-0.5b` guest: one Qwen3.5-4B IQ3_XXS model, one headless llama.cpp
server, reached through a host-side adapter. No drafting, no vision, no web UI.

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
                     QEMU/KVM guest  (-m 2560 -smp 2, VFIO GTX 970)
                         │  hostfwd 2222 -> guest sshd (management)
                         │  hostfwd 8080 -> guest llama-server:8080
                         ▼
                     /opt/llama/bin/llama-server
                         │  -ngl 99, q8 KV, flash-attn on
                         ▼
                     GTX 970 4 GB (3439 MiB used at -c 65536)
```

The agent only needs `http://127.0.0.1:8081`. The adapter owns GPU binding, VM
lifecycle, model warm-up, release, and HTTP proxying.

## Hardware / allocation

| resource | allocation | notes |
|---|---|---|
| host | i5-11400, 12 threads, 46 GiB RAM, CachyOS | 12 cores total |
| guest RAM | **2560 MiB** (`-m 2560`) | ~2.6 GiB host RSS when running; baseline host used 3.8 → 6.4 GiB |
| guest CPU | **2 vCPU** (`-smp 2`, `-cpu host`, KVM) | llama-server runs `-t 2`; decode is GPU-bound |
| root disk | `disk.qcow2`: 5.56 GiB virtual, ~3.7 GiB allocated | single GPT partition, ext4, `discard=unmap` |
| scratch disk | removed (`work.qcow2` deleted 2026-12-01) | guest has only `/dev/vda1` |
| GPU | GTX 970 GM204, sm_52, 4096 MiB (4030 MiB seen by CUDA) | PCIe link is **x4** (max x16), so no CPU offload |
| guest OS | Debian 13, kernel `6.12.118+deb13-amd64` | direct kernel boot (no GRUB/UEFI vars) |
| driver | NVIDIA 580.126.09 | `nvidia.ko`, `nvidia_uvm.ko` |
| llama.cpp | `b80ec40d0`, build 12845 | CUDA 12.4.131 toolkit, `-DCMAKE_CUDA_ARCHITECTURES=52-real` |

## Model and server

| | |
|---|---|
| file | `/opt/llama/models/Qwen3.5-4B-UD-IQ3_XXS.gguf` (1.815 GiB) |
| sha256 | `00aab66a2359a9afc52f0ab757e61f9be1656e6fcaba8468bd95579a8b2cbc40` |
| source | `unsloth/Qwen3.5-4B-GGUF` (matches HF LFS oid) |
| architecture | `qwen35`: hybrid Gated-DeltaNet + full attention every 4th layer, 32 blocks |
| KV shape | 16 Q / 4 KV heads, head dim 256; **~22 KiB/token** at q8_0 (measured) |
| native ctx | 262144; served at `-c 65536` |
| quantization | file_type 23, IQ3_XXS, 3.0625 bpw |

Live unit (`/etc/systemd/system/llama-server.service`, enabled):

```ini
ExecStart=/opt/llama/bin/llama-server \
  -m /opt/llama/models/Qwen3.5-4B-UD-IQ3_XXS.gguf \
  --host 0.0.0.0 --port 8080 \
  -ngl 99 -np 1 -c 65536 -t 2 \
  --cache-type-k q8_0 --cache-type-v q8_0 --flash-attn on \
  --no-mmproj --no-webui
Environment=GGML_CUDA_DISABLE_GRAPHS=1
```

Hard rules embedded in that configuration:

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
- No `--spec-draft-*` (drafting off), `--no-mmproj` (vision off), no web UI.

## Context and performance

`-c` is **capacity** allocated up front; it does not change speed for a short
prompt. Depth `d` (tokens actually cached when generation starts) is what costs
decode time. With `-np 1`, measured VRAM is linear: `2031 MiB + 22 KiB × ctx`.

| `-c` | VRAM | inside fast 3.5 GiB pool? |
|---|---|---|
| 16384 | 2383 MiB | yes |
| 32768 | 2735 MiB | yes |
| 49152 | 3087 MiB | yes |
| **65536 (served)** | **3439 MiB** | **yes, 145 MiB margin inside the pool** |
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
guest llama-server RSS ~0.83 GiB steady, ~2.1 GiB peak during model load; guest
page cache ~1.8 GiB is the mmap'd GGUF. No swap.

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

`LLAMA_ADAPTER_IDLE_S=300` (in the adapter unit) releases the VM after 5 min
without real traffic. The first completion after boot pays ~2.6 s of CUDA setup;
the adapter absorbs that with a throwaway request.

Measured lifecycle: cold start with GPU unbound and VM off **~9.7–12.8 s**;
explicit release **~2.6 s**; warm completion **~0.6 s**; SSE stream terminates
correctly. Transport is not the bottleneck: direct health RTT ~0.2–0.8 ms,
SSH tunnel ~0.9–1.2 ms, TTFT ~124–147 ms, ~40 ms per decoded token.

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

## OpenCode integration

- Agent: `~/.config/opencode/agents/qwen-4b.md` — `mode: primary`,
  `model: qwen4b/qwen3.5-4b-iq3_xxs`, with the autonomous-engineering system
  prompt in its body.
- Provider: `qwen4b` in `~/.config/opencode/opencode.json`, package
  `@opencode/ai/providers/openai-compatible`, `baseURL`
  `http://127.0.0.1:8081/v1`, provider-level `body.chat_template_kwargs.enable_thinking=false`,
  model capabilities `tools: true`, text in/out, `limit.context=65536`,
  `limit.output=4096`, `compatibility.maxTokensField=max_tokens`.
- Plugin: `~/.config/opencode/plugins/polystrata/index.ts` defines `isQwen4b()`
  and guards the `session.model.selected` event, the `ensure` hook, and the
  `title` hook. Qwen-4b is **co-resident**: selecting it does not unload the
  other local engines, and selecting those does not unload Qwen-4b.

Verified with `opencode reload` (new "plugin loaded" line), `opencode models`
listing `qwen4b/qwen3.5-4b-iq3_xxs`, and:

```sh
opencode run --agent qwen-4b --model qwen4b/qwen3.5-4b-iq3_xxs --archived \
  "Reply with OK and nothing else."
# -> OK, VM auto-booted through the adapter
```

Tool calling was checked directly: a tools request returned a `get_weather`
`tool_calls` response, so the agent can use tools through this endpoint.

## Quick reference

```sh
# state / manual lifecycle
curl -s http://127.0.0.1:8081/_adapter/status
curl -s http://127.0.0.1:8081/_adapter/start
curl -s http://127.0.0.1:8081/_adapter/release

# direct completion (thinking off is injected by the OpenCode provider;
# add it explicitly for raw curl because this is a reasoning model)
curl http://127.0.0.1:8081/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"hi"}],"chat_template_kwargs":{"enable_thinking":false}}'

# logs
journalctl --user -u llama-adapter.service --no-pager
journalctl --user -u llama-vm.service --no-pager
journalctl --user -u llama-server.service --no-pager   # inside guest via ssh -p 2222

# one-off OpenCode run
opencode run --agent qwen-4b --model qwen4b/qwen3.5-4b-iq3_xxs "..."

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
- `/dev/nbd0` was wedged in earlier work; use fresh indices if attaching images.
- TypeScript validation: `tsc` is not installed and `node --check` does not strip
  TS types; plugin changes were validated by `opencode reload` and the live
  plugin-load log line.
