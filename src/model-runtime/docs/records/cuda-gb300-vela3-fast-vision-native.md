# vllm-sr/vela3-fast-vision on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/vela3-fast-vision` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `1e13154c1c2137654c79c4a08b912f0085bf9fe8`
- Model SHA-256 `2ed592892d7403c1a751ec06670d4cbaf1da9c0d248c045aced2712d164c7709`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `13.0`, PyTorch `2.14.1+cu130`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`
- Custom vision environment with torchvision `0.29.1+cu130`. This does not establish support in the stock image.

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of reference parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 4/4 | 2,986 MiB |
| 2 | `cuda:sm_103` | 4/4 | 2,989 MiB |

## Native comparisons

Panel SHA-256 for `vela-requests.jsonl` was `fb5305426ff038078d31d624f11364e9d520859bcac8e2efb601842abbaccc93`.

The input generator was `vela3v_parity.py`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `cpu` | 4/4 |
| `cuda:sm_90` | 4/4 |
| `rocm:gfx942` | 4/4 |

The panel targets 14 requests and 20 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Transformers reference vs Start 1 | 20/20 | 20/20 | 0 | 0 | 0 | 0 |
| Transformers reference vs Start 2 | 20/20 | 20/20 | 0 | 0 | 0 | 0 |
| Start 1 vs Start 2 | 20/20 | 20/20 | 0 | 0 | 0 | 0 |

- Transformers reference vs Start 1 had 0 question errors or missing comparisons, 0 span changes.
- Transformers reference vs Start 2 had 0 question errors or missing comparisons, 0 span changes.
- Start 1 vs Start 2 had 0 question errors or missing comparisons, 0 span changes.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The CUDA reference used Transformers `5.20.2` with the pinned backbone and decision head. It ran in process. The HTTP panel covers text and inline images. It omits the upstream blank state with no image because the endpoint requires input.

The v0.5.0 CUDA image’s PyTorch `2.10.0+cu128` failed the Lanczos resize check, which requires PyTorch 2.12 or later. Both successful native starts used the separate vision environment.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 1. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/vela3-fast-vision -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The deployment did not reach a verified ready GPU endpoint.

Engine mode in v0.5.0 recognized the `vela3v-encoder/1` package and reported that the image serving path was unimplemented. Startup stopped before the image request could run. The separate native resize check also found that the stock PyTorch version lacks Lanczos support.

Recheck the image endpoint with a release that implements image serving and provides compatible resize support. The isolated native result does not verify this recipe.
No completed Engine comparison was available.

The Engine attempt did not meet all capture checks. The recipe retains its prior tested hardware list.

## Earlier checks on stored evidence

Both native starts matched 20/20 against the separate reference. At that point Engine had yet to serve text or inline images.

A separate Linux ARM64 CPU check used the upstream `vllm-sr-cuda` image index `sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`. The runtime registry contains the pinned revision. The bundled PyTorch `2.10.0+cu128` failed the antialiased Lanczos resize on a small uint8 tensor. The Vela vision implementation was installed, but `require_lanczos()` requires PyTorch 2.12 or later. This check loaded no weights and made no GPU requests.

## GB300 follow-up on 2026-12-31

Two native starts matched 4/4 readiness checks each. All 14 requests and 20 questions matched the package under the family comparator on both starts and Engine. Probabilities, decisions and token usage matched. The runtime includes confidence on 12 Choice answers for which the reference omits it. Text and inline-image smoke requests both succeeded.

The published ARM64 CUDA build lacks the required Lanczos support. The test used the pinned base plus the verified custom PyTorch 2.14.1+cu130 layer from manifest `sha256:c3939d7e6e0863621a458475d6af6eef75bec3cae57356ec222243b294f7b89b`. The installed Router ran on loopback. Its managed model card checked zero startup answers. Native startup checks are separate. A stock CLI or Helm rollout remains unverified.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
