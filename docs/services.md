# Services

```mermaid
flowchart TB
    subgraph USER["systemctl --user"]
        LEMOND["lemond<br/>Lemonade Server"]
    end
    subgraph SYSTEM["systemctl (sudo)"]
        HELPER["heimdall-helper<br/><i>root</i>"]
        DAEMON["heimdall-daemon<br/><i>you</i>"]
    end

    C1(["OpenAI clients<br/>opencode · agents · curl"]) -->|":13305"| LEMOND
    WEB(["browser"]) -->|":13305 · :9000 ws"| LEMOND
    LEMOND -->|"docker"| HALOGEN(["Halogen container<br/>Qwen4-35B-A3B"])
    HELPER -->|"0660 socket<br/>/run/heimdall<br/>group: heimdall"| DAEMON
    DAEMON -->|"gRPC over Tailscale"| HUB(["Heimdall hub"])

    classDef u fill:#1a3d2e,stroke:#4ade80,color:#fff
    classDef s fill:#1e3a5f,stroke:#4a9eff,color:#fff
    classDef c fill:#3d3416,stroke:#fbbf24,color:#fff
    class LEMOND u
    class HELPER,DAEMON s
    class C1,WEB,HUB,HALOGEN c
```

| Unit | Scope | Listens | Notes |
|---|---|---|---|
| `lemond` | **user** | `:13305` http, `:9000` ws | AMD-native; own ROCm runtime for gfx1151, Halogen in Docker. **On-demand — not enabled at boot** |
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
ai status lemond           # one unit
ai list                    # every target and unit, with live state
ai list groups             # just the group targets
ai list units              # just the units (marks any that are not installed)

ai start  lemonade         # alias for lemond
ai stop   lemond
ai restart heimdall        # group: helper + daemon
ai start  ai               # group: lemond
ai stop   all

ai enable all              # persist across reboots
ai disable lemond

ai logs lemond             # follow journal (routes user vs system)
```

### Which engine is actually running

`ai status` names a non-default engine, because that choice outlives the shell
that made it — `ai start` inherits whatever the config last named, and an engine
swapped for speed may be trading away accuracy:

```
  ✓  Lemonade Server      :13305 http, :9000 ws  active/disabled
  · custom engine: vulkan_bin=~/my-llama/bin/llama-server
```

No line means the server's own build. To go back to it:

```sh
lemonade config set llamacpp.vulkan_bin=builtin
```

The key wants the path to the binary, not the directory. Given a directory it
fails with `Failed to execute: <dir>`. A client that selects an engine per run
should set the key on every launch rather than only when asked to change, so
the engine is never inherited from last time.

### Checking retrieval before trusting a faster engine

A faster engine or a longer context is only a win if the model still sees the
whole prompt. `tools/needle-retrieval.py` plants five distinctive values at
8/27/51/74/93% depth, asks for them back, and exits non-zero if any are missing:

```sh
tools/needle-retrieval.py --url http://127.0.0.1:13305/api --model Qwen4-35B-A3B-Halogen --label control
```

Run an unfiltered control first. If it does not score 5/5, the harness or the
model is at fault, not the engine. A stopwatch cannot see a dropped fact.

### Qwen4-35B-A3B on Halogen

The default model (numbers in [benchmarks.md](benchmarks.md)). Halogen is an engine
Lemonade runs as a **container**, so it has three requirements Lemonade's
llama.cpp backend does not:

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

`lemond` is a **user** service; `heimdall-*` are **system** services. `ai`
picks the right `systemctl` so you never have to remember which is which —
that distinction is the single most forgettable thing here.

## Adding a service

`bin/ai` renders `status`, `list` and `help` from one registry at the top of the
file. A new service is one row in each table plus its group membership:

```sh
USER_UNITS=(lemond my-unit)                 # or SYS_UNITS for a root unit
DESC[my-unit]="My Thing"
ADDR[my-unit]=":1234"
AI_GROUPS[ai]="lemond my-unit"
```

It then appears in `ai help`, `ai list` and `ai status` automatically, and
`ai <verb> my-unit` routes to the right `systemctl` scope. There is no second
place to update — `ai help` has no hardcoded list of units, and `tests/run.sh`
asserts every registered unit actually shows up in both `help` and `list`.

`ai list` marks anything whose unit file is missing as **not installed** rather
than hiding it, so a service you provisioned but never installed is visible
instead of silently absent.
