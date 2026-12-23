# Architecture

## The stack, bottom to top

```mermaid
flowchart BT
    subgraph HW["Hardware"]
        CPU["Ryzen AI MAX+ PRO 395<br/>32 threads"]
        IGPU["Radeon 8060S iGPU<br/>gfx1151 · RDNA 3.5"]
        NPU["XDNA NPU<br/>RyzenAI-npu5"]
        MEM["128 GB unified"]
    end

    subgraph KERN["Kernel drivers"]
        AMDGPU["amdgpu"]
        XDNA["amdxdna<br/>/dev/accel/accel0"]
    end

    subgraph RT["Userspace runtimes"]
        LROCM["Lemonade's own ROCm<br/>(shipped with the server)"]
        DOCKER["Docker<br/>Halogen container"]
        RADV["Mesa RADV<br/>Vulkan"]
    end

    subgraph TOOL["Engines"]
        LEMON["Lemonade<br/>:13305"]
        HALOGEN["Halogen<br/>Qwen4-35B-A3B"]
        CHROME["Playwright Chromium<br/>ANGLE → Vulkan"]
    end

    subgraph APP["Consumers"]
        AGENTS["opencode · agents<br/><i>OpenAI-compatible HTTP</i>"]
        TESTS["browser tests<br/><i>WebGL on the GPU</i>"]
    end

    CPU & IGPU & MEM --> AMDGPU
    NPU --> XDNA
    AMDGPU --> LROCM & DOCKER & RADV
    LROCM --> LEMON
    DOCKER --> HALOGEN
    LEMON -->|"runs"| HALOGEN
    RADV --> CHROME
    LEMON --> AGENTS
    CHROME --> TESTS

    classDef hw fill:#3d1f1f,stroke:#ff6b6b,color:#fff
    classDef k  fill:#1e3a5f,stroke:#4a9eff,color:#fff
    classDef r  fill:#2d1b4e,stroke:#a970ff,color:#fff
    classDef t  fill:#1a3d2e,stroke:#4ade80,color:#fff
    classDef a  fill:#3d3416,stroke:#fbbf24,color:#fff
    class CPU,IGPU,NPU,MEM hw
    class AMDGPU,XDNA k
    class LROCM,DOCKER,RADV r
    class LEMON,HALOGEN,CHROME t
    class AGENTS,TESTS a
```

No ROCm SDK is installed on the host. Lemonade ships the ROCm runtime its
llama.cpp backend needs, and Halogen brings its own inside the container.
Gaming (Steam, lib32 Vulkan, gamemode, MangoHud) and language runtimes come
from Omarchy, not from this repo.

The NPU is driver-present but a dead end: `amdxdna` exposes no utilisation
counter and nothing here consumes it.

## Memory: the number that actually constrains you

```mermaid
flowchart LR
    TOTAL["128 GB<br/>physical"] --> VIS["109 GiB<br/>OS-visible"]
    VIS --> VRAM["16 GiB<br/>VRAM carve-out"]
    VIS --> GTT["54.9 GiB<br/>GTT (~50% of RAM)"]
    VIS --> HOST["~54 GiB<br/>host"]
    GTT --> USABLE["what the GPU<br/>can address"]

    classDef n fill:#1e3a5f,stroke:#4a9eff,color:#fff
    classDef h fill:#1a3d2e,stroke:#4ade80,color:#fff
    class TOTAL,VIS,VRAM,HOST n
    class GTT,USABLE h
```

`amdgpu` defaults GTT to ~50% of RAM. Raise it with `ttm.pages_limit` on the
kernel cmdline if a model needs more than ~55 GiB resident.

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
