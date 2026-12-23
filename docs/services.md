# Services

```mermaid
flowchart TB
    subgraph USER["systemctl --user"]
        LEMOND["lemond<br/>Lemonade Server"]
        STUDIO["unsloth-studio<br/>Unsloth Studio"]
    end
    subgraph SYSTEM["systemctl (sudo)"]
        OLLAMA["ollama"]
        HELPER["heimdall-helper<br/><i>root</i>"]
        DAEMON["heimdall-daemon<br/><i>you</i>"]
    end

    C1(["OpenAI clients<br/>opencode · Java · curl"]) -->|":13305"| LEMOND
    C1 -->|":11434"| OLLAMA
    C1 -->|":8888 · API key"| STUDIO
    WEB(["browser"]) -->|":13305 · :9000 ws"| LEMOND
    WEB -->|":8888 ui"| STUDIO
    STUDIO -->|"spawns"| LS(["llama-server<br/>child processes"])
    HELPER -->|"0660 socket<br/>/run/heimdall<br/>group: heimdall"| DAEMON
    DAEMON -->|"gRPC over Tailscale"| HUB(["Heimdall hub"])

    classDef u fill:#1a3d2e,stroke:#4ade80,color:#fff
    classDef s fill:#1e3a5f,stroke:#4a9eff,color:#fff
    classDef c fill:#3d3416,stroke:#fbbf24,color:#fff
    class LEMOND,STUDIO u
    class OLLAMA,HELPER,DAEMON s
    class C1,WEB,HUB,LS c
```

| Unit | Scope | Listens | Notes |
|---|---|---|---|
| `lemond` | **user** | `:13305` http, `:9000` ws | AMD-native; own ROCm 7.14 for gfx1151. **On-demand — not enabled at boot** |
| `unsloth-studio` | **user** | `:8888` ui + api | loopback only; supervises its own `llama-server` children |
| `ollama` | system | `:11434` | OpenAI-compatible at `/v1` |
| `heimdall-helper` | system (root) | unix socket | RAPL `power.cpu` + hwmon |
| `heimdall-daemon` | system (you) | — | streams to hub, auto-reconnects |

## Why the helper/daemon split

```mermaid
flowchart LR
    RAPL["/sys/class/powercap<br/>energy_uj · 0400 root:root"] --> HELPER
    HELPER["heimdall-helper<br/><b>root</b>, local only"] -->|"0660 socket"| DAEMON
    DAEMON["heimdall-daemon<br/><b>unprivileged</b>"] --> NET(["network"])

    classDef r fill:#3d1f1f,stroke:#ff6b6b,color:#fff
    classDef u fill:#1a3d2e,stroke:#4ade80,color:#fff
    class RAPL,HELPER r
    class DAEMON,NET u
```

Only the small read-only helper holds root. The network-facing daemon stays
unprivileged; a shared `heimdall` group gates the socket.

## Control

```sh
ai status                  # all + loaded models
ai status ollama           # one unit
ai list                    # every target and unit, with live state
ai list groups             # just the group targets
ai list units              # just the units (marks any that are not installed)

ai start  ollama           # individual
ai stop   lemond
ai start  unsloth          # alias for unsloth-studio
ai restart heimdall        # group: helper + daemon
ai start  ai               # group: lemond + ollama + unsloth-studio
ai stop   all

ai enable all              # persist across reboots
ai disable ollama

ai logs lemond             # follow journal (routes user vs system)
```

### Which engine is actually running

`ai status` names a non-default engine, because that choice outlives the shell
that made it — `ai start` inherits whatever the config last named, and an engine
swapped for speed may be trading away accuracy:

```
  ✓  Lemonade Server      :13305 http, :9000 ws  active/disabled
  · custom engine: vulkan_bin=~/.local/share/strix-llama/bin/llama-server
```

No line means the server's own build. A client that selects an engine per run
(see the `--backend` pattern) should set the key on every launch rather than
only when asked to change, so the engine is never inherited from last time.

### Two engines behind one server

The model server supervises whichever `llama-server` binary you point it at, so
swapping engines does not mean a second service, a second port, or rewiring any
client. One config key changes:

