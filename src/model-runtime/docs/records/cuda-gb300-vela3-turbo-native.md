# vllm-sr/vela3-turbo on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/vela3-turbo` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `ce95e6d9e10def159fbdb39c95bfc4ff6a30b955`
- Model SHA-256 `46e4f5972d8bc512592508cef1d1645376da8704213742a6b9ed164630e8a98e`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `12.8`, PyTorch `2.10.0+cu128`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`
- Base `vllm-sr/d3-turbo` at `da17b5d0c860f7e5be6e2afebe67228b4bd24d0c`

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of package parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 4/4 | 74,934 MiB |
| 2 | `cuda:sm_103` | 4/4 | 74,905 MiB |

## Native comparisons

Panel SHA-256 for `vela-requests.jsonl` was `2801155367dec673074921ad8f66b417917e8d969b82f6b91feed02ba4f31542`.

The input generator was `vela3_d3_parity.py`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `rocm` | 4/4 |

The panel targets 40 requests and 290 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 74/290 | 275/290 | 0 | 0 | 0.0171603 | 0.0140866 |
| Package vs Start 2 | 74/290 | 275/290 | 0 | 0 | 0.0171603 | 0.0140866 |
| Start 1 vs Start 2 | 274/290 | 281/290 | 0 | 0 | 0.00306037 | 0.00174715 |

- Package vs Start 1 had 9 question errors or missing comparisons, 6 span changes.
  - 15 outliers or missing rows include `d3-0003/s6`, `d3-0006/intent`, `d3-0007/s7`, `d3-0011/intent`, `d3-0011/s4`, `d3-0017/s6`, `d3-0018/intent`, `d3-0019/s7`, `d3-0019/s9`, `d3-0022/intent`, `d3-0024/intent`, `d3-0029/intent`. The remaining 3 IDs are in the private report.
- Package vs Start 2 had 9 question errors or missing comparisons, 6 span changes.
  - 15 outliers or missing rows include `d3-0003/s6`, `d3-0006/intent`, `d3-0007/s7`, `d3-0011/intent`, `d3-0011/s4`, `d3-0017/s6`, `d3-0018/intent`, `d3-0019/s7`, `d3-0019/s9`, `d3-0022/intent`, `d3-0024/intent`, `d3-0029/intent`. The remaining 3 IDs are in the private report.
- Start 1 vs Start 2 had 9 question errors or missing comparisons, 0 span changes.
  - 9 outliers or missing rows include `d3-0006/intent`, `d3-0011/intent`, `d3-0018/intent`, `d3-0022/intent`, `d3-0024/intent`, `d3-0029/intent`, `d3-0031/intent`, `d3-0034/intent`, `d3-0038/intent`.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The stricter comparison above counts errors as failures and includes score drift. The package tool treats some pairs of errors as matching and compares probabilities directly. Both summaries use the entire panel.

- Start 1 matched 284/290 questions under the package tool’s direct row comparison.
- For 9 questions, the package returned `invalid_question` and Start 1 returned `invalid_question`.
- Start 2 matched 284/290 questions under the package tool’s direct row comparison.
- For 9 questions, the package returned `invalid_question` and Start 2 returned `invalid_question`.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/vela3-turbo -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 58,476 MiB at readiness.
Visible compute processes used 58,762 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.

The panel targets 40 requests and 290 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 170/290 | 274/290 | 0 | 0 | 0.014628 | 0.0228416 |

- Package vs Engine had 9 question errors or missing comparisons, 6 span changes.
  - 16 outliers or missing rows include `d3-0003/s6`, `d3-0006/intent`, `d3-0007/s7`, `d3-0011/intent`, `d3-0011/s4`, `d3-0017/s6`, `d3-0018/intent`, `d3-0019/s7`, `d3-0019/s9`, `d3-0022/q0`, `d3-0022/intent`, `d3-0024/intent`. The remaining 4 IDs are in the private report.

## Earlier checks on stored evidence

On 5 span questions the package and runtime inferred different text parts. On `d3-0017/s6` the explicit target and threshold agree. The runtime extended `5,000 mAh` to `5,000 mAh battery`. Separator trimming leaves that difference intact. Among questions without changed span boundaries, probability deltas exceeded 0.02 on 0, 0 and 0 questions against start 1, start 2 and Engine respectively. The saved responses lack the pre-decoder logits needed to attribute these differences. The follow-up below tests explicit targets, alternative criteria and token offsets.

## GB300 follow-up on 2026-12-31

Both native starts matched 4/4 startup checks. On the targeted panel, the package matched 83/98 against each native start and Engine. The original counts include invalid literal intent templates and exclude separate corrected questions. The native decoder includes “battery” in “5,000 mAh battery” after decoding at 0.20 and filtering at 0.44. The same logits decoded at 0.44 return the package boundary. Against each native start, the Engine differences exceed 0.02 on two of 89 valid questions.

A separate instrumented cold start matched 4/4 with the reviewed entries. The adapter pins `vllm-sr/d3-turbo` at `da17b5d0c860f7e5be6e2afebe67228b4bd24d0c` and inherited the registered kernel settings for `689b3af198baaf6f11110be38a9daa7188dfd8ad`. Recheck after merging changes to that base.

Engine used the installed standalone Router and model runtime on loopback. The native startup checks exercised the source registry.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
