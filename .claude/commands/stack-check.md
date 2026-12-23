---
description: Verify the whole AI stack end-to-end and report what is broken
---

Verify this machine's stack and report a concise table. Run the checks; do not
assume any of them pass.

1. **Plan drift** — `./install.sh --dry-run --all`. Anything under "to change"
   means the machine has drifted from the repo. Say what and why.
2. **GPU** — `vulkaninfo --summary` must name the Radeon 8060S with `radv`
   (Playwright's GPU path depends on it).
3. **Services** — `ai status`. Note anything inactive or disabled. `lemond`
   being inactive is normal: it is on-demand.
4. **Docker** — `systemctl is-active docker` and `id -nG | grep -w docker`.
   Halogen runs in a container, so without both the Qwen4 model is not listed.
5. **Models** — with lemond running (`ai start lemonade`),
   `curl -s http://127.0.0.1:13305/api/v1/models` must list
   `Qwen4-35B-A3B-Halogen`. If it is missing, check the Podman gotcha in
   `docs/services.md` ("Qwen4-35B-A3B on Halogen").
6. **Inference** — one real non-streaming generation through
   `http://127.0.0.1:13305/api/v1/chat/completions` with
   `"reasoning_effort": "none"`; report `usage.completion_tokens / wall`.
7. **Playwright** — `playwright-gpu status`: every cached Chromium should be
   wrapped.

Report a table of check → pass/fail → detail. For each failure, name the fix
and cite the relevant section of `docs/decisions.md` or `docs/services.md`. Do
not fix anything unless asked. Do not leave lemond running if it was stopped
when you started (`ai stop lemonade`).
