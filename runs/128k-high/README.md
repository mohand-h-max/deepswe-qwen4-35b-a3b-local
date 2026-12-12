# DeepSWE 1.1: Qwen4-35B-A3B, 128K context, high effort

**32.74% (37/113) pass@1** in one local run on one RTX 3090, using a **131,072-token** context and **high** reasoning effort.

## Setup

| Setting | Value |
| --- | --- |
| Host OS and containers | Windows 11 Pro; Docker on WSL 2; v1.1 isolated verifier |
| CPU | AMD Ryzen 7 7800X3D |
| GPU | NVIDIA GeForce RTX 3090, 24 GiB VRAM |
| System RAM | 32 GiB |
| Benchmark | [DeepSWE 1.1 at `0b9fabbb`](https://github.com/datacurve-ai/deep-swe/tree/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea) |
| Harness | mini-swe-agent 2.4.6, Pier 0.3.1; one trial at a time |
| Docker version | Not recorded in the published run metadata |
| Model | [Qwen4-35B-A3B Unsloth UD-IQ4_XS](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/UD-IQ4_XS) (revision `85a51187`) |
| Context and reasoning effort | 131,072 tokens; `high` |
| Serving engine | Strata (strata-q4-lite, CUDA 13); expert loading via `mmap` |
| KV cache and prefill | int8 KV, 32,768 resident cells; 4,096-token prefill batch; 512 MiB VRAM reserve |
| Sampling and output cap | Temperature 1.0, top-p 0.95, top-k 20; 8,192 generated tokens per request |
| Speculative decoding | `mtp-1207` (native Q8_0/Q8_0); 3 draft tokens; minimum draft probability 0.5 |

## MTP build

The run used the converted native native Q8_0/Q8_0 `mtp-1207` draft layer, sourced from the [Unsloth Q8_0 MTP sidecar at revision 400b9113](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/400b9113d44de8dfb8541a690aebbeaf8f597d3b/MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf). The source and converted artifact fingerprints for this run are in [run.json](../../run.json).

## Scoring and caveats

| Metric | Value |
| --- | --- |
| Scored tasks | 113 |
| Pass@1 | 32.74% (37/113) |
| Verifier failures | 76 |
| Scored trials with agent errors | 28 |
| Context-window exhaustions | 27 |
| Cancelled attempts replayed | 0 |
| Elapsed wall time | 20 h 5 min 56 s |
| Median scored trial duration | 527.1 s |

The verifier scored all 113 tasks, with 37 passes and 76 zero rewards. Of the 28 agent errors, 27 were context-window exhaustions and one was another agent exit error. Two context-exhausted trials had already committed patches that passed verification; they remain among the 37 passes. No trial was replayed.

## Token accounting

The Strata table uses the server request log. Throughput divides the token total by summed stage time, not total run wall time. Prefill counts uncached input tokens.

| Strata server | Value |
| --- | --- |
| Requests logged | 8,500 |
| Input tokens | 514,619,946 |
| Cached input tokens | 508,759,034 |
| Uncached input tokens | 5,860,912 |
| Cache share | 98.86% |
| Output tokens | 5,792,504 |
| Largest logged prompt | 130,570 tokens |
| Prefill throughput (uncached) | 1,973.9 tok/s |
| Decode throughput | 242.9 tok/s |
| MTP draft acceptance | 79.27% |

| Pier agent, scored trials | Value |
| --- | --- |
| Input tokens | 509,517,348 |
| Cached input tokens | 503,658,708 |
| Output tokens | 5,794,315 |

The two counters come from different sources; they are not added together.

## Files

- [Per-task results](../../data/results.csv)
- [Run configuration and score](../../run.json)
- [Evaluation journal](../../logs/evaluation.log)
- [Request-level throughput](../../logs/strata-throughput.csv)
- [Checksums](../../SHA256SUMS)

[128K dataset on Hugging Face](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-128k-high) · [256K high report](../256k-high/README.md) · [Side-by-side comparison](../../README.md#side-by-side-measurements)

## Related xhigh run

[Standalone 256K xhigh report](../256k-xhigh/README.md) · [Hugging Face dataset](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-256k-xhigh) · [Three-run task comparison](../../data/comparison-128k-high-vs-256k-high-vs-256k-xhigh.csv)
