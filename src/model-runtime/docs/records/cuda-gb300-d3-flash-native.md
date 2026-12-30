# vllm-sr/d3-flash on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/d3-flash` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
This record covers the default package only.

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

## Recipe Engine

No released Engine evidence accompanies this native run. The published recipe remains unverified on GB300.
