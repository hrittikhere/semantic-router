# vllm-sr/d3-flash on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/d3-flash` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `521525effa79469d899a570726547dd7f00da3af`
- Model SHA-256 `74b71d370f3d9e5731c603dafcb8af4e9134fd2c769c89c5169b031a0418799b`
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
| 1 | `cuda:sm_103` | 5/5 | 20,027 MiB |
| 2 | `cuda:sm_103` | 5/5 | 20,024 MiB |

## Native comparisons

Panel SHA-256 for `panel.json` was `4772037827cca59d6faef275f6e5d7eadddbdf1eef3c2941b455e9b2d5289a54`.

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
| Package vs Start 1 | 8/68 | 66/68 | 0 | 1 | 0.265991 | 0.127389 |
| Package vs Start 2 | 8/68 | 66/68 | 0 | 1 | 0.265991 | 0.127389 |
| Start 1 vs Start 2 | 68/68 | 68/68 | 0 | 0 | 0 | 0 |

- Package vs Start 1 had 0/19 requests exact, 68/68 questions checked, max Noul difference 0.0176853, max confidence difference 0.688699, usage changes on marker-text.
  - 2 outliers or missing rows include `marker-text/domain`, `marker-text/difficulty`.
- Package vs Start 2 had 0/19 requests exact, 68/68 questions checked, max Noul difference 0.0176853, max confidence difference 0.688699, usage changes on marker-text.
  - 2 outliers or missing rows include `marker-text/domain`, `marker-text/difficulty`.
- Start 1 vs Start 2 had 19/19 requests exact, 68/68 questions checked, max Noul difference 0, max confidence difference 0.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The full result above includes the literal-marker request. The table separates its questions for diagnosis. The native prompt encoder treats markers in user input as text. The captured token counts alone cannot determine the cause of any score change.

| Comparison | Marker questions within 0.02 | Other questions within 0.02 | Largest probability difference on other questions |
| --- | ---: | ---: | ---: |
| Package vs Start 1 | 1/3 | 65/65 | 0.00769423 |
| Package vs Start 2 | 1/3 | 65/65 | 0.00769423 |

On the marker request the package counted 323 input tokens and Start 1 counted 341.
On the marker request the package counted 323 input tokens and Start 2 counted 341.

### Literal text diagnostic

A separate package process encoded the user-supplied markers as ordinary text and kept the template control tokens. Both calls used the original marker request. The captured token IDs repeated exactly. The tables above keep the original package scores.

The package counted 323 input tokens before this change and 341 in the diagnostic.

| Diagnostic package vs | Within 0.02 | Changed decisions | Max probability difference | Input tokens |
| --- | ---: | ---: | ---: | ---: |
| Original package | 1/3 | 0 | 0.265358 | 323 |
| Start 1 | 3/3 | 0 | 0.00122382 | 341 |
| Start 2 | 3/3 | 0 | 0.00122382 | 341 |
| Engine | 3/3 | 0 | 0 | 341 |

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/d3-flash -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 20,012 MiB at readiness.
Visible compute processes used 17,862 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
The public image request returned HTTP 200.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.
The Decision 3 panel used a separate 4.0 listener.

The panel targets 19 requests and 68 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The runtime checks probabilities and Noul at 0.02. Score and decision changes are reported separately.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 42/68 | 66/68 | 0 | 1 | 0.265358 | 0.12906 |

- Package vs Engine had 3/19 requests exact, 68/68 questions checked, max Noul difference 0.0170862, max confidence difference 0.687749, usage changes on marker-text.
  - 2 outliers or missing rows include `marker-text/domain`, `marker-text/difficulty`.

## Follow-up checks

Replaying the saved calls reproduced 66/68 against the original package on each native start and Engine. Excluding the marker request, the lowest match count across the four shot pairings and three comparisons was 65/65. In a separate package run, treating marker spellings in user text as literal text matched all three marker questions against both native starts and Engine in every shot pairing. The original panel counts exclude this diagnostic.
