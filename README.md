<p align="center">
  <img src="assets/ascii_logo.svg" alt="halomarchy — local AI on AMD Strix Halo, Arch / Omarchy" width="540">
</p>

<h1 align="center">halomarchy</h1>
<p align="center"><b>Local AI setup for AMD Strix Halo on Arch Linux / Omarchy</b><br>
<sub>Ryzen AI MAX+ 395 · Radeon 8060S · gfx1151 · HP ZBook Ultra G1a</sub></p>

<p align="center"><a href="https://kinncj.github.io/halomarchy/"><b>kinncj.github.io/halomarchy</b></a> · Qwen4-35B-A3B on this laptop: the recipe, the numbers and the setup</p>

<p align="center">
<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg"></a>
<a href="https://www.gnu.org/software/bash/"><img alt="Made with Bash" src="https://img.shields.io/badge/Made%20with-Bash-1f425f.svg?logo=gnu-bash"></a>
<a href="https://kinncj.github.io/halomarchy/"><img alt="Website" src="https://img.shields.io/badge/website-kinncj.github.io%2Fhalomarchy-5FD7D7.svg"></a>
<a href="https://lemonade-server.ai/"><img alt="Lemonade" src="https://img.shields.io/badge/Lemonade-Halogen-ED1C24.svg?logo=amd"></a>
<a href="docs/architecture.md"><img alt="gfx1151" src="https://img.shields.io/badge/GPU-gfx1151%20Strix%20Halo-ED1C24.svg?logo=amd"></a>
<a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch-Linux-1793D1.svg?logo=archlinux&logoColor=white"></a>
<a href="https://omarchy.org/"><img alt="Omarchy" src="https://img.shields.io/badge/Omarchy-ready-6f42c1.svg"></a>
<a href="CONTRIBUTING.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
<a href="CODE_OF_CONDUCT.md"><img alt="Contributor Covenant" src="https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg"></a>
</p>

Reproducible, idempotent provisioning for an **AMD Ryzen AI MAX+ 395 "Strix Halo"**
laptop on **Arch Linux / Omarchy** — local LLM inference on the **Radeon 8060S
iGPU (gfx1151)**, Playwright on the GPU, and host metrics. One command, a real
dry-run plan, and a documented reason for every workaround.

It installs only what Omarchy does not. Gaming comes from Omarchy
(`omarchy-install-gaming-steam`, `omarchy-install-gaming-tools`), and so do
language runtimes (`omarchy-install-dev-env java|python|...`). Nothing on the
host needs a ROCm SDK: Lemonade ships its own runtime, and Halogen runs in a
Docker container.

Built and verified on an **HP ZBook Ultra G1a** (Ryzen AI MAX+ PRO 395, 128 GB
unified memory) running Omarchy, kernel 7.3.

> **Before you start:** three BIOS settings must be right — Secure Boot off,
> TPM hidden, and Pluton disabled *for the install* then re-enabled so the
> laptop sleeps. See **[docs/bios.md](docs/bios.md)**.

```bash
git clone https://github.com/kinncj/halomarchy ~/.kinn_setup
cd ~/.kinn_setup
./install.sh --dry-run     # see exactly what would change
./install.sh --all         # apply
ai status                  # what's running
```

> **Why this exists:** several upstream guides are **wrong** for gfx1151, and
> the defaults that work on a desktop GPU do not hold on unified memory. Each
> fix is recorded in **[docs/decisions.md](docs/decisions.md)** with the failing
> symptom, so you can find it by pasting your error into a search box.

---

## What it sets up

| Module | What you get |
|---|---|
| `playwright` | every Playwright Chromium renders WebGL on the **GPU** (ANGLE → Vulkan → RADV), not SwiftShader — machine-wide, survives `playwright install` |
| `heimdall` | host metrics (CPU/GPU power, thermals) streamed to a hub |
| `lemonade` | **AMD Lemonade Server**, `:13305`, its own gfx1151 ROCm runtime, plus the **Halogen** engine for **Qwen4-35B-A3B** (the default model, 106 tok/s) — on-demand, not enabled at boot (`LEMOND_AUTOSTART=1` to change) |
| `commands` | the `ai` service-control command |

## Measured on this hardware