```sh
<server> config set llamacpp.vulkan_bin=builtin                        # stock
<server> config set llamacpp.vulkan_bin=~/.local/share/strix-llama/bin/llama-server
```

**It wants the path to the binary, not the directory.** Given a directory it
fails with `Failed to execute: <dir>`.

| engine | what it is | when |
|---|---|---|
| builtin | the server's own llama.cpp build | default; leave it here |
| `strix-llama` | `halo-box/strix-llama.cpp`, installed by `installers/strix-llama.sh` | when time-to-first-token hurts |

**What the second one buys, measured on a Ryzen AI MAX+ 395 laptop at 70 W with
a 27B Q4 at 32k context:**

| | TTFT | decode | needles retrieved |
|---|---|---|---|
| builtin | 163.8 s | 20.75 tok/s | 5/5 |
| strix-llama, `--spec-prefill-p 0.30` | **49.6 s** | 21.1 tok/s | **5/5** |
| strix-llama, `--spec-prefill-p 0.15` | 31.5 s | 25.1 tok/s | **3/5** |

Decode is pinned by memory bandwidth on this hardware and barely moves. TTFT is
not pinned by anything, and an agentic client resends its context every turn --
at 32k that is the difference between roughly 55 minutes and 17 minutes of
prefill across a twenty-turn session.

**Speculative prefill is lossy, and the last row is why that matters.** A small
draft model scores the prompt and low-scoring chunks never reach the big model.
At `p=0.15` the same setup retrieved only three of five planted facts, missing
both at the *middle* of the document while keeping the beginning and the end.
Every timing was better. A coding client would have lost the function it was
editing and said nothing about it.

**Start at 0.30 — which is also the engine's own default — and measure
retrieval before going lower.** `tools/needle-retrieval.py` does exactly that:
it plants five distinctive values at 8/27/51/74/93% depth, asks for them back,
and exits non-zero if any are missing.

```sh
tools/needle-retrieval.py --url http://127.0.0.1:8080 --label control
tools/needle-retrieval.py --url http://127.0.0.1:8080 --label p0.30
```

Run the unfiltered control first. If it does not score 5/5, the harness or the
model is at fault, not the filter. What the failure looks like:

```
control: 5/5 | d08:HIT d27:HIT d51:HIT  d74:HIT  d93:HIT | wall 143.7s
p0.30:   5/5 | d08:HIT d27:HIT d51:HIT  d74:HIT  d93:HIT | wall  58.2s
p0.15:   3/5 | d08:HIT d27:HIT d51:MISS d74:MISS d93:HIT | wall  41.2s
```

The two lost at `p=0.15` were a pinned dependency version and an error code —
exactly the kind of exact token a coding agent must not invent. Both ends of the
document survived; the middle did not. A stopwatch cannot see this.

### Qwen4-35B-A3B on Halogen

The default model (numbers in [benchmarks.md](benchmarks.md)). Halogen is an engine
Lemonade runs as a **container**, so it has three requirements the other engines do
not:

1. **Lemonade >= 2026.50.10.** Arch `extra` shipped 2026.48.3 at the time of writing,
   which has no Qwen4. The upstream "embeddable" Linux build works: unpack it under
   `$HOME` and point a drop-in at it.
2. **Docker**, enabled, with your user in the `docker` group (from the next login).
3. **lemond must use Docker, not Podman.** lemond picks Podman whenever `podman` is
   on its `PATH`, and the 2026.48.3 package's unit points `CONTAINER_HOST` at rootless
   Podman. Halogen's image lives in Docker, so with Podman installed the backend looks
   uninstalled and **the Qwen4 model silently disappears from the model list**. No
   error, just a shorter list.

A drop-in that covers 1 and 3
(`~/.config/systemd/user/lemond.service.d/override.conf`):

```ini
[Service]
ExecStart=
ExecStart=%h/lemonade-dist/<version>/lemond
# lemond prefers Podman whenever it is on PATH; give it a PATH where only docker is.
UnsetEnvironment=CONTAINER_HOST
Environment=PATH=%h/lemonade-dist/path-docker-only:/usr/local/bin
```

