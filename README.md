---
pretty_name: "DeepSWE 1.1: Qwen4-35B-A3B at 128K and 256K (high)"
tags:
- benchmark
- evaluation
- coding-agents
- deepswe
- qwen4
configs:
- config_name: default
  data_files:
  - split: test
    path: data/results.csv
- config_name: 256k_high
  data_files:
  - split: test
    path: runs/256k-high/data/results.csv
---

# DeepSWE 1.1 with Qwen4-35B-A3B on an RTX 3090

| Context | Effort | DeepSWE 1.1 pass@1 | Standalone report | Hugging Face dataset |
|---|---|---:|---|---|
| 131,072 tokens | high | 32.74% (37/113) | [128K report](runs/128k-high/README.md) | [128K high](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-128k-high) |
| 262,144 tokens | high | **48.67% (55/113)** | [256K report](runs/256k-high/README.md) | [256K high](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-256k-high) |
| 262,144 tokens | xhigh | **57.52% (65/113)** | [256K xhigh report](runs/256k-xhigh/README.md) | [256K xhigh](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-256k-xhigh) |

The two High runs used the same 113 task IDs, Qwen4-35B-A3B Unsloth UD-IQ4_XS, and the same Strata mtp-1207 settings on a single RTX 3090. The 256K run passed 18 more tasks (+15.93 percentage points). It gained 27 passes and lost 9 on the matched task set. No scored 256K trial exhausted its context, and 13 of the 27 tasks that exhausted it at 128K passed at 256K.

Four infrastructure or operator cancellations were replayed at 256K. The [replay log](runs/256k-high/data/replays.csv) records the affected trials. The 256K folder includes its own [checksums](runs/256k-high/SHA256SUMS), [evaluation journal](runs/256k-high/logs/evaluation.log), and [request-level throughput log](runs/256k-high/logs/strata-throughput.csv).

For compatibility with existing links and scripts, the original Hugging Face dataset still exposes both CSVs. Its `default` configuration is **128K high**; `256k_high` is **256K high**. Each new dataset above contains only its own run.

## Three-run comparison

| Configuration | Passed / 113 | Pass rate | Binary verdicts | Median scored time |
| --- | ---: | ---: | ---: | ---: |
| 128K high | 37/113 | 32.74% | 113 | 527.1 s |
| 256K high | 55/113 | 48.67% | 113 | 524.7 s |
| 256K xhigh | **65/113** | **57.52%** | 112 | 865.2 s |

All three configurations target the same 113 task IDs. Xhigh recorded 65 passes, 47 scored failures and one verifier timeout without a verdict. The timeout earns zero credit only in the full-suite aggregate. The raw verifier reward and test counts for that task are missing, not zero. The scored-only rate is 65/112 (58.04%).

On the 112 task IDs with a binary verdict in all three runs, High 128K passed 37, High 256K passed 55 and Xhigh passed 65. Against 256K high, xhigh gained 28 passes, lost 18 and left 66 outcomes unchanged (37 shared passes, 29 shared failures). It took a median **320.6 s more per matched scored task**. That is the median of task-by-task time differences, not the difference between the two overall medians.

[Download the three-run comparison CSV](data/comparison-128k-high-vs-256k-high-vs-256k-xhigh.csv). The [original High-only comparison](data/comparison-128k-vs-256k-high.csv) stays available without changes.

## Side-by-side measurements for both High runs

Both runs used the same host: **AMD Ryzen 7 7800X3D, NVIDIA GeForce RTX 3090 (24 GiB VRAM), 32 GiB RAM**, Windows 11 Pro with WSL 2. Both used the same Qwen4-35B-A3B UD-IQ4_XS, Strata q4-lite/CUDA 13, int8 KV, mtp-1207, scoring harness, and 113 task IDs. Full settings are in each report.

| Result or timing | 128K high | 256K high |
| --- | --- | --- |
| Scored tasks | 113 | 113 |
| Pass@1 | 32.74% (37/113) | 48.67% (55/113) |
| Verifier failures | 76 | 58 |
| Scored trials with agent errors | 28 | 0 |
| Context-window exhaustions | 27 | 0 |
| Cancelled attempts replayed | 0 | 4 |
| Elapsed wall time | 20 h 5 min 56 s | 21 h 9 min 53 s |
| Median scored trial duration | 527.1 s | 524.7 s |

| Strata server | 128K high | 256K high |
| --- | --- | --- |
| Requests logged | 8,500 | 9,360 |
| Input tokens | 514,619,946 | 653,089,000 |
| Cached input tokens | 508,759,034 | 646,806,680 |
| Uncached input tokens | 5,860,912 | 6,282,320 |
| Cache share | 98.86% | 99.04% |
| Output tokens | 5,792,504 | 6,137,276 |
| Largest logged prompt | 130,570 tokens | 239,132 tokens |
| Prefill throughput (uncached) | 1,973.9 tok/s | 1,828.3 tok/s |
| Decode throughput | 242.9 tok/s | 236.9 tok/s |
| MTP draft acceptance | 79.27% | 78.76% |

