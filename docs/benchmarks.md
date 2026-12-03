# Measured on this hardware

Ryzen AI MAX+ PRO 395 · Radeon 8060S (gfx1151) · 128 GB unified.

## Inference — Qwen3.8-27B, Q4, MTP weights

**Current: Lemonade, llama.cpp Vulkan.** Controlled sweep, same flags, 64k
context, only the variable under test changing:

| Config | Decode |
|---|---|
| **f16 KV + `--kv-unified`, MTP n=3** | **24.58 tok/s** |
| q8_0 KV | 22.27 |
| no speculation | 22.66 |
| `--spec-draft-n-max 4` | 22.49 |

Quantised KV is a decode **penalty** here, not a saving (+10.4% for f16), and
n=4 measured worse than n=3. Depth ladder on the winning config:

| Depth | Decode | Time to first token |
|---|---|---|
| 8k | 24.60 | 32.4 s |
| 16k | 23.35 | 67.2 s |
| 32k | 20.75 | **163.8 s** |

Decode barely decays; **time to first token is the cost** — prefill is
~200-250 tok/s on this path.

**Older: ROCm**, kept for the record:

| Engine | Generation | Prefill | Notes |
|---|---|---|---|
| Ollama | 18.3–18.6 tok/s | 63 → 122 tok/s warm | pure eval time, 100% GPU, 17 GB |
| Lemonade | 17.5–17.6 tok/s | — | includes HTTP overhead, q8_0 KV |

Both are llama.cpp on ROCm, so they land in the same place.

## Inference — Qwen3.8-Flash-Next (SPARSE), Strata

The dense numbers above are a **bandwidth wall**: 17.5 GB of weights read per
token against ~256 GB/s, which is why two independent engines agree to within
2.6%. A sparse model reads 10 of 512 experts per token instead, and is the only
thing measured here that goes past it.

Strata 0.2.11 / engine 0.1.57, Qwen3.8-Flash-Next UD-IQ4_XS, 70 W, prompts taken
from llama.cpp's own C++ sources, 256 generated tokens, **warm medians of 3 fresh
processes per length**:

| prompt | decode | prefill | TTFT | dense 27B decode | dense 27B TTFT |
|---|---|---|---|---|---|
| 8k | **49.6 tok/s** | 1,116 tok/s | **7.9 s** | 24.6 | 32.4 s |
| 32k | **55.4 tok/s** | 1,083 tok/s | **31.0 s** | 20.8 | 163.8 s |
| 131k | **47.7 tok/s** | 1,135 tok/s | **116.0 s** | — | cannot run |

- **2.0x decode / 4.1x TTFT at 8k; 2.7x / 5.3x at 32k**, and **lossless** — no
  part of the prompt is dropped, unlike speculative prefill.
- **Prefill is flat with depth** (~1,100 tok/s from 8k to 131k). The dense path's
  163.8 s to first token at 32k was this laptop's real cost; it is not a tokens
  per second problem.
- **Decode is not monotonic**: 32k measures faster than 8k. Reproduced, not noise.

Two measurement traps worth inheriting:

- **The first run at any new length is 30-36% slower** (32k: 38.3 cold, 55.4
  warm). The experts are served from page cache, so a new depth faults them in
  from SSD. Discard run 1 or report it separately.
- **Engine-level and API-level numbers are not comparable.** Through the same
  harness and prompts as the dense path, decode reads 34.9-39.0 tok/s against
  Lemonade's 24.6 — the honest same-instrument pair. The table above is the
  engine measuring itself on different prompts.

Setup, the two flags that prevent an out-of-memory kill, and why hugepages must
*not* be reserved: [strata.md](strata.md).

```mermaid
flowchart LR
    A["quant variant"] -.->|"no effect"| G["~18 tok/s<br/>generation"]
    B["MTP weights"] -.->|"no effect"| G
    C["flash attention"] -.->|"no effect"| G
    C ==>|"2x"| P["prefill<br/>63 → 122 tok/s"]
    BW["memory bandwidth"] ==>|"the only lever"| G

    classDef n fill:#3d1f1f,stroke:#ff6b6b,color:#fff
    classDef y fill:#1a3d2e,stroke:#4ade80,color:#fff
    class A,B,C n
    class BW,P,G y
```

**Generation is memory-bandwidth-bound.** A dense 27B at Q4 is ~17 GB and every
token re-reads the weights. On ROCm no quantisation variant, MTP build or
attention flag moved it. On Vulkan, f16 KV (+10.4% over q8_0) and MTP n=3
(+8.5% over no speculation) are measured gains, and that is the whole of the
headroom. Flash attention *does* roughly double prefill, which is
compute-bound — worth keeping for long prompts.

`qwen3.8:27b` and `qwen3.8:27b-mtp-q4_K_M` are the **same blob** in Ollama
(identical digest `22130167c4c2`). There is no faster tag to switch to.

## Training — 4-bit LoRA, Qwen3-0.6B

| | |
|---|---|
| 5 steps | 3.1 s → **1.5 s** with `TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL=1` |
| Loss | 5.1551 → 3.8377 (identical both ways) |
| Peak VRAM | 0.71 GiB |

That flag is set in `files/profile.d/rocm.sh`.

## Dead ends on RDNA 3.5

| Variant | Why not |
|---|---|
| `nvfp4` | NVIDIA Blackwell FP4 |
| `mxfp8` | needs FP8 hardware; RDNA 3.5 has none |
| `mlx`, `mlx-bf16` | Apple Silicon |
| `q8_0`, `bf16` | 2–4× the bytes, and you are bandwidth-bound |
| NPU (`amdxdna`) | no utilisation counter, no PyTorch path |
