# vllm-sr/d3 on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/d3` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `cbff3a3cb0b074b6585fe9f747b9f9f5557a0e75`
- Model SHA-256 `0e439bebbbbf80d9e1b601c56c55a6fc3a6502b4e396cbbb5f3c3f3acc1d607b`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `12.8`, PyTorch `2.10.0+cu128`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`
- FLA `0.5.2` and Triton `3.6.0`. The runtime used traced kernel lookups and a 4.0 listener.

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of package parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 5/5 | 53,491 MiB |
| 2 | `cuda:sm_103` | 5/5 | 53,492 MiB |

## Native comparisons

Panel SHA-256 for `panel.json` was `d0c4b8c8389312eecb1d8575f06c200a925450d770e9cfc90c1e793827d7cf88`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `cpu` | 5/5 |
| `cpu:x86_64:avx2:bf16_emulated@bfloat16` | 5/5 |
| `cpu:x86_64:avx512:bf16_native:amd:zentorch@bfloat16` | 5/5 |
| `cpu:x86_64:avx512:bf16_native:amd@bfloat16` | 5/5 |
| `cpu@bfloat16` | 5/5 |
| `rocm` | 5/5 |

The panel targets 19 requests and 68 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The runtime checks probabilities and Noul at 0.02. Score and decision changes are reported separately.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 4/68 | 65/68 | 0 | 1 | 0.161151 | 0.247027 |
| Package vs Start 2 | 2/68 | 65/68 | 0 | 1 | 0.162441 | 0.249337 |
| Start 1 vs Start 2 | 56/68 | 68/68 | 0 | 0 | 0.0171935 | 0.0144759 |

- Package vs Start 1 had 0/19 requests exact, 68/68 questions checked, max Noul difference 0.0825326, max confidence difference 0.333986, usage changes on marker-text.
  - 3 outliers or missing rows include `marker-text/domain`, `marker-text/reasoning`, `marker-text/difficulty`.
- Package vs Start 2 had 0/19 requests exact, 68/68 questions checked, max Noul difference 0.0825326, max confidence difference 0.333986, usage changes on marker-text.
  - 3 outliers or missing rows include `marker-text/domain`, `marker-text/reasoning`, `marker-text/difficulty`.
- Start 1 vs Start 2 had 8/19 requests exact, 68/68 questions checked, max Noul difference 0.00511712, max confidence difference 0.0257903.

- Package vs Start 1 has incomplete or invalid responses. Treat these counts as diagnostic.
- Package vs Start 2 has incomplete or invalid responses. Treat these counts as diagnostic.
- Start 1 vs Start 2 has incomplete or invalid responses. Treat these counts as diagnostic.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The first start in an earlier attempt failed the golden-answer determinism check. Its second start matched 5/5. The tables show a fresh two-start run with the same checks. The earlier failure remains unresolved.

Two further attempts failed the same check during recording, including one with `CUBLAS_WORKSPACE_CONFIG=:4096:8`. The two starts in the tables reused the original measured kernel choices, golden answers and package panel. Both set `CUDA_LAUNCH_BLOCKING=1` and recorded each pair of golden outputs. The exact comparison stayed enabled. These diagnostics do not establish repeatability under normal asynchronous execution.

- Package had differing repeated responses on 8/19 requests.
- Start 1 had differing repeated responses on 9/19 requests.
- Start 2 had differing repeated responses on 6/19 requests.

These differences invalidate the full repeatability check. One unstable request was the literal marker case on Start 1. The separate marker experiment cannot establish parity and is excluded from the counts.

The full result above includes the literal-marker request. The table separates its questions for diagnosis. The native prompt encoder treats markers in user input as text. The captured token counts alone cannot determine the cause of any score change.

| Comparison | Marker questions within 0.02 | Other questions within 0.02 | Largest probability difference on other questions |
| --- | ---: | ---: | ---: |
| Package vs Start 1 | 0/3 | 65/65 | 0.0147589 |
| Package vs Start 2 | 0/3 | 65/65 | 0.0186625 |

On the marker request the package counted 323 input tokens and Start 1 counted 341.
On the marker request the package counted 323 input tokens and Start 2 counted 341.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/d3 -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 53,296 MiB at readiness.
Visible compute processes used 51,986 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
The public image request returned HTTP 200.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.
The Decision 3 panel used a separate 4.0 listener.

The panel targets 19 requests and 68 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The runtime checks probabilities and Noul at 0.02. Score and decision changes are reported separately.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 31/68 | 65/68 | 0 | 1 | 0.159993 | 0.246437 |

- Package vs Engine had 1/19 requests exact, 68/68 questions checked, max Noul difference 0.0781683, max confidence difference 0.335754, usage changes on marker-text.
  - 3 outliers or missing rows include `marker-text/domain`, `marker-text/reasoning`, `marker-text/difficulty`.

- Package vs Engine has incomplete or invalid responses. Treat these counts as diagnostic.

Repeated Engine responses differed on 7 of 19 requests. The affected requests were `json`, `marker-text`, `long-text`, `questions-12`, `multiple-images`, `video`, `two-videos`. The deployment reached readiness, but these differences invalidate the repeatability check. The scores above are diagnostic.

The Engine attempt did not meet all capture checks. The recipe retains its prior tested hardware list.

## Earlier checks on stored evidence

Replaying the saved calls reproduced 65/68 against the original package on each native start and Engine. Excluding the marker request, the lowest match count across the four shot pairings and three comparisons was 64/65. In a separate package run, treating marker spellings in user text as literal text matched all three marker questions against both native starts and Engine in every shot pairing. The original panel counts exclude this diagnostic. The separate request is usable for diagnosis despite the repeatability failure. Original repetitions differed on 8/19 package requests, 9/19 and 6/19 native requests, and 7/19 Engine requests. The second start's long-text domain probability varied by 0.024695 across repetitions.

## GB300 follow-up on 2026-12-31

Using the second response to each request, the package matched 65/68 and 65/68 against the native starts and 64/68 against Engine. The primary run recorded fresh kernel settings. With the reviewed registry entries, the first cold start matched 5/5. The second stopped before readiness when a repeated reasoning answer moved by 0.000504. Startup requires exact repeats before the numerical tolerance applies. Reproduce and address the instability before enabling these settings.

Engine used the installed standalone Router and model runtime on loopback. The native startup checks exercised the source registry.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
