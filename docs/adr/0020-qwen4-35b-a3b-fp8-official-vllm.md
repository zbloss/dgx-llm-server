# ADR 0020: Serve Qwen4-35B-A3B-FP8 with the official vLLM qwen4 image

**Status:** Accepted - unverified pending deploy
**Date:** 2026-12-07
**Supersedes:** ADR 0019 (and, through it, the Qwen3.8-Flash-Next era of 0016-0018)

## Context

Qwen released `Qwen/Qwen4-35B-A3B` (2026-12-03, Apache 2.0): the post-trained
open model of the Qwen4 architecture (hybrid Gated DeltaNet + Qwen Sparse
Attention, 35B total / 3B active + 20B n-gram embeddings + 2B MTP head,
native 1M context). It is the successor to Qwen3.8-Flash-Next, which this
stack has served since ADR 0016.

Decision drivers from research (Dec 2026):

- **Fits the Spark comfortably.** Official vLLM recipe lists DGX Spark
  (GB10) as supported hardware for the FP8 checkpoint: ~39.7 GB GPU-resident
  weights + ~20.5 GB host RAM for the n-gram table (CPU-offloaded by
  default). Only 3B active params/token vs Flash-Next's ~6B, so the
  273 GB/s memory-bandwidth bottleneck that defines this box gives roughly
  2x decode headroom; community Spark measurements with MTP spec decoding
  report ~50-60 tok/s single-user (vs the 30-40 range measured for
  Flash-Next on this box).
- **Better fit for the Hermes workload** (~80% of use): ~30% lower
  hallucination rate than Flash-Next (Artificial Analysis), stronger tool
  calling (89-91/100 Tool-Eval on GB10), far better DeepSWE (61.8 vs 58.7),
  1M context removes the 262K ceiling that pinches long agentic threads.
  It does regress vs Flash-Next on FrontierCode-AA (16.1 vs 27.1) and
  Terminal-Bench 4.1 (21.2 vs 24.2) — the agentic-coding panels. That is an
  accepted trade for the all-in swap; if overnight coding quality regresses,
  the follow-up is a second served slot or a llama.cpp hot-swap config, not
  a revert of this ADR.
- **Upstream vLLM supports Qwen4 day-0.** The entire reason for the
  community `eugr/spark-vllm-b12x` build (ADR 0019) was the missing
  b12x/PLE support for Flash-Next. Qwen4 needs none of that, so the stack
  moves back to the official `vllm/vllm-openai` image, on its `qwen4` tag.
  Fewer third-party dependencies, official tool-call/reasoning parsers
  (`qwen4`), MTP speculative decoding built in.

## Decision

- Replace the `vllm-server` service wholesale:
  - Image: `vllm/vllm-openai` pinned by digest to the `qwen4` tag
    (`sha256:63a160da...39d286`, 2026-12-04 build, multi-arch incl. arm64).
  - Checkpoint: `Qwen/Qwen4-35B-A3B-FP8` (the FP8 checkpoint, not BF16 —
    ~40 GB vs ~73 GB GPU footprint). `models/models.json` updated, so the
    GitOps sync downloads it and removes `nvidia--Qwen3.8-Flash-Next-FP4-Local`.
  - Served model name: **`qwen4-35b-a3b`** (was `qwen3.8-flash-next`).
- Serve flags = the vLLM recipe's DGX Spark configuration verbatim:
  `--trust-remote-code --enable-prefix-caching --tensor-parallel-size 1
  --max-model-len auto --disable-flashinfer-autotune
  --attention-config.indexer_kv_dtype fp8 --kv-cache-dtype fp8
  --gpu-memory-utilization 0.75 --enable-auto-tool-choice
  --tool-call-parser qwen4 --reasoning-parser qwen4
  --speculative-config '{"method":"mtp","num_speculative_tokens":3,
  "index_share_for_mtp_iteration":true}'`
