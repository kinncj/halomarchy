# Gaming

halomarchy does not install anything for gaming. Omarchy does, and on this
laptop it is all it takes: the Radeon 8060S runs Steam and Proton on Mesa's
RADV Vulkan driver, with no extra configuration.

## Set it up

```sh
omarchy-install-gaming-steam    # Steam + the 32-bit Vulkan drivers Proton needs
omarchy-install-gaming-tools    # GameMode, MangoHud, Gamescope; adds you to `gamemode`
```

Log out and back in after the second one, so the `gamemode` group applies.
Both are also in Omarchy's menu under Install → Gaming, next to Heroic, Lutris,
RetroArch and the controller packages.

In Steam: **Settings → Compatibility → Enable Steam Play for all other titles**
turns on Proton for Windows games.

## What that gives you

| | What | Check |
|---|---|---|
| Vulkan | Mesa RADV, `AMD Radeon 8060S Graphics (RADV STRIX_HALO)` | `vulkaninfo --summary` |
| 32-bit | `lib32-vulkan-radeon`, for Proton and older games | `pacman -Q lib32-vulkan-radeon` |
| Steam | Steam, Proton through Steam Play | Steam → Settings → Compatibility |
| Performance | GameMode (CPU governor and priority while a game runs) | `gamemoded -t` |
| Overlay | MangoHud (fps, frame time, temperatures, power) | `mangohud vkcube` |
| Compositor | Gamescope (fixed resolution / upscaling per game) | `gamescope -- vkcube` |

Steam launch options that use them:

```
gamemoderun mangohud %command%
```

## Power

The laptop follows the charger on its own: Omarchy switches to `power-saver`
when you unplug, which also turns CPU boost off. Games will run noticeably
slower on battery. On AC the `performance` profile gives the APU its full
~70 W budget.

## Memory

Games use the same unified memory as everything else. The VRAM carve-out in the
BIOS is 4 GiB on this laptop and the GPU borrows the rest from system RAM
through GTT, so a game is not limited to the carve-out. If a game insists on
"dedicated VRAM" in its settings, it reads the carve-out; that is a reporting
quirk, not the real limit. See [architecture.md](architecture.md#memory-the-number-that-actually-constrains-you).

Stop the model server before a long gaming session if you started it:
`ai stop lemonade` (or `halo down`) frees its ~22 GiB.
