# Measured on this hardware

Ryzen AI MAX+ PRO 395 · Radeon 8060S (gfx1151) · 128 GB unified.

## Inference — Qwen4-35B-A3B (sparse MoE): current default

This is what halomarchy sets up today, and the default since 2026-12-13.

Exactly what runs:

| | |
|---|---|
| Server | Lemonade **2026.50.10** (upstream embeddable Linux build) |
| Engine | **Halogen 0.22.4**, ROCm container `halogen:rocm` (image `sha256:c91a93e8…`) |
| Model | `Qwen4-35B-A3B-Halogen` = `peonist-ai/halogen-qwen4-35b-a3b-ht4` |
| Quantization | Halogen **HT4** (4-bit) weights 18.4 GB · n-gram (PLE) table 20.5 GB, read from SSD through the page cache · speculative drafter 0.5 GB · vision 0.9 GB |
| Context | 262,144 |
| Requests | `temperature 0`, `reasoning_effort: none` |

Measured 2026-12-13 on AC + the `performance` profile, through the same request
harness for every engine, runs 2-3 of 3. **Decode** is `usage.completion_tokens` over
wall time for a non-streaming 800-token **prose** answer (a technical essay), never SSE
chunks. Code decodes faster than prose with a speculative drafter, because more of
its tokens are guessed right; this table is the prose figure.

| Engine · model | Decode | Prefill @2.6k / 8.7k / 16.9k | First answer @31k / 60k / 110k |
|---|---|---|---|
| **Halogen 0.22.4 · Qwen4-35B-A3B** | **106.0 tok/s** | 2,990 / 3,140 / 3,110 | **10.5 / 19.7 / 36.9 s** |
| Loom · Qwen4-35B-A3B UD-Q4_K_XL | 103.5 | 3,100 / 3,500 / 3,540 | 8.9 / 17.5 / 32.3 s |
| Strata · Qwen3.8-Flash-Next | 39.1 | 550 / 670 / 685 | — |
| llama.cpp Vulkan · Qwen3.8-27B (dense) | 25.0 | 315 / 313 / 301 | 163.8 s @32k |

Both Qwen4 engines retrieved **5/5 planted facts** (`tools/needle-retrieval.py`) at 32k
and 115k, called tools correctly and read images. Halogen then passed 5/5 at 192k and
**243k** (first send 91 s, memory unchanged), so its context is set to 262,144, its
maximum.

**The tie between Halogen and Loom was broken by a real agent session**, not a
benchmark: one coding agent building the same one-shot app, monitored every 2 s.

| | Per 1k tokens written | History reused between turns | Memory held |
|---|---|---|---|
| **Halogen** | **9.4 s · 0.18 Wh** | **95%** | **21.7 GiB, flat** |
| Loom | 14.9 s · 0.30 Wh | 42% | 51.7 → 68.2 GiB |

Loom's cache resumes only at 16,384-token checkpoints, so every agent turn re-reads
~20k tokens. Its memory is a 19 GiB n-gram table held in GPU memory, a ~16 GiB
prefill scratch and a 1M-context pool reserved at load. Halogen reads the n-gram
table from the SSD through the page cache (~1 GiB working set). Both held ~69 W
package power, ~80 °C, no throttling. Compare per-token figures only: the two runs
wrote different amounts.

**Several requests at once** (slots kept full for 60 s): Halogen tops out at
**~180 tok/s total from 4 streams** (100 at 1, 180 at 4, 167 at 8, 180 at 16).
That ceiling is `HALOGEN_KV_SLOTS=4`, Halogen 0.22.4's default, which Lemonade does
not pass through. The same image run by hand with 16 slots reached 220 at 8 and
**320 at 16** streams, with single-stream speed unchanged. Halogen 0.23+ defaults to
8 slots.

## History: earlier engines and models

Everything below this point is history. It is kept because the numbers were
measured and still explain the hardware. The Strata, strix-llama, Ollama and
Unsloth modules, and the ROCm/PyTorch packages behind the training figures,
were removed from halomarchy on 2026-12-23. Qwen4-35B-A3B on Halogen (above)
superseded them.

## Inference — Qwen3.8-27B, Q4, MTP weights (before 2026-12-13)

**Then current: Lemonade, llama.cpp Vulkan.** Controlled sweep, same flags, 64k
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

The Strata setup guide (the two flags that prevent an out-of-memory kill, and
why hugepages must *not* be reserved) was removed with the `strata` module on
2026-12-23. It remains in git history.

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

That flag was set in `files/profile.d/rocm.sh`, removed with the `environment`
module on 2026-12-23.

## Dead ends on RDNA 3.5

| Variant | Why not |
|---|---|
| `nvfp4` | NVIDIA Blackwell FP4 |
| `mxfp8` | needs FP8 hardware; RDNA 3.5 has none |
| `mlx`, `mlx-bf16` | Apple Silicon |
| `q8_0`, `bf16` | 2–4× the bytes, and you are bandwidth-bound |
| NPU (`amdxdna`) | no utilisation counter, no PyTorch path |
