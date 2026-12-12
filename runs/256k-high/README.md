# DeepSWE 1.1: Qwen4-35B-A3B, 256K context, high effort

**48.67% (55/113) pass@1** in one local run on one RTX 3090, using a **262,144-token** context and **high** reasoning effort.

## Setup

| Setting | Value |
| --- | --- |
| Host OS and containers | Windows 11 Pro; Docker on WSL 2; v1.1 isolated verifier |
| CPU | AMD Ryzen 7 7800X3D |
| GPU | NVIDIA GeForce RTX 3090, 24 GiB VRAM |
| System RAM | 32 GiB |
| Benchmark | [DeepSWE 1.1 at `0b9fabbb`](https://github.com/datacurve-ai/deep-swe/tree/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea) |
| Harness | mini-swe-agent 2.4.6, Pier 0.3.1; one trial at a time |
| Docker version | 29.9.3 |
| Model | [Qwen4-35B-A3B Unsloth UD-IQ4_XS](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/UD-IQ4_XS) (revision `85a51187`) |
| Context and reasoning effort | 262,144 tokens; `high` |
| Serving engine | Strata (strata-q4-lite, CUDA 13); expert loading via `mmap` |
| KV cache and prefill | int8 KV, 32,768 resident cells; 4,096-token prefill batch; 512 MiB VRAM reserve |
| Sampling and output cap | Temperature 1.0, top-p 0.95, top-k 20; 8,192 generated tokens per request |
| Speculative decoding | `mtp-1207` (native Q8_0/Q8_0); 3 draft tokens; minimum draft probability 0.5 |

## MTP build

The run used the converted native native Q8_0/Q8_0 `mtp-1207` draft layer, sourced from the [Unsloth Q8_0 MTP sidecar at revision 400b9113](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/400b9113d44de8dfb8541a690aebbeaf8f597d3b/MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf). The source revision and settings are recorded in [run.json](run.json).

<a name="scoring-and-replays"></a>

## Scoring and caveats

| Metric | Value |
| --- | --- |
| Scored tasks | 113 |
| Pass@1 | 48.67% (55/113) |
| Verifier failures | 58 |
| Scored trials with agent errors | 0 |
| Context-window exhaustions | 0 |
| Cancelled attempts replayed | 4 |
| Elapsed wall time | 21 h 9 min 53 s |
| Median scored trial duration | 524.7 s |

The verifier scored all 113 tasks, with 55 passes and 58 zero rewards. The scored trials recorded no agent errors or context-window exhaustion. Four attempts cancelled for infrastructure or operator reasons were replayed across five segments. They are recorded separately and do not add scored rows. The wall time includes pauses between segments; the recorded segment times total **20 h 54 min 33 s**.

## Token accounting

The Strata table uses the server request log, including requests from cancelled attempts. Throughput divides the token total by summed stage time, not total run wall time. Prefill counts uncached input tokens.

| Strata server | Value |
| --- | --- |
| Requests logged | 9,360 |
| Input tokens | 653,089,000 |
| Cached input tokens | 646,806,680 |
| Uncached input tokens | 6,282,320 |
| Cache share | 99.04% |
| Output tokens | 6,137,276 |
| Largest logged prompt | 239,132 tokens |
| Prefill throughput (uncached) | 1,828.3 tok/s |
| Decode throughput | 236.9 tok/s |
| MTP draft acceptance | 78.76% |

| Pier agent, scored trials | Value |
| --- | --- |
| Input tokens | 646,308,507 |
| Cached input tokens | 640,075,832 |
| Output tokens | 6,084,353 |

The two counters come from different sources; they are not added together.

<a name="run-files"></a>

## Files

- [Per-task results](data/results.csv)
- [Cancelled attempts and replay reasons](data/replays.csv)
- [Run configuration and score](run.json)
- [Evaluation journal](logs/evaluation.log)
- [Request-level throughput](logs/strata-throughput.csv)
- [Checksums](SHA256SUMS)

[256K dataset on Hugging Face](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-256k-high) · [128K high report](../128k-high/README.md) · [Side-by-side comparison](../../README.md#side-by-side-measurements)

## Related xhigh run

[Standalone 256K xhigh report](../256k-xhigh/README.md) · [Hugging Face dataset](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-256k-xhigh) · [Three-run task comparison](../../data/comparison-128k-high-vs-256k-high-vs-256k-xhigh.csv)
