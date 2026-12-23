# Troubleshooting — AMD Strix Halo (gfx1151) on Arch / Omarchy

Exact error strings, their real causes, and the fix. If you arrived here from a
search engine with an error pasted in, look for it verbatim below.

Applies to: **Ryzen AI MAX+ 395 / 390 / PRO 395**, **Radeon 8060S / 8050S**,
**gfx1151**, RDNA 3.5, on Arch Linux, Omarchy, CachyOS, EndeavourOS.

Covers what halomarchy installs today: Lemonade (and the Halogen engine it
runs in Docker), heimdall, the Playwright GPU wrapper and `ai`. The ROCm,
PyTorch, Triton, Unsloth, Ollama and webcam DKMS entries were removed on
2026-12-23 along with those modules; the reasoning behind them stays in
`docs/decisions.md`.

---

## `nvidia-smi: NVIDIA-SMI has failed` — on a machine with no NVIDIA GPU

Seen in monitoring tools reporting `gpu.util` / `gpu.vram` as unavailable.

**Cause:** the tool's GPU probe takes the NVIDIA path and never falls through
to AMD. The data is usually right there:

```bash
cat /sys/class/drm/card*/device/gpu_busy_percent
cat /sys/class/drm/card*/device/mem_info_vram_used
```

Note the card may be `card1`, not `card0`, and those nodes are world-readable
(`0444`) — no root needed. Report it upstream as a missing AMD fallback.

---

## `error: failed to commit transaction (conflicting files)` — lemonade

```
lemonade-server: /usr/share/pixmaps/lemonade-app.svg exists in filesystem
(owned by lemonade-desktop)
```

**Cause:** an Arch packaging bug. `lemonade-server` and `lemonade-desktop` both
ship that icon and neither declares a conflict, despite both living in `extra`.

**Fix:** it is the only overlapping path between the two manifests, so a scoped
overwrite is safe:

```bash
sudo pacman -S --overwrite /usr/share/pixmaps/lemonade-app.svg lemonade-server
```

---

## Webcam: no `/dev/video0` on the HP ZBook Ultra G1a

The MIPI camera uses the AMD **ISP4** driver, in-tree since **Linux 7.2**
(`amd_isp4_capture`). Nothing needs installing.

If the machine once ran an older kernel with the AUR `amdisp4-dkms` package,
**remove it** — its out-of-tree module (`amd_capture`) shadows the in-tree
driver:

```bash
sudo pacman -R amdisp4-dkms
```

First frames being black is not a fault. Auto-exposure takes 1–2 s (~30–60
frames) to converge.

---

## Only ~55 GiB of GPU memory on a 128 GB machine

**Not a bug.** `amdgpu` defaults GTT to roughly half of system RAM, so a 128 GB
machine reports ~54.9 GiB addressable. The separate VRAM figure is the
firmware carve-out, set in the BIOS (4 GB on this laptop; see `bios.md`).

The default is enough for Qwen4-35B-A3B on Halogen, which holds ~22 GiB. Raise
it with `ttm.pages_limit` on the kernel command line only if a model needs more
resident. On Strix Halo, `mem_info_vram_*` reflects the GTT/VRAM carve-out,
**not** system RAM.

---

## Inference feels slow

Check which model is loaded first. The default since 2026-12-13 is
Qwen4-35B-A3B on Halogen, which decodes at ~106 tok/s on this laptop
(`docs/benchmarks.md`). A dense 27B decodes at ~18–25 tok/s here, and that is
the hardware ceiling, not a misconfiguration: generation on a dense 27B at Q4
is **memory-bandwidth-bound**, since every token re-reads ~17 GB of weights.
Quantisation variant, MTP weights and flash attention do not change it. On a
llama.cpp backend, also check for q8_0 KV — it is a decode penalty on this
hardware; f16 KV measured faster.

Flash attention **does** roughly double *prefill* on llama.cpp (60 → 122
tok/s), so it is still worth enabling for long prompts.

Things that will **not** help on RDNA 3.5: `nvfp4` (NVIDIA Blackwell),
`mxfp8` (needs FP8 hardware), `mlx` (Apple Silicon).

---

## The NPU shows up but nothing uses it

`/dev/accel/accel0` exists, but the `amdxdna` driver exposes **no utilisation
counter** and there is no PyTorch path to it. Monitoring tools correctly report
`npu.util` as unavailable. On Linux today, the practical NPU route is
Lemonade's `flm:npu` backend.

---

## Playwright tests pin every CPU core (WebGL says `SwiftShader`)

Headless Chromium renders WebGL in software unless told to use the GPU. Check
what a test actually gets:

```js
const gl = document.createElement('canvas').getContext('webgl2');
gl.getParameter(gl.getExtension('WEBGL_debug_renderer_info').UNMASKED_RENDERER_WEBGL);
// want: ANGLE (AMD, Vulkan ... RADV STRIX_HALO ...), radv
// bad:  ANGLE (Google, Vulkan ... SwiftShader Device ...)
```

`./install.sh --target playwright` wraps the cached browsers so they launch
with the ANGLE/Vulkan flags. `playwright-gpu status` shows which binaries are
wrapped; after a `playwright install` of a new revision the `playwright-gpu.path`
user unit wraps it within seconds, or run `playwright-gpu wrap` yourself.
See `docs/decisions.md` §15.

---

## The laptop switches off instantly under load (no panic, journal just stops)

Not memory and not a crash: a Zen 5 core boosting to 5 GHz hits 100 °C within
seconds, and something on the ZBook Ultra G1a cuts power at that peak. Watch
the hotspot:

```sh
sensors | grep Tctl     # anything near 100 °C under a light load is the hotspot
```

On amd_pstate, power-profiles-daemon turns CPU boost **off** in `power-saver`
and back on in `balanced` and `performance`, so
`powerprofilesctl set power-saver` removes the peak with no root and no extra
software. Omarchy already switches to power-saver on battery. If it still
happens, verify the charger is the HP 140 W unit; a weaker USB-C source can
drop its contract under a current spike, and this firmware does not expose the
PD contract to Linux. Background in `docs/decisions.md` §16 (the clock-cap
module it describes was removed on 2026-12-23).

---

Still stuck? Open an issue with `uname -r`, `./install.sh --dry-run --all`,
and the exact error text.