with `path-docker-only/` holding symlinks to `/usr/bin/docker`, `sh`, `bash` and `env`.
(`/bin` cannot go on that `PATH`: on Arch it is a symlink to `/usr/bin`, Podman
included.) Then:

```sh
systemctl --user daemon-reload
ai start lemonade
lemonade backends install halogen:rocm       # the installer does this when Docker exists
lemonade pull Qwen4-35B-A3B-Halogen          # ~37.5 GB, 19 GB of it stays on SSD
curl -s localhost:13305/api/v1/models        # Qwen4-35B-A3B-Halogen must be listed
```

Qwen4 accepts `reasoning_effort` `none`, `low`, `high` and `xhigh`, and returns
**HTTP 400 for `medium`**: a client menu copied from an older model must drop it.

### lemond starts off, on purpose

The installer does **not** enable `lemond`. A coding-grade model holds roughly
17-22 GB resident, and this machine is a laptop before it is a server — paying
that on every boot for something used in bursts is the wrong trade. Lemonade
loads the model lazily, so starting on demand costs only the daemon:

```sh
ai start lemonade          # near-instant; the model loads on the first request
ai stop  lemonade          # frees the RAM
```

If a box really is a dedicated inference server, opt in at install time:

```sh
LEMOND_AUTOSTART=1 ./installers/lemonade.sh
```

`ai enable all` still does exactly what it says and will enable `lemond` too.
That is your call; the installer simply stops making it for you, and it never
disables a unit you enabled yourself.

`lemond` and `unsloth-studio` are **user** services; `ollama`/`heimdall-*` are
**system** services. `ai` picks the right `systemctl` so you never have to
remember which is which — that distinction is the single most forgettable thing
here.

## Unsloth: venv vs Studio

Two different things share the name, and only one of them is a service.

| | What it is | How you use it |
|---|---|---|
| `~/ai/unsloth` (the venv) | a **library** — torch/triton/bitsandbytes pinned for gfx1151 | `unsloth-venv`, or import it from a training script |
| `unsloth-studio` (the unit) | a **server** — the Studio UI + OpenAI-compatible API on `:8888` | `ai start unsloth` |

Studio installs itself under `~/.unsloth` and owns `~/.local/bin/unsloth`; this
repo only wraps that binary in a user unit. If Studio is not installed, the
`unsloth` module says so and installs no unit rather than shipping one that
cannot start — so `ai start unsloth` would answer:

```
Failed to start unsloth-studio.service: Unit unsloth-studio.service not found.
```

The fix is two steps, in order:

```sh
# 1. install Studio itself — see https://docs.unsloth.ai/
# 2. let this repo wrap it
./install.sh --target unsloth
ai start unsloth
```

If your Studio lives somewhere other than `~/.local/bin/unsloth`, point the
module at it in `local.conf`:

```sh
KINN_STUDIO_BIN="/path/to/unsloth"
```

The unit is a template — that path is substituted into `ExecStart`/`ExecStop`
at install time, so the plan keeps comparing like with like.

Studio prints its URL and a fresh API key when it starts, so:

```sh
ai logs unsloth            # URL + API key
```

The unit binds `127.0.0.1` and never passes `--cloudflare`/`--secure`, both of
which would publish this machine on a public internet URL.

## Adding a service

`bin/ai` renders `status`, `list` and `help` from one registry at the top of the
file. A new service is one row in each table plus its group membership:

```sh
USER_UNITS=(lemond unsloth-studio)          # or SYS_UNITS for a root unit
DESC[my-unit]="My Thing"
ADDR[my-unit]=":1234"
AI_GROUPS[ai]="lemond ollama unsloth-studio my-unit"
```

It then appears in `ai help`, `ai list` and `ai status` automatically, and
`ai <verb> my-unit` routes to the right `systemctl` scope. There is no second
place to update — `ai help` has no hardcoded list of units, and `tests/run.sh`
asserts every registered unit actually shows up in both `help` and `list`.

`ai list` marks anything whose unit file is missing as **not installed** rather
than hiding it, so a service you provisioned but never installed is visible
instead of silently absent.
