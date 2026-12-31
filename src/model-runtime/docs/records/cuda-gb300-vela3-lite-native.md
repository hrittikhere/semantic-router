# vllm-sr/vela3-lite on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/vela3-lite` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `c789afd6fbeaceb3c734b95b9ca3ad9772a7f434`
- Model SHA-256 `c0f959071e733c0642ca966c170cce8d228dce8ad58b546ff0f9c72302a61600`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `12.8`, PyTorch `2.10.0+cu128`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`
- Base `vllm-sr/d3-lite` at `9c10703193afc7c7d28c88201c0364bfbbf58320`

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of package parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 4/4 | 6,502 MiB |
| 2 | `cuda:sm_103` | 4/4 | 6,504 MiB |

## Native comparisons

Panel SHA-256 for `vela-requests.jsonl` was `367bfe75c37b33273191a270ec78953161ab3c1c945ac63c2f5b44cd4dce6782`.

The input generator was `vela3_d3_parity.py`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `cuda:sm_89` | 4/4 |
| `rocm` | 4/4 |

The panel targets 40 requests and 310 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 67/310 | 285/310 | 0 | 0 | 0.0467717 | 0.029175 |
| Package vs Start 2 | 67/310 | 286/310 | 0 | 0 | 0.0467717 | 0.029175 |
| Start 1 vs Start 2 | 291/310 | 302/310 | 0 | 0 | 0.0104228 | 1.323e-07 |

- Package vs Start 1 had 8 question errors or missing comparisons, 6 span changes.
  - 25 outliers or missing rows include `d3-0001/intent`, `d3-0002/intent`, `d3-0004/intent`, `d3-0006/feedback`, `d3-0006/intent`, `d3-0006/s7`, `d3-0007/s6`, `d3-0008/intent`, `d3-0009/q0`, `d3-0014/domain`, `d3-0015/factcheck`, `d3-0015/intent`. The remaining 13 IDs are in the private report.
- Package vs Start 2 had 8 question errors or missing comparisons, 6 span changes.
  - 24 outliers or missing rows include `d3-0001/intent`, `d3-0002/intent`, `d3-0004/intent`, `d3-0006/feedback`, `d3-0006/intent`, `d3-0006/s7`, `d3-0007/s6`, `d3-0008/intent`, `d3-0009/q0`, `d3-0014/domain`, `d3-0015/factcheck`, `d3-0015/intent`. The remaining 12 IDs are in the private report.
- Start 1 vs Start 2 had 8 question errors or missing comparisons, 0 span changes.
  - 8 outliers or missing rows include `d3-0001/intent`, `d3-0002/intent`, `d3-0004/intent`, `d3-0006/intent`, `d3-0008/intent`, `d3-0015/intent`, `d3-0032/intent`, `d3-0033/intent`.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The stricter comparison above counts errors as failures and includes score drift. The package tool treats some pairs of errors as matching and compares probabilities directly. Both summaries use the entire panel.

- Start 1 matched 296/310 questions under the package tool’s direct row comparison.
- For 8 questions, the package returned `invalid_question` and Start 1 returned `invalid_question`.
- Start 2 matched 297/310 questions under the package tool’s direct row comparison.
- For 8 questions, the package returned `invalid_question` and Start 2 returned `invalid_question`.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/vela3-lite -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 4,992 MiB at readiness.
Visible compute processes used 4,998 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.

The panel targets 40 requests and 310 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 241/310 | 291/310 | 0 | 0 | 0.0221167 | 0.0346106 |

- Package vs Engine had 8 question errors or missing comparisons, 6 span changes.
  - 19 outliers or missing rows include `d3-0001/intent`, `d3-0002/intent`, `d3-0004/intent`, `d3-0006/intent`, `d3-0006/s7`, `d3-0007/s6`, `d3-0008/intent`, `d3-0011/factcheck`, `d3-0015/intent`, `d3-0015/s8`, `d3-0018/scenario`, `d3-0023/factcheck`. The remaining 7 IDs are in the private report.

## Earlier checks on stored evidence

On 5 span questions the package and runtime inferred different text parts. On `d3-0006/s7` the explicit target and threshold agree. The package includes one leading space that the runtime trims. Among questions without changed span boundaries, probability deltas exceeded 0.02 on 7, 6 and 4 questions against start 1, start 2 and Engine respectively. The saved responses lack the pre-decoder logits needed to attribute these differences. The follow-up below tests explicit targets, alternative criteria and token offsets.

## GB300 follow-up on 2026-12-31

Both native starts matched 4/4 startup checks. On the targeted panel, the package matched 126/151 against each native start and Engine. The original counts include invalid literal intent templates and exclude separate corrected questions. Align the span target and replace the unexpanded intent template. One extra PERSON span and two probability outliers remain on the separate diagnostic inputs.

A separate instrumented cold start matched 4/4 with the reviewed entries. The adapter pins `vllm-sr/d3-lite` at `9c10703193afc7c7d28c88201c0364bfbbf58320` and inherited the registered kernel settings for `a8d25a91ef75552803f7009d25b7bd435991abd9`. Recheck after merging changes to that base.

Engine used the installed standalone Router and model runtime on loopback. The native startup checks exercised the source registry.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
