# vllm-sr/vela3.1-pico-150m on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/vela3.1-pico-150m` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `dad77ad7a83c884b3e608a58c13cf25beba00803`
- Model SHA-256 `d3421c0e7d3510bb438179369402a6e1c6ada6bdab7aa217e630e4dee380c268`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `12.8`, PyTorch `2.10.0+cu128`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of package parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 41/41 | 2,402 MiB |
| 2 | `cuda:sm_103` | 41/41 | 2,399 MiB |

## Native comparisons

Panel SHA-256 for `vela-requests.jsonl` was `e61311c2fe313553807f4e0d741f7078029fa8ff4ce2dd40fb2f852f8cb519b4`.

The input generator was `vela3_pico_parity.py`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `cpu` | 41/41 |
| `cuda:sm_90` | 41/41 |
| `rocm:gfx942` | 41/41 |

The panel targets 81 requests and 388 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 281/388 | 355/388 | 0 | 4 | 0.00751414 | 0 |
| Package vs Start 2 | 281/388 | 355/388 | 0 | 4 | 0.00751414 | 0 |
| Start 1 vs Start 2 | 369/388 | 369/388 | 0 | 0 | 0 | 0 |

- Package vs Start 1 had 28 question errors or missing comparisons, 5 span changes, planner used one pass for 30 requests and per-question execution for 51.
  - 33 outliers or missing rows include `p2-0005/level`, `p2-0006/router_domain`, `p2-0006/router_r_harm`, `p2-0006/router_feedback`, `p2-0006/span_halu`, `p2-0006/router_modality`, `p2-0013/level`, `p2-0014/router_r_refusal`, `p2-0015/span_evidence`, `p2-0021/tags`, `p2-0022/router_r_harm`, `p2-0022/router_factcheck`. The remaining 21 IDs are in the private report.
- Package vs Start 2 had 28 question errors or missing comparisons, 5 span changes, planner used one pass for 30 requests and per-question execution for 51.
  - 33 outliers or missing rows include `p2-0005/level`, `p2-0006/router_domain`, `p2-0006/router_r_harm`, `p2-0006/router_feedback`, `p2-0006/span_halu`, `p2-0006/router_modality`, `p2-0013/level`, `p2-0014/router_r_refusal`, `p2-0015/span_evidence`, `p2-0021/tags`, `p2-0022/router_r_harm`, `p2-0022/router_factcheck`. The remaining 21 IDs are in the private report.
- Start 1 vs Start 2 had 19 question errors or missing comparisons, 0 span changes, planner used one pass for 30 requests and per-question execution for 51.
  - 19 outliers or missing rows include `p2-0005/level`, `p2-0006/router_r_harm`, `p2-0006/span_halu`, `p2-0013/level`, `p2-0014/router_r_refusal`, `p2-0021/tags`, `p2-0022/router_r_harm`, `p2-0029/level`, `p2-0030/router_feedback`, `p2-0037/level`, `p2-0038/span_halu`, `p2-0038/router_r_refusal`. The remaining 7 IDs are in the private report.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The stricter comparison above counts errors as failures and includes score drift. The package tool treats some pairs of errors as matching and compares probabilities directly. Both summaries use the entire panel.

- Start 1 matched 374/388 questions under the package tool’s direct row comparison.
- For 8 questions, the package returned `invalid_question` and Start 1 returned `invalid_question`.
- For 11 questions, the package returned `invalid_question` and Start 1 returned `max_length_exceeded`.
- For 9 questions, the package returned `invalid_question` and Start 1 answered.
- Start 2 matched 374/388 questions under the package tool’s direct row comparison.
- For 8 questions, the package returned `invalid_question` and Start 2 returned `invalid_question`.
- For 11 questions, the package returned `invalid_question` and Start 2 returned `max_length_exceeded`.
- For 9 questions, the package returned `invalid_question` and Start 2 answered.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/vela3.1-pico-150m -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 1,500 MiB at readiness.
Visible compute processes used 7,410 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.

The panel targets 81 requests and 388 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 281/388 | 355/388 | 0 | 4 | 0.00751414 | 0 |

- Package vs Engine had 28 question errors or missing comparisons, 5 span changes, planner used one pass for 30 requests and per-question execution for 51.
  - 33 outliers or missing rows include `p2-0005/level`, `p2-0006/router_domain`, `p2-0006/router_r_harm`, `p2-0006/router_feedback`, `p2-0006/span_halu`, `p2-0006/router_modality`, `p2-0013/level`, `p2-0014/router_r_refusal`, `p2-0015/span_evidence`, `p2-0021/tags`, `p2-0022/router_r_harm`, `p2-0022/router_factcheck`. The remaining 21 IDs are in the private report.

## Earlier checks on stored evidence

The repository comparator gave 57/64, 10/12, 5/5 on generated, long and profile requests respectively for each native start and Engine. All 5 observed span differences reduce to separator boundaries. Four generated requests originally required separate package calls under the comparator's `apart()` rule. Nine questions initially lacked those independent answers. The counts above use the original calls without imputing results. Planner mode came from the saved plan.

## GB300 follow-up on 2026-12-31

Four fresh package-only calls supplied nine missing answers. All nine probability maps matched the two archived native starts and archived v0.5.0 Engine. On `p2-0022/router_p_cats` the official rule applies the runtime threshold of 0.78 to package probabilities. The raw package selects two labels at 0.50 and the runtime selects one. Other Set questions retain their own thresholds. Generated results changed from 57/64 to 61/64. Long and profile results were 10/12 and 5/5, and 5 separator-boundary differences remain. No fresh native or Engine deployment was tested.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
