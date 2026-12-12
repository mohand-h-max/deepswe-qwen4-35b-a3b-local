# DeepSWE 1.1: Qwen4-35B-A3B at 256K xhigh

**65/113 (57.52%)** in a single independent local benchmark on a GeForce RTX 3090. This is not a leaderboard submission.

## Comparison

| Configuration | Passed / 113 | Pass rate | Binary verdicts | Median scored time |
| --- | ---: | ---: | ---: | ---: |
| 128K high | 37/113 | 32.74% | 113 | 527.1 s |
| 256K high | 55/113 | 48.67% | 113 | 524.7 s |
| 256K xhigh | **65/113** | **57.52%** | 112 | 865.2 s |

All three configurations target the same 113 task IDs. Xhigh recorded 65 passes, 47 scored failures and one verifier timeout without a verdict. The timeout earns zero credit only in the full-suite aggregate. The raw verifier reward and test counts for that task are missing, not zero. The scored-only rate is 65/112 (58.04%).

On the 112 task IDs with a binary verdict in all three runs, High 128K passed 37, High 256K passed 55 and Xhigh passed 65. Against 256K high, xhigh gained 28 passes, lost 18 and left 66 outcomes unchanged (37 shared passes, 29 shared failures). It took a median **320.6 s more per matched scored task**. That is the median of task-by-task time differences, not the difference between the two overall medians.

[Three-run task comparison](../../data/comparison-128k-high-vs-256k-high-vs-256k-xhigh.csv) · [128K high report](../128k-high/README.md) · [256K high report](../256k-high/README.md) · [Standalone Hugging Face dataset](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-256k-xhigh)

## Host and recipe

| Setting | Value |
| --- | --- |
| Suite | DeepSWE 1.1 at [0b9fabbb](https://github.com/datacurve-ai/deep-swe/tree/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea); 113 tasks; sequential; one retained task outcome |
| Harness and verifier | mini-swe-agent 2.4.6, Pier 0.3.1, isolated verifier, Docker on WSL 2 |
| Host | AMD Ryzen 7 7800X3D, NVIDIA GeForce RTX 3090 (24 GiB VRAM), 32 GiB RAM, Windows 11 Pro |
| Model | Qwen4-35B-A3B, [Unsloth UD-IQ4_XS](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/UD-IQ4_XS), 262,144-token context, xhigh effort |
| Engine | Strata q4-lite/CUDA 13, int8 KV, mmap experts, 4,096 prefill batch tokens |
| Sampling | Temperature 1.0, top-p 0.95, top-k 20, 8,192 output tokens per request |
| Speculation | mtp-1207; [source Q8_0 MTP sidecar](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/400b9113d44de8dfb8541a690aebbeaf8f597d3b/MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf); native Q8_0/Q8_0, 3 speculative tokens, minimum draft probability 0.5 |

The archive records the settings and upstream revisions above. It does not independently verify every local weight fingerprint.

## Timing, restarts and scoring

| Timing scope | Duration |
| --- | ---: |
| First recorded trial start to last trial finish, including gaps | 61 h 10 min 15 s |
| Sum of five active segment windows, including interrupted work | 35 h 37 min 9 s |
| Sum of 112 binary-scored trial durations | 33 h 9 min 33 s |

[Segment windows](data/segments.csv) and [interrupted attempts](data/interrupted-attempts.csv) are separate from the task table. Four attempts were excluded: two voluntary pause cancellations and two WSL service timeouts on one task, which later received one verdict. Twelve retained trials raised a nonzero agent-exit exception but still received a binary verifier verdict (two passed, ten failed). The verifier timeout is a different case. Changes to WSL swap and container memory settings during recovery are in [run.json](run.json). This is an observational comparison of single runs, not an isolated estimate of the effect of effort.

## Token accounting

| Counter | Strata, all logged stages | Pier, 112 scored trials |
| --- | ---: | ---: |
| Input tokens | 1,691,350,355 | 1,631,684,087 |
| Cached input | 1,679,684,996 | 1,620,321,549 |
| Uncached input | 11,665,359 | 11,362,538 |
| Output tokens | 11,332,208 | 10,989,548 |

Strata logged **14,492 stages**, with **99.31%** cached input, weighted uncached prefill of **1,849.83 tok/s** and decode of **234.87 tok/s**. Largest recorded input: **261,093 tokens**. Stages are not necessarily separate HTTP calls. These counters include interrupted work; Pier's scored-trial counters have a different scope. The download contains numeric stage records, not prompts, patches or raw agent traces. Speculative-token acceptance and continuous temperature or wall-power averages are not available in this export.

## Files

- [Task results](data/results.csv): one row per task, raw verifier reward, aggregate contribution, time, agent counters, and test counts.
- [Segment windows](data/segments.csv) and [excluded attempts](data/interrupted-attempts.csv): restart history, without adding extra scores.
- [Numeric Strata throughput](logs/strata-throughput.csv): per-stage counts and times.
- [Settings and summaries](run.json) · [SHA-256 checksums](SHA256SUMS).
