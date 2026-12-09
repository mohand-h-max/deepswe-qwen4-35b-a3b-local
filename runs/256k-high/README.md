# Qwen4-35B-A3B on DeepSWE 1.1 at 256K

Qwen4-35B-A3B, Unsloth UD-IQ4_XS, scored **55/113 (48.67%)** locally with high reasoning effort and a 262,144-token context. The same 113 tasks yielded **37/113 (32.74%)** at 131,072 tokens, a difference of 18 successful tasks or 15.93 percentage points.

The run used Strata on an RTX 3090, the native Q8_0/Q8_0 MTP build mtp-1207, three speculative tokens, int8 KV, mini-swe-agent 2.4.6 and Pier 0.3.1. The DeepSWE task revision was 0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea. There is one scored verifier result per task. Four infrastructure or operator cancellations were replayed. The engine throughput log includes work from those attempts.

At 256K, 27 tasks changed from a failed result to a pass and 9 moved from a pass to a failed result. Of the 27 context exhaustions at 128K, 13 passed at 256K. The scored 256K trials recorded zero agent errors.

- data/results.csv records the scored trials.
- data/replays.csv records the four cancelled attempts.
- logs/evaluation.log records each scored verifier result in UTC.
- logs/strata-throughput.csv records token counts and timing for complete engine log entries.
- run.json gives the setup, score and token accounting. SHA256SUMS provides integrity checks.

These are results from one local run at each context setting.
