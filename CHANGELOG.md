# Changelog

Notable changes to this project. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- **Qwen4-35B-A3B on Halogen (inside Lemonade) is the documented default.** Measured on
  a 395 laptop: 106 tok/s decode against the dense 27B's 25, a 31k-token prompt
  answered in 10.5 s against 163.8 s, 21.7 GiB resident, 5/5 planted facts retrieved
  at 243k. It beat Loom on the same model in a real agent session (95% vs 42% of the
  history reused, 22 vs 68 GiB). The `lemonade` installer now installs the
  `halogen:rocm` backend when Docker is present. Setup, including the Lemonade
  version it needs, in `docs/services.md`, with why the Qwen4 model can vanish from
  Lemonade's model list: lemond prefers Podman whenever it is on `PATH`, while
  Halogen's image is in Docker.
- `ai status` now names a non-default inference engine. A custom `*_bin` outlives
  the shell that set it, so `ai start` silently inherits it; an engine chosen for
  speed can be trading away accuracy, which makes it state worth showing.
- `tools/needle-retrieval.py`: plants five distinctive values at known depths in
  a long prompt and counts how many come back. Speculative prefill drops prompt
  chunks, and a dropped chunk yields a confident answer rather than an error, so
  timing alone cannot tell you what a filtering ratio costs. Exits non-zero on
  any miss, so it can gate a config change.
- `strix-llama` installer: builds `halo-box/strix-llama.cpp` for gfx1151 with
  speculative prefill. Measured on a 395 laptop at 70 W, 27B Q4 at 32k context,
  TTFT falls 163.8s -> 49.6s (3.3x) with decode unchanged. It is lossy — at
  `p=0.15` retrieval dropped to 3/5 planted facts, losing the middle of the
  document while keeping both ends, so 0.30 is the documented floor and the
  installer wires nothing up for you. Vendors Vulkan/SPIRV headers (no root),
  builds at `-j8` because this is a sustained all-core load, and installs a
  self-contained launcher — a copied `llama-server` otherwise keeps resolving
  against the build tree and exits 127 under a clean environment.

### Changed

- `docs/architecture.md`: new diagrams for the current stack (what halomarchy installs vs what the kernel
  and Omarchy provide), one request end to end, and memory with the 4 GiB carve-out and 112 GiB GTT.
- New `docs/gaming.md`: Steam, Proton, GameMode, MangoHud and Gamescope through Omarchy's installers.
- `docs/bios.md`: the VRAM carve-out as a fourth setting; re-checked on BIOS X89 01.06.02.
- Site: table of contents, architecture, memory, battery, gaming, browser tests, metrics and BIOS
  sections, with diagrams drawn in HTML so they follow the light and dark themes.

### Removed
The installer now covers only what this laptop still needs: `playwright`,
`heimdall`, `lemonade`, `commands`. `ai` manages only `lemond` and the two
Heimdall units.
- `strata`, `strix-llama` and `ollama`: superseded by Qwen4-35B-A3B on Halogen
  inside Lemonade, the default since 2026-12-13 (106 tok/s decode, 10.5 s to
  first answer at 31k, 21.7 GiB, 5/5 needles at 243k).
- `unsloth` (LoRA venv and Unsloth Studio service): unused on this laptop.
- `power` (`kinn-cpu-cap` clock cap and held `balanced` profile): unused, and
  holding `balanced` would fight Omarchy's automatic power-saver on battery.
- `webcam` (AMD ISP4 DKMS driver): in-tree since kernel 7.2, loads on its own.
- `packages` (ROCm SDK, PyTorch ROCm, JDK, uv) and `environment`
  (`/etc/profile.d/rocm.sh`, `rocminfo`/`hipcc` shims): nothing on the host uses
  ROCm any more. Lemonade ships its own runtime and Halogen runs in Docker. JDK
  and Python come from `omarchy-install-dev-env java|python`.
