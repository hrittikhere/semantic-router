# vllm-sr/d3-ultra on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/d3-ultra` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
This record covers the default package only.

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

## Recipe Engine

No released Engine evidence accompanies this native run. The published recipe remains unverified on GB300.