**[Qwen4-35B-A3B on this laptop: the recipe, the numbers and the setup →](https://kinncj.github.io/halomarchy/)**

| Workload | Result |
|---|---|
| **Qwen4-35B-A3B** (sparse MoE, Lemonade + **Halogen**) — the default | **106 tok/s** decode, ~3,100 tok/s prefill, **21.7 GiB** resident |
| …its time to first answer | **10.5 s / 19.7 s / 36.9 s** at 31k / 60k / 110k; 5/5 planted facts retrieved at 243k |
| GPU memory addressable | **112 GiB** GTT of 128 GB unified, raised via `/etc/modprobe.d` (default is ~55 GiB) |

A dense model is **memory-bandwidth-bound** on this APU. **Qwen4-35B-A3B** is
sparse: it reads ~3.8B active parameters per token, so on Halogen it decodes
**4.3x** what the dense Qwen3.8-27B did here, and answers a 31k-token prompt in
**10.5 s instead of 163.8 s**. It is the default since 2026-12-13; for the setup
it needs, see [docs/services.md](docs/services.md#qwen4-35b-a3b-on-halogen).

Older results (the dense 27B, Qwen3.8-Flash-Next, LoRA training) and the dead
ends (`nvfp4`, `mxfp8`, `mlx`, the NPU) are kept as history in
**[docs/benchmarks.md](docs/benchmarks.md)**.

## Install

```bash
./install.sh                    # interactive, all modules
./install.sh --all              # non-interactive
./install.sh --target lemonade  # one module, repeatable
./install.sh --dry-run          # plan only — writes nothing
./install.sh --uninstall        # tear down, reverse order
./install.sh --no-animation     # also honors NO_COLOR=1, TUI_NO_ANIM=1
./install.sh --quiet            # no logo
```

Machine-specific values (metrics hub address) live in an untracked `local.conf`:

```bash
cp local.conf.example local.conf   # then edit
```

### The dry-run is a plan, not a log

Every verb compares declared state against reality — package **versions**, file
**content**, unit **enabled/active**, symlink **targets**:

```
╔══ plan ══════════════════════════════════════════════════╗
  +  to install                   0
  ~  to change                    5
  -  to remove                    0
  =  unchanged                    23
╚══════════════════════════════════════════════════════════╝
```

`+` new · `~` differs from repo · `=` already correct · `-` removed.
So it answers *"has this machine drifted?"* — and it does catch real drift.

## Running services

```bash
ai status                  # all services + loaded models
ai list                    # every target and unit, with live state
ai start lemonade          # Lemonade on :13305 (model loads on first request)
ai restart heimdall        # a group
ai logs lemond             # follow journal
ai help                    # full reference
```

`ai help` and `ai list` are rendered from one registry in `bin/ai`, so they
describe *this* machine — units you never installed are marked, not hidden.

`lemond` is a **user** service; `heimdall-helper` and `heimdall-daemon` are
**system** services. `ai` routes each to the right `systemctl` so you don't
have to remember which. See [docs/services.md](docs/services.md).

## Tests

```bash
./tests/run.sh             # everything
./tests/run.sh dryrun      # matching tests only
```

Read-only and safe anywhere. Notably `dryrun_changes_nothing` checksums every
file the installer would touch and asserts the dry-run left them all untouched.

## Documentation

| | |
|---|---|
| [docs/bios.md](docs/bios.md) | **BIOS prerequisites** — Secure Boot, TPM, Pluton/s0i3 |
| [docs/architecture.md](docs/architecture.md) | hardware → drivers → runtimes → engines, memory layout |
| [docs/services.md](docs/services.md) | ports, user vs system scope, lifecycle |
| [docs/decisions.md](docs/decisions.md) | **why every pin and workaround exists** |
| [docs/benchmarks.md](docs/benchmarks.md) | measured numbers, and what does not help |
| [docs/troubleshooting.md](docs/troubleshooting.md) | error strings → causes → fixes |
| [docs/guidelines/](docs/guidelines/) | module contract, shell rules, docs style |

## Hardware & software this targets

**Hardware:** HP ZBook Ultra G1a · AMD Ryzen AI MAX+ PRO 395 · Strix Halo ·
Radeon 8060S iGPU · gfx1151 · RDNA 3.5 · XDNA NPU (RyzenAI-npu5) · 128 GB
unified LPDDR5X.

**Software:** Arch Linux · Omarchy · Linux 7.3 · amdgpu · Mesa RADV · AMD
Lemonade · Halogen · Docker · Playwright · systemd.

Other Ryzen AI MAX machines (Framework Desktop, GMKtec EVO-X2, Beelink GTR9,
Minisforum MS-S1 MAX, ASUS ROG Flow Z13) share the same gfx1151 target, so the
modules should apply directly.

## Credits & vendors

This repo is mostly *glue*. The actual work belongs to:

| Project | Used for |
|---|---|
| [AMD Lemonade](https://lemonade-server.ai/) | local model server with a gfx1151 runtime |
| Halogen | the engine Lemonade runs Qwen4-35B-A3B on |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Lemonade's llama.cpp backend |
| [Mesa / RADV](https://www.mesa3d.org/) | Vulkan, under Playwright's GPU path |
| [Playwright](https://playwright.dev/) | browser automation |
| [Arch Linux](https://archlinux.org/) · [Omarchy](https://omarchy.org/) | the base system |
| [Tailscale](https://tailscale.com/) | private network for metrics |
| [Heimdall](https://github.com/kinncj/Heimdall) | fleet metrics |
| [kinncj/statusline](https://github.com/kinncj/statusline) | the TUI this installer's look is built on |

Qwen models by [Qwen / Alibaba](https://qwen.ai/).

## License

[MIT](LICENSE) — and the repository contains **no third-party source code**.
Nothing is vendored.

---

<sub>Keywords: Strix Halo Arch Linux · Ryzen AI MAX 395 Linux setup · gfx1151
local LLM · HP ZBook Ultra G1a Linux · Omarchy AI · Radeon 8060S · Ryzen AI Max
local LLM · Lemonade Server Arch · Halogen Qwen4 · Qwen4-35B-A3B Strix Halo ·
Playwright GPU WebGL Linux.</sub>
