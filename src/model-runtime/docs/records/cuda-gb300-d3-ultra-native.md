# vllm-sr/d3-ultra on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/d3-ultra` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `52ba9e7a00402f9560c7fba8c039608e7ddee7fb`
- Model SHA-256 `9ee89147a8accca45747b3c03558a407f633b76f51bba7a4429d2714a0bab813`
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
| 1 | `cuda:sm_103` | 5/5 | 53,317 MiB |
| 2 | `cuda:sm_103` | 5/5 | 53,319 MiB |

## Native comparisons

Panel SHA-256 for `panel.json` was `1ed07920719c56a57de8b793c7f32ed52734e780295b08b2714801172e8b55e4`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `cpu` | 5/5 |
| `cpu:x86_64:avx2:bf16_emulated@bfloat16` | 5/5 |
| `cpu:x86_64:avx512:bf16_native:amd:zentorch@bfloat16` | 5/5 |
| `cpu:x86_64:avx512:bf16_native:amd@bfloat16` | 5/5 |
| `cpu@bfloat16` | 5/5 |
| `rocm` | 5/5 |
| `rocm:gfx942` | 5/5 |

The panel targets 19 requests and 68 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The runtime checks probabilities and Noul at 0.02. Score and decision changes are reported separately.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 0/68 | 64/68 | 0 | 1 | 0.336058 | 0.19568 |
| Package vs Start 2 | 0/68 | 64/68 | 0 | 1 | 0.336058 | 0.19568 |
| Start 1 vs Start 2 | 68/68 | 68/68 | 0 | 0 | 0 | 0 |

- Package vs Start 1 had 0/19 requests exact, 68/68 questions checked, max Noul difference 0.0501197, max confidence difference 0.565035, usage changes on marker-text.
  - 4 outliers or missing rows include `marker-text/domain`, `marker-text/reasoning`, `marker-text/difficulty`, `long-text/domain`.
- Package vs Start 2 had 0/19 requests exact, 68/68 questions checked, max Noul difference 0.0501197, max confidence difference 0.565035, usage changes on marker-text.
  - 4 outliers or missing rows include `marker-text/domain`, `marker-text/reasoning`, `marker-text/difficulty`, `long-text/domain`.
- Start 1 vs Start 2 had 19/19 requests exact, 68/68 questions checked, max Noul difference 0, max confidence difference 0.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The full result above includes the literal-marker request. The table separates its questions for diagnosis. The native prompt encoder treats markers in user input as text. The captured token counts alone cannot determine the cause of any score change.

| Comparison | Marker questions within 0.02 | Other questions within 0.02 | Largest probability difference on other questions |
| --- | ---: | ---: | ---: |
| Package vs Start 1 | 0/3 | 64/65 | 0.0238527 |
| Package vs Start 2 | 0/3 | 64/65 | 0.0238527 |

On the marker request the package counted 278 input tokens and Start 1 counted 284.
On the marker request the package counted 278 input tokens and Start 2 counted 284.

### Literal text diagnostic

A separate package process encoded the user-supplied markers as ordinary text and kept the template control tokens. Both calls used the original marker request. The captured token IDs repeated exactly. The tables above keep the original package scores.

The package counted 278 input tokens before this change and 284 in the diagnostic.

| Diagnostic package vs | Within 0.02 | Changed decisions | Max probability difference | Input tokens |
| --- | ---: | ---: | ---: | ---: |
| Original package | 0/3 | 0 | 0.335396 | 278 |
| Start 1 | 3/3 | 0 | 0.00650284 | 284 |
| Start 2 | 3/3 | 0 | 0.00650284 | 284 |
| Engine | 3/3 | 0 | 0.00650284 | 284 |

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/d3-ultra -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 53,644 MiB at readiness.
Visible compute processes used 51,982 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
The public image request returned HTTP 200.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.
The Decision 3 panel used a separate 4.0 listener.

The panel targets 19 requests and 68 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The runtime checks probabilities and Noul at 0.02. Score and decision changes are reported separately.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 0/68 | 64/68 | 0 | 1 | 0.336058 | 0.19568 |

- Package vs Engine had 0/19 requests exact, 68/68 questions checked, max Noul difference 0.0501197, max confidence difference 0.565035, usage changes on marker-text.
  - 4 outliers or missing rows include `marker-text/domain`, `marker-text/reasoning`, `marker-text/difficulty`, `long-text/domain`.

## Earlier checks on stored evidence

Replaying the saved calls reproduced 64/68 against the original package on each native start and Engine. Excluding the marker request, the lowest match count across the four shot pairings and three comparisons was 64/65. In a separate package run, treating marker spellings in user text as literal text matched all three marker questions against both native starts and Engine in every shot pairing. The original panel counts exclude this diagnostic. The long-text domain probability delta of 0.023853 in the earlier run was independent of the marker input.

## GB300 follow-up on 2026-12-31

Using the second response to each request, the package matched 64/68 against each native start and Engine. The primary run recorded fresh kernel settings. The two cold starts with the reviewed entries each matched 5/5 startup checks and agreed exactly on 68/68 answers. A separate tokenization change recovered the three marker questions. The long-text reasoning Noul gap is 0.026191 even though the observed input-token vectors match. Against native, the first Engine response differed on three long-text answers within tolerance. The second matched all 68 exactly.

Engine used the installed standalone Router and model runtime on loopback. The native startup checks exercised the source registry.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
