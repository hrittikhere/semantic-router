# vllm-sr/vela3-fast on NVIDIA GB300

**Partial native runtime record. GB300 recipe verification is pending review.**

On 2026-12-30, the native runtime served `vllm-sr/vela3-fast` on one NVIDIA GB300 (`gb300`, `cuda:sm_103`, 284,208 MiB).
The GB300 NVL4 tray has four GPUs. Each run used one GPU and the default package.

## Revisions and environment

- Model revision `7cbefd4b92b57234bd0ffb9872451e81abcdac79`
- Model SHA-256 `5b6858010269f2ce83ee59fdb94b920fac550741970dc045b4b479b86bb6cf92`
- Runtime source `67078a5561bd4e74f4f6d88601ee81bac9c5bc24`, with the new registry entries
- Container image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`
- NVIDIA driver `580.196.11`, CUDA build `12.8`, PyTorch `2.10.0+cu128`, Python `3.12.16`
- Linux ARM64 manifest in the image index `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318`

## Native startup checks

Both starts used separate empty autotune caches and disabled the result cache. VRAM is total device memory in use at readiness.
The checks use answers recorded on this GPU. They measure repeatability independently of package parity.

| Start | Reference | Matched | VRAM at readiness |
| --- | --- | ---: | ---: |
| 1 | `cuda:sm_103` | 8/8 | 7,591 MiB |
| 2 | `cuda:sm_103` | 8/8 | 7,590 MiB |

## Native comparisons

Panel SHA-256 for `vela-requests.jsonl` was `7a9fa9c5cb27c5dc59f15f5008453cb238954cfbf62a2ec7ba8c99b17b4b9f16`.

The input generator was `vela3_parity.py`.

The recorder also compared the new answers with prior device references. These comparisons do not verify other hardware.

| Prior reference | Matched / checked |
| --- | ---: |
| `cpu` | 8/8 |
| `cpu:x86_64:avx2:bf16_emulated` | 8/8 |
| `cuda:sm_90` | 8/8 |
| `rocm:gfx942` | 8/8 |

The panel targets 73 requests and 323 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Start 1 | 224/323 | 311/323 | 0 | 3 | 0.0128189 | 0 |
| Package vs Start 2 | 224/323 | 311/323 | 0 | 3 | 0.0128189 | 0 |
| Start 1 vs Start 2 | 315/323 | 315/323 | 0 | 0 | 0 | 0 |

- Package vs Start 1 had 12 question errors or missing comparisons, 0 span changes.
  - 12 outliers or missing rows include `g2-0017/router_factcheck`, `g2-0017/router_r_refusal`, `g2-0017/span_halu`, `g2-0029/span_relation`, `g2-0029/span_halu`, `g2-0029/router_scenario`, `g2-0029/router_modality`, `g2-0029/router_domain`, `g2-0035/router_p_cats`, `g2-0035/router_r_refusal`, `g2-0035/router_modality`, `g2-0035/router_r_harm`.
- Package vs Start 2 had 12 question errors or missing comparisons, 0 span changes.
  - 12 outliers or missing rows include `g2-0017/router_factcheck`, `g2-0017/router_r_refusal`, `g2-0017/span_halu`, `g2-0029/span_relation`, `g2-0029/span_halu`, `g2-0029/router_scenario`, `g2-0029/router_modality`, `g2-0029/router_domain`, `g2-0035/router_p_cats`, `g2-0035/router_r_refusal`, `g2-0035/router_modality`, `g2-0035/router_r_harm`.
- Start 1 vs Start 2 had 8 question errors or missing comparisons, 0 span changes.
  - 8 outliers or missing rows include `g2-0017/router_r_refusal`, `g2-0017/span_halu`, `g2-0029/span_relation`, `g2-0029/span_halu`, `g2-0029/router_domain`, `g2-0035/router_r_refusal`, `g2-0035/router_modality`, `g2-0035/router_r_harm`.

The native comparator exited with a nonzero status. It also checks for a separate Engine capture. The tables above report the available native comparisons.

## Diagnostic details

The stricter comparison above counts errors as failures and includes score drift. The package tool treats some pairs of errors as matching and compares probabilities directly. Both summaries use the entire panel.

- Start 1 matched 319/323 questions under the package tool’s direct row comparison.
- For 8 questions, the package returned `invalid_question` and Start 1 returned `max_length_exceeded`.
- For 4 questions, the package returned `invalid_question` and Start 1 answered.
- Start 2 matched 319/323 questions under the package tool’s direct row comparison.
- For 8 questions, the package returned `invalid_question` and Start 2 returned `max_length_exceeded`.
- For 4 questions, the package returned `invalid_question` and Start 2 answered.

## Recipe Engine

The Kubernetes/Helm Engine CLI exited with code 0. The deployment uses a custom launch profile.

The launch used `vllm-sr serve vllm-sr/vela3-fast -e --platform cuda` with the Kubernetes target, the revision above and the v0.5.0 image `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92`.
The chart restricted scheduling to one GPU, served on loopback and prefetched the pinned files into an offline cache. Docker deployment was outside this run.

The Engine reported one NVIDIA GB300 with compute capability 10.3 and driver `580.196.11`.
Visible compute processes used 6,686 MiB at readiness.
Visible compute processes used 10,530 MiB after the panel.
The public smoke request returned HTTP 200. The panel capture exited with code 0.
Both public model lists identified the expected model. The smoke responses contained the expected question IDs and answer types.

The panel targets 73 requests and 323 questions. Counts below cover questions unless marked otherwise.
Exact counts use the panel comparator. Usage differences count requests.
The 0.02 column excludes errors, changed decisions, spans and thresholds. It checks both probability and score differences.

| Comparison | Exact | Within 0.02 | Decisions changed | Usage differences | Max probability difference | Max score difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package vs Engine | 224/323 | 311/323 | 0 | 3 | 0.0128189 | 0 |

- Package vs Engine had 12 question errors or missing comparisons, 0 span changes.
  - 12 outliers or missing rows include `g2-0017/router_factcheck`, `g2-0017/router_r_refusal`, `g2-0017/span_halu`, `g2-0029/span_relation`, `g2-0029/span_halu`, `g2-0029/router_scenario`, `g2-0029/router_modality`, `g2-0029/router_domain`, `g2-0035/router_p_cats`, `g2-0035/router_r_refusal`, `g2-0035/router_modality`, `g2-0035/router_r_harm`.

The initial offline cache lacked the Hub file index. Restoring it from the verified file inventory allowed startup to finish. The launch duration includes that recovery.

## Follow-up checks

The repository's request comparator reproduced 8/8 on seed 1, 57/60 on seed 2 and 5/5 on the profile for each native start and Engine. The three exceptions were `g2-0017`, `g2-0029` and `g2-0035`, each with an 8,192-token accounting difference. These are the same requests as in the [H200 comparison](cuda-vela3-parity.md). The strict question count remains 311/323.
