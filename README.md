# dgx-llm-server

Serves a quantized LLM from a DGX Spark over the local network via an OpenAI-compatible API. Models are managed through git - push a config change to swap the model without touching the DGX Spark.

**Endpoint:** `https://dgx.blosshomelab.com`

---

## How it works

- **A single vLLM server** (`vllm/vllm-openai`, pinned by digest to a nightly) serves `mistralai/NemoChonk-Nano-95B-A7B-Preview` (Mistral 5 Nano) as `nemochonk-nano-95b-a7b` on port 8000. There is no model-swap-by-name - one model, always resident.
- **`models/models.json`** is the GitOps manifest: push a change here and the self-hosted GitHub Actions runner on the DGX Spark downloads the new HuggingFace repo, removes the obsolete one, and restarts the stack.
- **`compose.yaml`** carries the vLLM launch flags (the official vLLM recipe's DGX Spark profile plus two workarounds for the host's R580 driver, see `docs/adr/0021-nemochonk-nano-95b-official-vllm-nightly.md`) - edit it directly to retune the model. Expect a long first start (kernel compile); the healthcheck allows 30 minutes.
- **Traefik** in the homelab K8s cluster terminates TLS and routes `dgx.blosshomelab.com` to the DGX Spark's fixed IP on port 8000. The manifests that actually do this live in the `home-server` GitOps repo (`kubernetes/apps/ml/dgx-vllm/`, Flux-managed) - `k8s/` in *this* repo is an illustrative example only, kept for reference, not applied anywhere.
- The endpoint has no API key auth - access is scoped by network/Traefik routing, not by a bearer token.

---

## Prerequisites (DGX Spark)

- Docker with [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- `huggingface-cli` available on the runner (`pip install huggingface_hub[cli]`)
- GitHub Actions self-hosted runner registered with label `dgx-spark`
- CUDA 12.8+ (required for Blackwell/SM120)

---

## First-time setup

**1. Register the self-hosted runner on the DGX Spark:**

Go to your GitHub repo → Settings → Actions → Runners → New self-hosted runner.
Follow the instructions, and when prompted for labels add `dgx-spark`.

**2. Start the server manually for the first run:**
```bash
docker compose up -d
```
Watch progress as the model loads (expect a long first start while kernels compile):
```bash
docker compose logs -f vllm-server
```

**3. Enable the systemd service so the stack starts on boot:**

Create `/etc/systemd/system/dgx-llm-server.service`:
```ini
[Unit]
Description=DGX LLM Server (vLLM docker compose stack)
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/zbloss/Projects/dgx-llm-server
ExecStart=/usr/bin/docker compose up -d --remove-orphans
ExecStop=/usr/bin/docker compose down
TimeoutStartSec=300

[Install]
WantedBy=multi-user.target
```
Then enable it:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now dgx-llm-server.service
```

**4. Apply the K8s manifests:**

The manifests that actually route `dgx.blosshomelab.com` live in the `home-server` GitOps repo (`kubernetes/apps/ml/dgx-vllm/`), applied automatically by Flux. `k8s/` in *this* repo is an illustrative example only - useful as a reference for what the real ones look like, but not something you `kubectl apply` here. To change routing, DGX Spark IP, or Prometheus scraping, edit the files in `home-server` instead.

**5. Add `HF_TOKEN` as a GitHub Actions secret** (repo → Settings → Secrets and variables → Actions → New repository secret). Required to download the model from HuggingFace during the GitOps sync - the `vllm-server` container itself never talks to HuggingFace (`HF_HUB_OFFLINE=1`).

**6. Trigger the first model download:**

Push any change to `models/models.json` or `compose.yaml`, or run the workflow manually from the Actions tab.

---

## Swapping the model

1. Update the entry in `models/models.json` (`name`, `hf_repo`, and an optional `allow_patterns` filter if the new repo publishes multiple quant variants and you only want one).
2. Update `compose.yaml`'s `vllm serve` path / `--served-model-name` to match the new local path and repo id.
3. Push to `main`.

The GitHub Actions workflow runs on the DGX Spark, downloads the new model, removes the obsolete directory, and restarts the stack.

---

## Model

| Served model name | Model | Format | HF repo | GPU |
|---|---|---|---|---|
| `nemochonk-nano-95b-a7b` | Mistral 5 Nano Preview (95B/6.7B-active hybrid MoE + vision) | MXFP4 experts + MXFP8/BF16 trunk, Mistral-format safetensors | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | tensor-parallel-size 1, `gpu-memory-utilization 0.65`, FP8 KV cache (automatic), Humming MoE kernels |

MTP speculative decoding (3 tokens), `mistral` reasoning and tool-call parsers, `--max-model-len 262144`, `--max-num-seqs 16`. Replaced Qwen4-35B-A3B per `docs/adr/0021-nemochonk-nano-95b-official-vllm-nightly.md`. The Qwen4 checkpoint stays in `models/models.json`, downloaded but not served, as a quick rollback; drop the entry once this model has proven itself.

Request rules that differ from Qwen4 (violations return HTTP 400):

- `reasoning_effort` accepts only `low`, `high` (default) or `max`. Thinking cannot be turned off, so leave room for it in `max_tokens`.
- Set it as a top-level request field. `chat_template_kwargs` is rejected.
- Mistral recommends `temperature=1.0`, `top_p=1.0`, `min_p=0.005`; the server defaults to these.

---

## Client configuration

All clients use `https://dgx.blosshomelab.com/v1` as the base URL and `nemochonk-nano-95b-a7b` in the `model` field. No API key is required.

**Claude Code / shell environment:**
```bash
export OPENAI_BASE_URL=https://dgx.blosshomelab.com/v1
export OPENAI_API_KEY=unused
```

**Pi.dev (`~/.config/pi/models.json`):**
```json
{
  "providers": [{
    "name": "dgx-spark",
    "type": "openai",
    "baseUrl": "https://dgx.blosshomelab.com/v1",
    "apiKey": "unused",
    "models": ["nemochonk-nano-95b-a7b"]
  }]
}
```

**Python / K8s workloads:**
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://dgx.blosshomelab.com/v1",
    api_key="unused",
)
response = client.chat.completions.create(
    model="nemochonk-nano-95b-a7b",
    messages=[{"role": "user", "content": "Hello"}],
)
```

**Kubernetes pod environment variables:**
```yaml
env:
  - name: OPENAI_BASE_URL
    value: "https://dgx.blosshomelab.com/v1"
  - name: OPENAI_API_KEY
    value: "unused"
