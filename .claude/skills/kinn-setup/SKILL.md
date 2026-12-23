---
name: kinn-setup
description: Conventions for editing halomarchy (the .kinn_setup provisioning repo, PUBLIC on GitHub) — the installer module contract, TUI rules, plan-state semantics, and the rules that must not drift. Use when adding or changing anything under installers/, install.sh, bin/ai, or files/.
---

# Working on halomarchy

Provisions an HP ZBook Ultra G1a (Strix Halo, **gfx1151**) with a local AI
stack: Lemonade + Halogen, Playwright on the GPU, Heimdall metrics, and `ai`.
Gaming and language runtimes come from Omarchy, not from this repo.

## This repo is public

- **No personal or network details**: no hostnames, tailnet names (`*.ts.net`
  except the placeholder `my-hub.example.ts.net`), private IPs, or the real
  Heimdall hub. Machine-specific values go in the untracked `local.conf`.
  `tests/run.sh` checks for tailnet names; audit every diff anyway:
  `git diff | grep -niE 'tail[0-9a-z]{6,}\.ts\.net|192\.168\.'`.
- **Commit trailers**: `Co-Authored-By` is fine; never add session links.
- **License**: MIT. Keep the SPDX header (with the author's address) on every
  script.

## The site

`site/index.html` is a single static page (no build step), deployed to
GitHub Pages by `.github/workflows/pages.yml` on every push that touches
`site/`. It shows this laptop's own measurements and setup only: **never
compare against other people's builds or published numbers**. Light and dark
modes both matter; check both, and a phone width, before pushing.

## Module contract

Every `installers/<name>.sh` is a **standalone executable**, not a sourced
library. It must:

1. `set -euo pipefail`
2. `source "$(dirname "$0")/_lib.sh"`
3. Handle `UNINSTALL=1` early and `exit 0`
4. Use `_lib.sh` verbs — never call `pacman`/`systemctl`/`ln` directly
5. Be idempotent: safe to re-run

Register it in `KNOWN_MODULES` in `install.sh`. The order is
`playwright heimdall lemonade commands`; `commands` stays last so `ai` lands on
PATH after the units it controls.

## Layering — do not cross these seams

| File | Owns | Must NOT |
|---|---|---|
| `installers/_tui.sh` | colors, logo, boxes, spinner, plan/summary rows | know about pacman or systemd |
| `installers/_lib.sh` | `run`, pkg/unit/file/link verbs, guards | print raw ANSI |
| `installers/<name>.sh` | one concern | reimplement a `_lib.sh` verb |
| `install.sh` | flags, sequencing, tallies | know how any module works |
| `bin/ai` | one registry → status/list/help | hardcode a unit into help text |

## Plan semantics

Every state-changing verb reports through `plan <state> <item> [detail]`:
`new` `+` · `update` `~` · `same` `=` · `remove` `-`. This is what makes
`--dry-run` answer *what actually changes*. A new verb that mutates state
without a `plan` call is a bug — it will silently vanish from the plan tally.

## Rules that bite

- **Never `exit` inside `awk` in a pipeline.** Under `set -o pipefail` the
  SIGPIPE fails the whole command substitution. Use `&& !seen {...; seen=1}`.
- **Never `grep -c ... || echo 0`.** grep exits 1 on zero matches *and* prints
  `0`, so the variable becomes `"0\n0"`. Use `awk '$0==k{n++} END{print n+0}'`.
- **User units use `user_unit_install`, not `unit_install`.** The latter writes
  with `sudo` and would prompt for a password to touch your own `~/.config`.
- **Do not install a ROCm SDK or gaming packages.** Lemonade ships its own
  runtime, Halogen runs in Docker, and Omarchy provides gaming
  (`omarchy-install-gaming-steam`, `omarchy-install-gaming-tools`).
- **Do not enable `lemond` by default.** It is on-demand on purpose; see
  `docs/services.md`.
- Honor `NO_COLOR`, `TUI_NO_ANIM`, and non-TTY stdout.

## Before committing

```sh
bash -n install.sh installers/*.sh bin/ai     # syntax
./install.sh --dry-run --all                  # plan must be clean
TUI_NO_ANIM=1 NO_COLOR=1 ./install.sh --dry-run --all   # degrades cleanly
```

If you changed a pin or added a workaround, add an entry to
`docs/decisions.md` explaining **why** — that file is the point of this repo.
