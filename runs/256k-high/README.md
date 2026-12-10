# DeepSWE 1.1: Qwen4-35B-A3B, 256K context, high effort

**48.67% pass@1 (55/113)** in an independent local run on one RTX 3090. This report covers **262,144 tokens** and **high** reasoning effort.

| Setting | Value |
|---|---|
| Benchmark | [DeepSWE 1.1](https://github.com/datacurve-ai/deep-swe/tree/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea), 113 distinct tasks |
| Model | Qwen4-35B-A3B, [Unsloth UD-IQ4_XS GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/UD-IQ4_XS) |
| Harness and scoring | mini-swe-agent 2.4.6, Pier 0.3.1, Docker on WSL 2, isolated v1.1 verifier |
| Serving | Strata q4-lite with CUDA 13, int8 KV, native mtp-1207 Q8_0/Q8_0 (3 speculative tokens) |
| Sampling | Temperature 1.0, top-p 0.95, top-k 20, up to 8,192 output tokens per request |

## Scoring and replays

One verifier result per task was scored: 55 passes and 58 failures. The 113 scored trials recorded no agent errors or context-window exhaustion. The benchmark resumed across five segments. Four cancellations caused by infrastructure or operator pauses were replayed and are listed separately, not counted as extra scored trials. The request-level throughput log includes work from those attempts.

## Run files

- [Per-task results](data/results.csv)
- [Cancelled attempts and replay reasons](data/replays.csv)
- [Run configuration and score](run.json)
- [Evaluation journal](logs/evaluation.log)
- [Request-level throughput](logs/strata-throughput.csv)
- [Checksums](SHA256SUMS)

[256K dataset on Hugging Face](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-256k-high) · [128K high report](../128k-high/README.md) · [Side-by-side comparison](../../README.md)
