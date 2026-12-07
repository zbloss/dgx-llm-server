# qwen4-35b-a3b baseline — guidellm concurrency sweep

Benchmarked with the repo's `guidellm/` harness (concurrency sweep `1,2,4,8`,
30 s/level, agentic-coding-shaped synthetic traffic — large first-turn prompt,
5k-token shared prefix bucket, multi-turn tool calls) against the **deployed
`qwen4-35b-a3b`** service via the gateway (`https://dgx.blosshomelab.com/v1`)
on 2026-12-07, ~1 hour after the ADR 0020 swap was merged and serving.

Run: `qwen4_20261207-201135.{json,csv}` (raw). Load generator: Python venv with
`guidellm[recommended]` + `xgrammar` + `load_kwargs trust_remote_code` (see
the companion PR fixing `Dockerfile`/`run.sh` for this — this sweep predates
those fixes and was run outside the harness image).

## Server throughput (guidellm aggregate, all requests)

| Streams | Output tok/s | Input tok/s | Total tok/s |
|---|---|---|---|
| 1 | 30.6 | 875.8 | 906.4 |
| 2 | 44.1 | 1502.1 | 1546.2 |
| 4 | 64.2 | 2525.5 | 2589.7 |
| 8 | **98.9** | 3392.8 | 3491.7 |

## Per-request latency (successful requests, median)

| Streams | TTFT | ITL | tok/s out (per stream, med) | spec tok/iter |
|---|---|---|---|---|
| 1 | 1.5 s | 27.4 ms | 36.5 | 2.38 |
| 2 | 2.1 s | 35.2 ms | 40.4 | 2.47 |
| 4 | 1.3 s | 51.2 ms | 53.2 | 2.47 |
| 8 | 3.4 s | 62.1 ms | 41.9 | 2.76 |

Time-to-first-**output**-token degrades at streams=8: ~6 s → 17.5 s median
(queueing under memory-bandwidth saturation), while TTFT (first token of any
kind) stays modest — consistent with prefill batching well but decode
contending.

## Reading the sweep

- **Single-stream 36–44 tok/s matches the published community range** for this
  stack (34–50 tok/s with MTP) — the number that governs interactive Hermes
  threads. Spec-decode counter shows 2.4–2.8 accepted tokens/iteration at every
  level: **MTP-3 is working, not silently disabled**.
- **Aggregate throughput scales 30.6 → 98.9 tok/s (3.2×) from streams=1→8** —
  no knee at 4. Per-request latency degrades at 8 (17.5 s to first output
  token), so the practical guidance is: interactive sessions ≤4 concurrent,
  overnight/batch workloads can go to ~8 and accept the latency trade.
- **27/27 requests successful, 0 errors** across all stages — stable under
  concurrent load.
- Prefix caching demonstrably kicks in: per-token input throughput spikes
  (1200+ tok/s bursts) in later stages once the 5k shared prefix is warm.

## Caveats

- 30 s windows with multi-turn agentic requests → small samples (3–10 completed
  requests/stage); treat exact numbers as ±10–15%. Directional, same limitation
  as the prior baseline sweeps in this directory.
- This run went through the Traefik gateway; the harness defaults target
  `http://192.168.68.104:8000` directly. Latency deltas are single-digit ms and
  don't affect conclusions here.

## Decision: baseline recorded

No action — the swap is validated under load. This file is the reference
baseline for any future serving changes (e.g. a second model slot, KV-cache
tuning, or the NVFP4-KV community patch should beat these numbers, especially
streams=1 and streams=8).

## Raw results

- `qwen4_20261207-201135.json` / `.csv` — this run
- Prior baselines for comparison: `qwen3.8-flash-next_20260916-122015.*`
  (22.5→53.3 tok/s sweep, see `qwen3.8-flash-next-vs-27b-comparison.md`),
  `qwen3.8-27b_20260904-*.json`