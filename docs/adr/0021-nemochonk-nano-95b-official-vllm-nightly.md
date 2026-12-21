# ADR 0021: Serve Mistral 5 Nano (NemoChonk 95B-A7B) on the official vLLM nightly

**Status:** Accepted - unverified pending deploy
**Date:** 2026-12-21
**Supersedes:** ADR 0020

## Context

Mistral released `mistralai/NemoChonk-Nano-95B-A7B-Preview` (Mistral 5 Nano) on
2026-12-17: 95.2B total / 6.7B active parameters, text and image input, tool
calling, built-in 3-token MTP, MXFP4 experts, 63.3 GB on disk. Its model card
reports 35.6 on the Artificial Analysis Intelligence Index against 24.7 for
Qwen4-35B-A3B, including the agentic-coding panels ADR 0020 accepted a
regression on (Terminal-Bench 4.1: 32.8 vs 21.2; FrontierCode: 28.2 vs 16.1).

The model card recommends Mistral's own vLLM fork, which does not support the
Spark's GPU (sm_121) without patches. Upstream vLLM now does: model support
merged in vllm#75326 and DGX Spark support in vllm#75682 (2026-12-19). Neither
is in a release yet; the recipe requires >= 0.37.0 or a nightly.

## Decision

- **Image:** `vllm/vllm-openai` nightly `5abeebdb` (2026-12-21), pinned by
  multi-arch digest `sha256:4e7e3f07...db4086`. It contains both PRs.
- **Checkpoint:** `mistralai/NemoChonk-Nano-95B-A7B-Preview`, served as
  **`nemochonk-nano-95b-a7b`**.
- **Flags:** the vLLM recipe's DGX Spark profile, which was verified on a Spark
  in vllm#75682: `--gpu-memory-utilization 0.65 --max-model-len 262144`,
  `mistral` tokenizer/config formats and parsers, MTP with 3 tokens.
  `--load-format mistral` comes from the model card.

Additions to the recipe:

| Setting | Why |
|---|---|
| `--moe-backend humming` | This host runs driver 580.159.03. The nightly picks Marlin for these experts, and its CUDA 13.2 wheel ships Marlin's MoE kernels as PTX that R580 cannot JIT (`cudaErrorUnsupportedPtxVersion`); the recipe's own answer is an R595+ driver. Humming compiles its kernels itself. A Spark test in vllm#75326 also measured it faster than Marlin: 195 vs 160 tok/s at 16 streams, 2,802 vs 1,679 tok/s prefill. |
| `--mm-encoder-attn-backend TORCH_SDPA` | Same PTX problem in the vision encoder's FlashAttention, reported on driver 580 by two community Spark recipes. paperless-gpt's OCR needs vision. |
| `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` | A 229K-token prefill grew memory by 0.6 GB with it and 15.8 GB without (vllm#75682). On unified memory that growth comes out of the host. |
| `--max-num-seqs 16` | The default is 256. Real load is Hermes and its helper tasks, two devloop jobs and paperless-gpt. A lower cap reserves less memory for batches that never happen, and a runaway client queues instead of slowing every agent. Community Spark recipes run the same value. |
| `VLLM_USE_RUST_FRONTEND` removed | The Rust frontend does not implement `mistral_common`. `auto` chooses Python for this model; `1` would bypass that choice. |
| `--override-generation-config '{"min_p":0.005}'` | Mistral's recommended sampling. The other two values are already defaults, and no client sends `min_p`. |
| `--disable-flashinfer-autotune` | ADR 0014's rule for this box. |
| `HUMMING_CACHE_DIR` | Keeps JIT-compiled kernels across container restarts, in an existing mount. |

Considered for the agent workload and left at the recipe's value:

- **Prefill chunk (`--max-num-batched-tokens`, 2,048 on GB10).** Community
  recipes use 8,192, but published Spark prefill is no faster with it (about
  2,500 tok/s at 8,192 vs 2,800 at the recipe default). Each larger chunk would
  also stall other running streams for about 3 s, which hurts Hermes while
  devloop is working.
- **Context (262,144).** Reading that much uncached takes over a minute and a
  half, and the pool holds about eight sessions of that size. More context
  would mean raising memory utilization, which is unmeasured on this box.
- **Sub-block prefix checkpoints (`--enable-mamba-shared-prefix-checkpoint`).**
  Prefix caching already resumes on 1,408-token blocks, so this saves about
  half a second at most per request.

From the recipe's `docker run`, `--privileged`, the Hugging Face cache mount and
the floating `nightly` tag are not used, for the reasons in ADR 0020.

Qwen4-35B-A3B-FP8 stays in `models/models.json`, downloaded but not served.
Rolling back is then a revert of `compose.yaml` with no 60 GB download. Remove
the entry once this model has proven itself.

## Consequences

- **Breaking rename.** Clients naming `qwen4-35b-a3b` get 404. The home-server
  change must land right after this one deploys.
- **Stricter requests**, all HTTP 400 when violated:
  - `reasoning_effort` accepts only `low`, `high` (default) and `max`. Checked
    against the checkpoint's `tekken.json`: `none`, `medium` and `xhigh` fail.
  - `chat_template_kwargs` is rejected. `any-given-sundai` (currently disabled
    in home-server) sends `{"reasoning_effort": "medium"}` that way and needs a
    code change before it is re-enabled.
- **Thinking cannot be disabled**, so clients with tight `max_tokens` can get
  empty `content`. home-server raises paperless-gpt's OCR limit for this.
- **The context window shrinks** from 731,136 to 262,144 tokens. Hermes' live
  config is pinned at 665,856 and must come down. At 0.65 utilization the full
  1M window does not fit; the KV pool holds about 2.2M tokens, so raising the
  window is possible later, with a memory measurement on this box.
- **Speed:** published stock-kernel figures on a Spark range from 18 to 29 tok/s
  for a single stream, against 36.5 measured here for Qwen4. Expect single-user
  decode to be slower. Community recipes reach ~70 tok/s by re-quantizing the
  trunk to INT4 on a patched fork; not adopted.
- **Known upstream bug:** the MTP draft layer reads the wrong residual
  (vllm#75717), which lowers acceptance but not output quality. The fix
  (vllm#75718, +5-7% throughput) is open; pick it up at the next image bump.
- **License:** Mistral 5 Ecosystem Open-Weight License. Fine for this homelab;
  it restricts model-as-a-service businesses and companies above $1B revenue.

## Verify after deploy

1. Startup log shows `HummingIndexedExperts` and the Python frontend, with no
   `cudaErrorUnsupportedPtxVersion`.
2. A chat request, a tool call and an image request all succeed.
3. `MemAvailable` stays clear of the watchdog's 4 GiB floor during a long prompt.
4. `guidellm/run.sh` for a baseline against `qwen4-baseline-2026-12-07.md`.