| Pier agent, scored trials | 128K high | 256K high |
| --- | --- | --- |
| Input tokens | 509,517,348 | 646,308,507 |
| Cached input tokens | 503,658,708 | 640,075,832 |
| Output tokens | 5,794,315 | 6,084,353 |

The expanded context yielded **18 more passes (+15.93 percentage points)** in this matched single-run comparison. Its 256K server counters include work from the four cancelled attempts; elapsed wall time includes pauses. The median uses one scored trial per task. The two token-accounting sources use different scopes and should not be added.

[Download the paired task comparison CSV](data/comparison-128k-vs-256k-high.csv): **113 rows joined by task ID**, with both rewards, agent status, timing, steps, token counters, and the pass/fail transition. It does not create a pooled benchmark score or replace either original results file.

## 128K run details

**32.74% pass@1 (37/113)** in one independent local run on December 8, 2026.
The evaluated model was Qwen4-35B-A3B with Unsloth's **UD-IQ4_XS GGUF**,
reasoning effort **high**, and a **131,072-token context**. The full run took
about **20 hours and 6 minutes**.

| Setting | Value |
|---|---|
| Benchmark | [DeepSWE 1.1](https://github.com/datacurve-ai/deep-swe/tree/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea), all 113 tasks, one attempt per task |
| Agent and scoring | mini-swe-agent 2.4.6, Pier 0.3.1, Docker on WSL 2, isolated v1.1 verifier |
| Base weights | [Unsloth UD-IQ4_XS GGUF, revision 85a51187](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/UD-IQ4_XS), with a local Strata repack |
| Host | GeForce RTX 3090 (24 GiB), Ryzen 7 7800X3D, 32 GiB system memory |
| Serving | Strata q4-lite with CUDA 13, int8 KV cache, experts mapped from GGUF |
| Sampling | Temperature 1.0, top-p 0.95, top-k 20, up to 8,192 output tokens per request |

## MTP build

The server used the local **mtp-1207** build, converted to Strata's native
Q8_0/Q8_0 draft layer from the
[Unsloth Q8_0 MTP sidecar at revision 400b9113](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/400b9113d44de8dfb8541a690aebbeaf8f597d3b/MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf).
The local sidecar's SHA-256 matches that revision. The benchmark log records
`--spec 3 --spec-min-p 0.5`, and Strata accepted about 79.3% of proposed draft
tokens. The source GGUF and converted draft-weight fingerprints are recorded in
[run.json](run.json).

## Scoring and caveats

- The isolated verifier validated **37 patches** and scored the other **76** as zero.
- **28** trials raised an agent error. In **27**, the context window was exhausted.
  Two of those trials already had a committed patch that passed verification, so
  they count among the 37 passes. One other trial reported a nonzero agent exit.
- Among the 76 zero-reward trials, 50 finished without an agent error, 25 exhausted
  the context window, and one had the other agent exit error.
- The wrapper reported the agent errors after writing the results. All 113 trials
  have final records. This is a single local run. The [Datacurve methodology](https://arxiv.org/html/2607.07946#S5)
  aggregates approximately four runs per configuration for its leaderboard.

## Token accounting

| Counter | Strata server log | Pier agent accounting |
|---|---:|---:|
| Input tokens | 514,619,946 | 509,517,348 |
| Cached input tokens | 508,759,034 | 503,658,708 |
| Generated output tokens | 5,792,504 | 5,794,315 |

The sources report separate measurements. The per-task CSV uses Pier's
counters, and the request-level CSV uses the Strata server counters.
The server reused **98.86%** of the prompt tokens across **8,500** logged
requests. The aggregate prefill throughput, measured on uncached tokens, was
**1,974 tok/s**. Aggregate decode throughput was **243 tok/s**. Each throughput
is the total token count divided by the summed stage duration.

## Files

- [data/results.csv](data/results.csv) has one row per trial, with the verifier
  reward, agent outcome, test counts, wall time and Pier token counters.
- [logs/evaluation.log](logs/evaluation.log) is a chronological journal derived
  from the trial records.
- [logs/strata-throughput.csv](logs/strata-throughput.csv) contains the numeric
  counters extracted from Strata's request summary lines.
- [run.json](run.json) records the configuration, revisions, checksums and totals.
- [SHA256SUMS](SHA256SUMS) contains checksums of the published files.

For a comparable rerun, pin the benchmark revision and model fingerprints above,
serve the recorded model and context with MTP enabled, and run Pier sequentially
with one mini-swe-agent attempt per task and the isolated verifier. See the
[DeepSWE run guide](https://deepswe.datacurve.ai/run) for the harness setup.

Mirrors: [GitHub](https://github.com/mohand-h-max/deepswe-qwen4-35b-a3b-local) ·
[Hugging Face](https://huggingface.co/datasets/MohandH/deepswe-qwen4-35b-a3b-local).