- Recipe deviations (this repo's own, carried from ADR 0019):
  - Serve from the pre-downloaded `/models/Qwen--Qwen4-35B-A3B-FP8` with
    `HF_HUB_OFFLINE=1` (GitOps owns the download; container never talks to
    HF) instead of the recipe's `~/.cache/huggingface` mount + repo-id arg.
  - `--served-model-name qwen4-35b-a3b`, `--host 0.0.0.0 --port 8000`
    behind the compose `8000:8000` mapping for Traefik.
  - `VLLM_USE_RUST_FRONTEND=1` (recipe default env) and
    `VLLM_ENGINE_READY_TIMEOUT_S=1800` (recipe troubleshooting note: first
    Spark start can exceed the 600 s ready timeout; healthcheck
    `start_period: 900s` predates this — the env is the load-bearing one,
    raise the healthcheck to 1800s too if the first start flakes).
  - No `--privileged` (recipe's `docker run` uses it; ADR 0019 ran the same
    IPC/shm/ulimits/seccomp settings without it, unchallenged).
- Notable flag semantics:
  - `--kv-cache-dtype fp8`: the model's *native* NVFP4 KV cache is NOT
    supported on SM121 (Spark GPU arch) in official vLLM; FP8 KV is the
    supported Spark fallback. Community SM121a FlashInfer patches exist to
    unlock NVFP4 KV (+~10% decode) but they are experimental; revisit as a
    separate ADR if we want the extra speed and accept the per-image patch
    burden (this is the same failure class ADR 0014 documented — pin the
    digest and re-verify on every bump).
  - `--max-model-len auto`: uses the full window when KV allows, else
    lowers to fit (logged at startup). At 0.75 util this lands in the
    hundreds-of-K range, far above the old 262K pin. If startup logs show a
    KV-driven truncation below what agentic traffic needs, pin explicitly.
  - MTP replaces the b12x-only spec decode; keep `num_speculative_tokens: 3`
    (recipe default; GB10 community data suggests 1-3 is the sweet spot —
    retune via `guidellm/` rather than ad-hoc).
  - `--disable-flashinfer-autotune` mirrors ADR 0014's incident rule:
    never leave autotune enabled on this box (its kernel JIT OOM'd the host
    3x). ADR 0012's finding (the gate only skips on explicit False) still
    applies.
- `mem-watchdog` (ADR 0018) is unchanged and still targets
  `dgx-llm-server-vllm-server-1`. Its 4 GiB floor matters MORE here: the
  20.5 GB n-gram table lives in host RAM by default, so host MemAvailable
  starts ~20 GB lower than under ADR 0019's disk-offloaded PLE design. If
  the watchdog trips during startup after this swap, the first lever is
  `--engram-config '{"cpu_offload":false}'` only if KV math allows, else
  drop `--gpu-memory-utilization` to 0.7.
- Vision stays native (Qwen4 ships a vision encoder in-checkpoint). The
  paperless-gpt OCR path continues via the same endpoint under the new
  model name; verify one real document OCR after deploy (ADR 0019-era PR
  #99 flow).

## Consequences

- **Breaking rename:** every client pinning `qwen3.8-flash-next` must move
  to `qwen4-35b-a3b`. In home-server that is: `hermes-config-configmap.yaml`
  (model.default + custom_providers entry + all 11 `auxiliary.*` models),
  `paperless-gpt` (`LLM_MODEL`, `VISION_LLM_MODEL`), `any-given-sundai`
  (`LLM_MODEL`), `devloop` (`openai/qwen3.8-flash-next`), and the
  `dgx-llama-cpp/servicemonitor.yaml` comment. Coordinate: merge the
  home-server rename PR **after** this one deploys (clients that name the
  model explicitly will 404 against the old name; Hermes' live PVC config
  also needs the same edit post-merge — the configmap only seeds first
  boot).
- Hermes' `context_length` setting (262144 in the seed configmap) stays
  valid and conservative; the server now supports more, but Hermes-side
  context budgets are tuned to ~262K and raising that is its own change.
- Sampling semantics change: Qwen4 defaults to thinking mode
  (`reasoning_effort=high`, temp 1.0/top_p 0.95/top_k 20). Non-thinking
  traffic should pass `reasoning_effort:"none"` (not `"off"` on the vLLM
  chat path) with temp 0.7/top_p 0.8/presence_penalty 1.5. Consumers that
  currently pin sampling params (paperless-gpt title gen) work either way.
- Metrics: vLLM `vllm:*` series at `/metrics` as under ADR 0019 — the
  home-server ServiceMonitor (safe-path-only, ADR 0003/0019 rule) is
  unaffected.
- Disk: +~40 GB new checkpoint; sync removes the old ~85 GB FP4-Local
  directory, net negative.
- Rollback = revert this commit; `sync_models.py` re-downloads the
  FP4-Local checkpoint (HF_TOKEN secret unchanged) and the old digest is in
  git history.

## Validation results (2026-12-07, post-deploy)

guidellm concurrency sweep (1,2,4,8 streams; 30 s/level; agentic synthetic
traffic) against the deployed service — full analysis in
`guidellm/results/qwen4-baseline-2026-12-07.md`, raw JSON/CSV alongside:

- Single-stream **36.5 tok/s out** (published community range 34–50 with MTP),
  ITL 27.4 ms, TTFT 1.5 s — interactive latency target met.
- Aggregate output throughput scales **30.6 → 98.9 tok/s (3.2×)** from
  streams=1→8; no knee at 4, but time-to-first-output-token degrades ~6 s →
  ~17.5 s at 8 (queueing). Practical cap: ~4 concurrent interactive sessions,
  ~8 for batch.
- **MTP-3 confirmed active**: 2.4–2.8 accepted spec tokens/iteration at every
  concurrency level.
- 27/27 requests successful, 0 errors across all stages.
- Context: `--max-model-len auto` settled at **665,856** tokens (vs 262K under
  ADR 0019).
