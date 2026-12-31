# vllm-sr/mobius-1 on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/mobius-1` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `e17c4ecd996d9f798a9ac6d5f3c2544ee79ea729`
- Model SHA-256 `8e12d367605417b169cba87ae1ce36f107b81bfd8928e887c5c71f262a726424`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `13.0`, PyTorch `2.14.1+cu130`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of package parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 3/3 | 58,545 MiB |
| 2 | `cuda:sm_103` | 3/3 | 58,543 MiB |

Native launch limits were 16,384 batched tokens and 1,024 sequences.

## Native comparisons

Panel SHA-256 for `vela-requests.jsonl` was `0d4ca2b6b7bbcd4719e879b19360d8558cbbbf79dca1c3be7bd844ae3b347dd8`.

The input generator was `vela_reference.py`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `rocm:gfx942` | 3/3 |

The panel targets 12 requests and 32 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 0/32 | 32/32 | 0 | 8 | 0.00167686 | 0 |
| Package vs Start 2 | 0/32 | 32/32 | 0 | 8 | 0.00167686 | 0 |
| Start 1 vs Start 2 | 32/32 | 32/32 | 0 | 0 | 0 | 0 |
| Package vs Package batched | 8/32 | 32/32 | 0 | 0 | 0.000185907 | 0 |
| Start 1 vs Start 1 batched | 0/32 | 32/32 | 0 | 0 | 0.000980318 | 0 |
| Start 2 vs Start 2 batched | 0/32 | 32/32 | 0 | 0 | 0.000980318 | 0 |
| Package batched vs Start 1 batched | 0/32 | 32/32 | 0 | 8 | 0.00221986 | 0 |
| Package batched vs Start 2 batched | 0/32 | 32/32 | 0 | 8 | 0.00221986 | 0 |

- Package vs Start 1 had 0 question errors or missing comparisons, 0 span changes, panel-specific comparison 27/32 at 0.00018590688705444336.
- Package vs Start 2 had 0 question errors or missing comparisons, 0 span changes, panel-specific comparison 27/32 at 0.00018590688705444336.
- Start 1 vs Start 2 had 0 question errors or missing comparisons, 0 span changes, panel-specific comparison 32/32 at 0.00018590688705444336.
- Package vs Package batched had 0 question errors or missing comparisons, 0 span changes, package batch baseline.
- Start 1 vs Start 1 batched had 0 question errors or missing comparisons, 0 span changes, panel-specific comparison 28/32 at 0.00018590688705444336.
- Start 2 vs Start 2 batched had 0 question errors or missing comparisons, 0 span changes, panel-specific comparison 28/32 at 0.00018590688705444336.
- Package batched vs Start 1 batched had 0 question errors or missing comparisons, 0 span changes, panel-specific comparison 26/32 at 0.00018590688705444336.
- Package batched vs Start 2 batched had 0 question errors or missing comparisons, 0 span changes, panel-specific comparison 26/32 at 0.00018590688705444336.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The v0.5.0 CUDA image failed the Lanczos resize check. Both native starts used an isolated environment with image support. The Engine results below cover the v0.5.0 CUDA image separately.

The panel includes eight text requests and four synthetic color cards. The pinned package provided the individual reference answers. Its packed forward pass covered Choice and Noul, with spans read per request. PDF and video are outside this panel.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 1. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/mobius-1 -e --platform cuda --max-num-batched-tokens 16384 --max-num-seqs 1024` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The deployment did not reach a verified ready GPU endpoint.

The v0.5.0 CUDA image contained `vllm-srun 0.2.0`. The runtime reported no installed family for `vllm-sr/mobius-1`. Its installed packages lacked the MOBIUS implementation and family registration. The pinned files passed the cache digest check before this failure.

The proposed NVIDIA settings ran with the checked-out runtime in the separate environment. Test a release containing the MOBIUS family and the required image support before marking this recipe verified.
No completed Engine comparison was available.

The Engine attempt did not meet all capture checks. The recipe retains its prior tested hardware list.

## Earlier checks on stored evidence

The native comparison matched 32/32 at 0.02 and 27/32 under the measured batching tolerance. Eight text requests differed in usage. The follow-up below compares runtime batches and single requests at the proposed NVIDIA limits. The package span readout still runs per request.

A separate Linux ARM64 CPU check used the upstream `vllm-sr-cuda` image index `sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`. The runtime registry contains the pinned revision. The bundled PyTorch `2.10.0+cu128` failed the antialiased Lanczos resize on a small uint8 tensor. The MOBIUS plugin was registered, but its `lanczos_available()` returned false. Text serving remains untested on this image. This check loaded no weights and made no GPU requests.

## GB300 follow-up on 2026-12-31

The proposed NVIDIA settings of 16,384 batched tokens and 1,024 sequences were active for text and inline-image smoke requests. This did not measure throughput at those limits. Native starts matched 3/3 twice. The native and Engine answers agreed within each batch mode. All 32 decisions and span boundaries agreed with the package. The package batches Choice and Noul forward passes but computes span readouts per request. At the measured package tolerance of 0.000185907, 27/32 singleton and 26/32 packed questions passed. All 32 meet 0.02. Eight requests also differ in input usage. Keep the NVIDIA configuration unverified.

The published ARM64 CUDA build lacks the required Lanczos support. The test used the pinned base plus the verified custom PyTorch 2.14.1+cu130 layer from manifest `sha256:c3939d7e6e0863621a458475d6af6eef75bec3cae57356ec222243b294f7b89b`. The installed Router ran on loopback. Its managed model card checked zero startup answers. Native startup checks are separate. A stock CLI or Helm rollout remains unverified.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