- `gaming` (Steam, lib32 Vulkan, gamemode, MangoHud): Omarchy provides it with
  `omarchy-install-gaming-steam` and `omarchy-install-gaming-tools`.

### Changed
- `lemonade` installer no longer enables `lemond` at boot. A coding-grade model
  holds ~17 GB resident and this is a laptop before it is a server; Lemonade
  loads lazily, so `ai start lemonade` on demand costs only the daemon. Opt back
  in with `LEMOND_AUTOSTART=1`. The installer never disables a unit you enabled
  yourself. Documented in `docs/services.md`.

### Added
- `playwright` module: every Playwright-managed Chromium on the machine renders
  WebGL through ANGLE → Vulkan → RADV instead of SwiftShader. `bin/playwright-gpu`
  wraps the cached binaries; a `playwright-gpu.path` user unit re-wraps after
  any `playwright install`. `PLAYWRIGHT_GPU=0` bypasses per run.
  Motivation and mechanics in `docs/decisions.md` §15.
- `power` module: `kinn-cpu-cap` caps `scaling_max_freq` on every CPU (default
  3000 MHz, `KINN_CPU_CAP_MHZ`), re-applied at boot and after resume, and holds
  power-profiles-daemon on `balanced` (`KINN_POWER_PROFILE`). Stops the ZBook
  Ultra G1a's instant power-offs under boost bursts; evidence in
  `docs/decisions.md` §16.

## [1.0.0] — 2026-08-29

### Added
- Modular installer (`install.sh` + `installers/`) with animated TUI, flags for
  `--dry-run`, `--all`, `--target`, `--uninstall`, `--no-animation`, `--quiet`.
- Plan-aware dry-run: reports `new` / `update` / `same` / `remove` per item by
  comparing package versions, file content, unit state and symlink targets.
- `ai` command for service control across user and system systemd scopes.
- Modules: `packages`, `environment`, `webcam`, `gaming`, `heimdall`, `ollama`,
  `lemonade`, `unsloth`, `commands`.
- `unsloth-studio` user unit, so Unsloth Studio starts, stops and logs through
  `ai` like every other service: `ai start unsloth`, `ai logs unsloth`. The
  `ai` group target now covers `lemond` + `ollama` + `unsloth-studio`.
- `user_unit_install` / `user_unit_dir` verbs in `_lib.sh` for units that live
  under `$HOME` and need no root.
- `ai list [targets|groups|units]` — every group and unit with its live state,
  marking units whose unit file is not installed.
- `ai help` is now rendered from the same registry as `status` and `list`, so
  a new service appears in all three by adding one row to `bin/ai`.
- `KINN_STUDIO_BIN` override for Unsloth Studio's CLI, alongside `KINN_VENV`.
- Test suite (`tests/run.sh`), including a check that `--dry-run` leaves every
  installer target byte-identical.
- Docs: architecture, services, decisions, benchmarks, troubleshooting,
  guidelines — diagrams in Mermaid.
- Claude Code integration: `/stack-check`, `/new-module`, `/bench`, a
  `stack-doctor` agent and a `kinn-setup` skill.

### Fixed
- `awk`'s early `exit` in a pipeline SIGPIPE'd `rocminfo` under `set -o
  pipefail`, failing a module with no useful message.
- `grep -c … || echo 0` produced `"0\n0"` (grep exits 1 on zero matches *and*
  prints `0`), breaking the plan tally arithmetic.
- The Unsloth module clobbered `~/.local/bin/unsloth`, which belongs to Unsloth
  Studio; the venv CLI is now `unsloth-venv`.

### Security
- Internal Tailscale hostname moved out of tracked files into an untracked
  `local.conf`.
- AMD ISP4 sources are fetched from the kernel tree at a pinned ref and
  sha256-verified rather than committed.

### Changed
- Licensed MIT.

[1.0.0]: https://github.com/kinncj/halomarchy/releases/tag/v1.0.0
