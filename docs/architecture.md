# Architecture

## The stack, bottom to top

```mermaid
flowchart BT
    subgraph HW["Hardware"]
        CPU["Ryzen AI MAX+ PRO 395<br/>16 Zen 5 cores · 32 threads"]
        IGPU["Radeon 8060S iGPU<br/>gfx1151 · RDNA 3.5 · 40 CU"]
        MEM["128 GB LPDDR5X<br/>256-bit, unified"]
    end

    subgraph KERN["Kernel (Omarchy)"]
        AMDGPU["amdgpu<br/>GTT raised to 112 GiB"]
    end

    subgraph RT["Userspace (Omarchy)"]
        DOCKER["Docker"]
        RADV["Mesa RADV<br/>Vulkan"]
    end

    subgraph HM["Installed by halomarchy"]
        LEMON["lemonade<br/>Lemonade :13305"]
        HALOGEN["Halogen container<br/>Qwen4-35B-A3B"]
        PW["playwright<br/>Chromium → ANGLE → Vulkan"]
        HEIM["heimdall<br/>metrics → hub"]
        AI["commands<br/>ai"]
    end

    subgraph OM["Gaming (Omarchy)"]
        STEAM["Steam · Proton<br/>GameMode · MangoHud · Gamescope"]
    end

    subgraph APP["Consumers"]
        AGENTS["coding agents<br/><i>OpenAI / Anthropic APIs</i>"]
        TESTS["browser tests<br/><i>WebGL on the GPU</i>"]
        GAMES["games"]
    end

    CPU & IGPU & MEM --> AMDGPU
    AMDGPU --> DOCKER & RADV
    DOCKER --> HALOGEN
    LEMON -->|"starts"| HALOGEN
    RADV --> PW & STEAM
    LEMON --> AGENTS
    PW --> TESTS
    STEAM --> GAMES
    AI -.->|"start / stop"| LEMON & HEIM

    classDef hw fill:#2a2a2a,stroke:#898781,color:#fff
    classDef os fill:#1c1c1c,stroke:#6e7681,color:#ddd
    classDef hm fill:#0f3a3a,stroke:#5FD7D7,color:#fff
    classDef ap fill:#151515,stroke:#9aa4ad,color:#ddd
    class CPU,IGPU,MEM hw
    class AMDGPU,DOCKER,RADV,STEAM os
    class LEMON,HALOGEN,PW,HEIM,AI hm
    class AGENTS,TESTS,GAMES ap
```

Cyan is what halomarchy installs; grey is the hardware, or what the kernel and
Omarchy already provide.

- **No ROCm SDK on the host.** Lemonade ships the ROCm runtime its llama.cpp
  backend needs, and Halogen brings its own inside the container.
- **Gaming comes from Omarchy**, not from this repo: see [gaming.md](gaming.md).
- **The NPU** is driver-present (`amdxdna`, `/dev/accel/accel0`) but nothing
  here uses it.

## One request, end to end

```mermaid
flowchart LR
    C(["client<br/>pi · opencode · Claude Code"]) -->|"HTTP :13305<br/>OpenAI or Anthropic API"| L["lemond<br/>(user unit)"]
    L -->|"first request:<br/>docker run"| H["Halogen 0.22.4<br/>4 KV slots"]
    H --> W[("HT4 weights 18.4 GB<br/>in GPU memory")]
    H --> N[("n-gram table 20.5 GB<br/>read from SSD")]
    H --> D[("drafter 0.5 GB<br/>speculative decoding")]

    classDef c fill:#151515,stroke:#9aa4ad,color:#ddd
    classDef h fill:#0f3a3a,stroke:#5FD7D7,color:#fff
    classDef d fill:#1c1c1c,stroke:#6e7681,color:#ddd
    class C c
    class L,H h
    class W,N,D d
```

`lemond` is not enabled at boot. `ai start lemonade` (or `halo up`) starts only
the daemon; the model loads on the first request and stays resident at
~22 GiB until the daemon stops.

## Memory: the number that actually constrains you

```mermaid
flowchart LR
    TOTAL["128 GB<br/>physical"] --> VRAM["4 GiB<br/>VRAM carve-out<br/>(BIOS)"]
    TOTAL --> VIS["~121 GiB<br/>OS-visible"]
    VIS --> GTT["112 GiB<br/>GTT: what the GPU<br/>can address"]
    GTT --> Q["Qwen4 on Halogen<br/>~22 GiB resident"]

    classDef n fill:#1c1c1c,stroke:#6e7681,color:#ddd
    classDef h fill:#0f3a3a,stroke:#5FD7D7,color:#fff
    class TOTAL,VRAM,VIS n
    class GTT,Q h
```

Unified memory: the GPU borrows system RAM through GTT. `amdgpu` defaults GTT
to about half of RAM (~55 GiB here), which is already enough for Qwen4 on
Halogen. This laptop raises it to 112 GiB in `/etc/modprobe.d`
(`ttm pages_limit`); halomarchy does not do that for you, because the current
model does not need it. The BIOS carve-out is kept small (4 GiB) so the rest
stays flexible.

## Install flow

```mermaid
flowchart LR
    S(["./install.sh"]) --> M1["playwright"] --> M2["heimdall"]
    M2 --> M3["lemonade"] --> M4["commands"] --> E(["ai status"])

    classDef s fill:#2d1b4e,stroke:#a970ff,color:#fff
    classDef m fill:#1e3a5f,stroke:#4a9eff,color:#fff
    class S,E s
    class M1,M2,M3,M4 m
```

Each module stands alone. `commands` runs last so `ai` lands on PATH only
after the units it controls exist.
