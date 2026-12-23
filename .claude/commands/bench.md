---
description: Re-run the hardware benchmarks and update docs/benchmarks.md
argument-hint: [model-id]
---

Re-measure this machine and update `docs/benchmarks.md` with real numbers.
Use `${1:-Qwen4-35B-A3B-Halogen}`.

1. Ensure lemond is active (`ai status`; `ai start lemonade` if needed). Check
   the model is listed: `curl -s http://127.0.0.1:13305/api/v1/models`.
2. Generation: POST to `http://127.0.0.1:13305/api/v1/chat/completions` with
   `"stream": false`, `"reasoning_effort": "none"`, a fixed prompt and a fixed
   `max_tokens`. Decode is `usage.completion_tokens / wall time`. Never count
   SSE chunks: an engine can pack several tokens into one. Run at least three
   times; discard the first, which includes the model load.
3. Note the power state first (AC or battery, and the platform profile from
   `/sys/firmware/acpi/platform_profile`). Numbers taken on battery or in
   power-saver are not comparable with the table.
4. Memory: record `available` from `free -g` before and after. "used" counts
   page cache and misleads.

Update the tables in `docs/benchmarks.md` with what you measured. Keep the
existing conclusions only if the numbers still support them — the reference is
~106 tok/s decode for Qwen4-35B-A3B on Halogen, AC and performance profile. If
a result contradicts that, say so plainly rather than massaging it. Stop
lemond afterwards if it was stopped when you started.
