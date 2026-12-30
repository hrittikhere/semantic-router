# D3-edge on one NVIDIA GB300

On 2026-12-30, the released Engine path (`vllm-sr` 0.5.0) served
`vllm-sr/d3-edge` on one NVIDIA GB300 (`gb300`, `sm_103`), one GPU of a
four-GPU compute tray (GB300 NVL4). It was compared with the package's own
`d3_server.py` on the same GPU, and with the recorded
[NVIDIA L4 answers](d3-edge-cuda-validation.md):

- Outside one case, every answer's type, options and probabilities matched the
  same-GPU package server: 18 of 18 requests and 65 of 65 questions, with a
  largest difference of 4.1e-10.
- The remaining case, `marker-text`, differs by design of the runtime, not by
  hardware (see [Differences](#differences-from-the-package-server)).
- All five golden questions matched the L4 answers within the runtime's GPU
  tolerance of 0.02. The largest difference was 0.0082.
- A second start from an empty state directory reproduced the first exactly:
  19 of 19 requests, difference 0.0.

The strict comparator of `tools/decision3_parity.py`, which also requires equal
`confidence` and token usage, passes **2 of 19** requests. The two rules behind
that are described below; neither depends on the GPU.

Every answer from the reference and the Engine, the differences per case and the
pinned versions are in [`gb300-d3-edge-parity.json`](gb300-d3-edge-parity.json).

## Environment

| Item | Value |
| --- | --- |
| GPU | 1x NVIDIA GB300, 284208 MiB, compute capability 10.3 (`sm_103`) |
| Driver and host | 580.196.11, Linux aarch64 |
| Router source | v0.5.0, `c7973f0a23e0bab9ba5ffef0c42abe9035ce89eb` |
| CLI | `vllm-sr` 0.5.0 |
| Image index | `ghcr.io/vllm-project/semantic-router/vllm-sr-cuda@sha256:c76425953ba01af2b33649bd79b304ef272ef1df385d977ca29c4bdf9df87b92` |
| Image, linux/arm64 | `sha256:285e0ef7fd88dd3cb2f3d5fb78658fe721df5d176f9d741b11e1b221ad816318` |
| Runtime | Python 3.12.16, vllm-srun 0.2.0, PyTorch 2.10.0+cu128 (CUDA 12.8), Triton 3.6.0, fla-core 0.5.2 |
| Model revision | `18d61df78684675463af9ae732872478845c5a79` |
| Model SHA-256 | `6e00d04abbdbdf6d35c9e12065769d9edaacc3bfe9404583891797718d239dc8` |
| Manifest SHA-256 | `2eb3066c44c11555eef253c7f4f3c749e4e6f88863b2dcd1268b276c7b89611c` |

This PyTorch build lists `sm_80`, `sm_90`, `sm_100` and `sm_120`, not `sm_103`.

## Serving

```sh
vllm-sr serve vllm-sr/d3-edge -e --platform cuda --device-ids 0 -dp 1 \
  --revision 18d61df78684675463af9ae732872478845c5a79 \
  --config engine.yaml --image "$IMAGE" --image-pull-policy never \
  --gateway standalone --minimal --startup-timeout 900
```

`engine.yaml` pins the same revision under `global.model_catalog.deployments`
and grants `apis.systemone.models: [vllm-sr/d3-edge]` on two listeners: one in
the default `vllm-sr/5.0` schema and one with `schema: vllm-sr/4.0`. The default
schema answers the panel's `images` and `videos` fields with HTTP 400, so the
panel ran unmodified on the 4.0 listener. In the second run it was also sent to
the 5.0 listener with its media as `assets`: identical answers and usage, 19 of 19.

The run was in a Kubernetes pod of the pinned image, with one GPU allocated and
no Docker daemon. The CLI was unmodified. A stand-in `docker` command started the
container command that the CLI generated as a process in that pod. Image pulls,
port publishing, container networks and the `--gpus` and `--runtime` flags were
therefore not exercised.

The worker reported `ready`, `cuda:0`, BF16 with an FP32 readout and 4702 MiB of
GPU memory. Its automatic golden status was `unverified` (0 checked, no
reference), because this revision has only an L4-specific CUDA reference.

## Reference

`d3_server.py` (SHA-256
`f9b8f2481461a074f469b4f58da3b0d7004824096528366d5b1f23187dd6e692`) from the
pinned revision ran on the same GPU and the image's own PyTorch, Triton and FLA,
with Transformers 5.17.0 and torchvision 0.25.0+cu128 added. Its answers were
frozen before the recorded Engine runs. SHA-256 of the reference file:
`b78821d3dcca6ed99acdab1b92f830e5e02208e578ada8cfa5cabe8476c6a5e0`, which can be
recomputed from the `reference` rows of the JSON file. A second server with its
own empty Triton cache gave the same answers, 19 of 19.

One change was needed, to the reference process only. Its image path computes an
integer `prod` that PyTorch compiles at run time, and the NVRTC 12.8 in the image
rejects `sm_103` (`nvrtc: error: invalid value for --gpu-architecture`). NVRTC
12.9.86 was preloaded for that process. The Engine worker served images and
videos with the image as published.

## Results

Each request was sent twice per run. Both runs gave the same figures.

| Check | Result |
| --- | --- |
| Requests and questions | 19 (11 text, 5 image, 3 with video) and 68 |
| HTTP 200, stable on repeat | 19/19, 19/19 |
| Missing answers, answer errors, NaN or infinite values, OOMs | 0, 0, 0, 0 |
| Changed choices | 0 |
| Runtime comparison (`compare_answers`, tolerance 0.02) | 65/65 outside `marker-text`; 65/68 with it |
| Largest probability, score or Noul difference outside `marker-text` | 4.1e-10 (`questions-9`, `questions-12`) |
| Exact answers and usage, `confidence` aside | 16/19 |
| Strict comparator | 2/19 |
| Restart from an empty state directory against the first run | 19/19 exact |

Golden questions against the recorded `cuda:sm_89` answers, two passes, compared
explicitly with `compare_answers`:

| Question | Matches | Largest difference |
| --- | ---: | ---: |
| domain | 2/2 | 0.000858 |
| reasoning | 2/2 | 0.000307 |
| difficulty | 2/2 | 0.002260 |
| image_colour | 2/2 | 0.008226 |
| image_photo | 2/2 | 0.003081 |

## Differences from the package server

- **`confidence`.** The package reports one minus the normalized entropy. The
  runtime reports System One's confidence (`choice_confidence` and
  `score_confidence` in `vllm_srun/systemone.py`). From the same probabilities,
  the `code` case's domain is 0.7525 in one and 0.8851 in the other. This affects
  every Choice and Score answer.
- **`marker-text`.** The state holds a typed `<|im_start|>` and
  `<|vision_start|>`. The package matches them as control tokens. The runtime
  reads typed control tokens as their characters ([design](../design.md), 8.6),
  which is 6 more tokens in each of three prompts: 341 against 323. Values differ
  by up to 0.37, with no changed choice. As a diagnostic, the package server was
  run with typed tokens encoded as text: it then matched the Engine on 68 of 68
  questions and on usage in all 19 requests, largest difference 4.1e-10.

This run covers one model on one GPU. It adds no `cuda:sm_103` golden answers or
kernel choices.
