# AGENTS.md

`.kinn_setup` provisions a Strix Halo (**gfx1151**) laptop with a local AI
stack. Four modules: `playwright`, `heimdall`, `lemonade`, `commands`. Gaming
and language runtimes come from Omarchy, not from this repo.

## Orientation

```
install.sh              flags, sequencing, plan tally, summary
installers/_tui.sh      presentation only (logo, boxes, spinner, rows)
installers/_lib.sh      run + pacman/systemd/file/link verbs + guards
installers/<name>.sh    one concern each, standalone executables
bin/ai                  service control — one registry drives status/list/help
docs/decisions.md       WHY every pin and workaround exists — read this first
```

## Ground rules

- Modules go through `_lib.sh` verbs, never `pacman`/`systemctl`/`ln` directly.
- Every mutating verb reports via `plan` so `--dry-run` stays truthful.
- The GPU is `gfx1151`. Lemonade ships its own ROCm runtime and Halogen runs
  in Docker, so nothing here installs a ROCm SDK.
- Validate with `./install.sh --dry-run --all` before proposing changes.

## Don't

- Don't enable `lemond` at boot by default; it is on-demand on purpose.
- Don't add gaming packages or language runtimes; Omarchy installs them.
- Don't add a module without an entry in `KNOWN_MODULES`.
- Don't hardcode a unit into `ai help`; add it to the registry at the top of
  `bin/ai` and every view picks it up. (The group array is `AI_GROUPS` —
  `GROUPS` is bash's own read-only array.)