```

---

## Verify GPU offload

After startup, confirm the model loaded successfully:
```bash
docker compose logs vllm-server | grep -i "error\|loaded weights"
curl -s http://localhost:8000/v1/models | jq .
```

---

## File reference

| File | Purpose |
|---|---|
| `compose.yaml` | Docker Compose: single `vllm-server` container with all vLLM launch flags |
| `models/models.json` | GitOps manifest: HuggingFace repo (and optional quant filter) for the model |
| `k8s/*.yaml` | Illustrative examples only - not applied anywhere. The real manifests (Service, IngressRoute/HTTPRoute, ServiceMonitor) live in `home-server`'s `kubernetes/apps/ml/dgx-vllm/`, Flux-managed. |
| `.github/workflows/sync-models.yml` | GitOps workflow (runs on DGX Spark self-hosted runner) |
| `scripts/sync_models.py` | Downloads the model repo (filtered by `allow_patterns` if set), removes obsolete ones |
| `scripts/benchmark.py` | Lightweight single-stream benchmark (TTFT/TTFAT/tok-per-sec) for the repo's three fixed prompt profiles |
| `guidellm/` | Dockerized [guidellm](https://github.com/vllm-project/guidellm) benchmark - concurrency sweeps, latency percentiles. See below. |
| `docs/adr/` | Architecture decision records for the model stack's history |

---

## Benchmarking with guidellm

`guidellm` depends on `uvloop`, which doesn't build on Windows, so it runs in Docker - this also keeps the load generator off the same machine as the server under test, which running it directly on the Spark would not.

```bash
./guidellm/run.sh [duration_seconds]   # default 30s per sweep step
```

This builds the image (if needed), runs a `sweep` profile (synchronous -> throughput -> ramping constant-rate steps) against `nemochonk-nano-95b-a7b` on the Spark, and writes timestamped results to `guidellm/results/<model>_<YYYYmmdd-HHMMSS>.{json,csv}` for tracking performance over time across config changes. Override `TARGET`, `TOKENIZER_MODEL`, or `MODEL_NAME` env vars to point at a different server or model.
