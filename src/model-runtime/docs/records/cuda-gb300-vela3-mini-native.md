# vllm-sr/vela3-mini on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/vela3-mini` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `bbc0206efbbbee5d41955b429e98238b5ad32252`
- Model SHA-256 `dc5ddf7939e712b477a6075b61f84c4f23bcb932084c1ed8abe5b853f3411532`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `12.8`, PyTorch `2.10.0+cu128`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`
- Base `vllm-sr/d3-mini` at `566da0ea398e27184472add700499245ed09af35`

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of package parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 4/4 | 16,536 MiB |
| 2 | `cuda:sm_103` | 4/4 | 16,535 MiB |

## Native comparisons

Panel SHA-256 for `vela-requests.jsonl` was `2801155367dec673074921ad8f66b417917e8d969b82f6b91feed02ba4f31542`.

The input generator was `vela3_d3_parity.py`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `cuda:sm_89` | 4/4 |
| `npu` | 4/4 |
| `rocm` | 4/4 |

The panel targets 40 requests and 290 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 51/290 | 270/290 | 0 | 0 | 0.0462218 | 0.0177664 |
| Package vs Start 2 | 51/290 | 270/290 | 0 | 0 | 0.0462218 | 0.0177664 |
| Start 1 vs Start 2 | 281/290 | 281/290 | 0 | 0 | 0 | 0 |

- Package vs Start 1 had 9 question errors or missing comparisons, 7 span changes.
  - 20 outliers or missing rows include `d3-0003/s6`, `d3-0004/s4`, `d3-0004/s5`, `d3-0006/intent`, `d3-0007/s7`, `d3-0011/intent`, `d3-0011/s4`, `d3-0015/s7`, `d3-0018/intent`, `d3-0019/s7`, `d3-0019/s9`, `d3-0020/s6`. The remaining 8 IDs are in the private report.
- Package vs Start 2 had 9 question errors or missing comparisons, 7 span changes.
  - 20 outliers or missing rows include `d3-0003/s6`, `d3-0004/s4`, `d3-0004/s5`, `d3-0006/intent`, `d3-0007/s7`, `d3-0011/intent`, `d3-0011/s4`, `d3-0015/s7`, `d3-0018/intent`, `d3-0019/s7`, `d3-0019/s9`, `d3-0020/s6`. The remaining 8 IDs are in the private report.
- Start 1 vs Start 2 had 9 question errors or missing comparisons, 0 span changes.
  - 9 outliers or missing rows include `d3-0006/intent`, `d3-0011/intent`, `d3-0018/intent`, `d3-0022/intent`, `d3-0024/intent`, `d3-0029/intent`, `d3-0031/intent`, `d3-0034/intent`, `d3-0038/intent`.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The stricter comparison above counts errors as failures and includes score drift. The package tool treats some pairs of errors as matching and compares probabilities directly. Both summaries use the entire panel.

- Start 1 matched 279/290 questions under the package tool’s direct row comparison.
- For 9 questions, the package returned `invalid_question` and Start 1 returned `invalid_question`.
- Start 2 matched 279/290 questions under the package tool’s direct row comparison.
- For 9 questions, the package returned `invalid_question` and Start 2 returned `invalid_question`.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/vela3-mini -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 14,872 MiB at readiness.
Visible compute processes used 14,888 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.

The panel targets 40 requests and 290 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 222/290 | 270/290 | 0 | 0 | 0.0514198 | 0.00842818 |

- Package vs Engine had 9 question errors or missing comparisons, 7 span changes.
  - 20 outliers or missing rows include `d3-0003/s6`, `d3-0004/s4`, `d3-0004/s5`, `d3-0006/intent`, `d3-0007/s7`, `d3-0011/intent`, `d3-0011/s4`, `d3-0015/s7`, `d3-0018/intent`, `d3-0019/s7`, `d3-0019/s9`, `d3-0020/s6`. The remaining 8 IDs are in the private report.

## Earlier checks on stored evidence

On 6 span questions the package and runtime inferred different text parts. On `d3-0021/s4` the explicit target and threshold agree. The package returned an organization span for `X200`. The runtime returned no span. Among questions without changed span boundaries, probability deltas exceeded 0.02 on 4, 4 and 4 questions against start 1, start 2 and Engine respectively. The saved responses lack the pre-decoder logits needed to attribute these differences. The follow-up below tests explicit targets, alternative criteria and token offsets.

## GB300 follow-up on 2026-12-31

Both native starts matched 4/4 startup checks. On the targeted panel, the package matched 109/125 and 105/125 against the native starts and 105/125 against Engine. The original counts include invalid literal intent templates and exclude separate corrected questions. At a public threshold of 0.48 the native decoder first merges “The X200” at 0.10, then drops the combined span. Replaying the same logits directly at 0.48 recovers “X200”. Four other NER scores changed between native starts.

A separate instrumented cold start matched 4/4 with the reviewed entries. The adapter pins `vllm-sr/d3-mini` at `566da0ea398e27184472add700499245ed09af35` and inherited the registered kernel settings for `a475367de0d8133a3c1a2a0dc12303d89cfa2ab4`. Recheck after merging changes to that base.

Engine used the installed standalone Router and model runtime on loopback. The native startup checks exercised the source registry.

Upstream CUDA base image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:7ef5415569b6f127d7161f0dddd0ccb02643115ddf2ade2664613a3e98842dac`.

The GB300 recipe verification status remains unchanged.
