FROM python:3.12-slim

RUN pip install --no-cache-dir uv

RUN uv pip install --system --no-cache "guidellm[recommended]"

# Qwen4-35B-A3B's tokenizer is a remote-code tokenizer (encoding_qwen4.py)
# and its import-time dependency check fails without xgrammar installed.
# Required by --tokenizer kind=huggingface_auto,model=Qwen/Qwen4-35B-A3B-FP8.
RUN uv pip install --system --no-cache xgrammar

# NemoChonk ships only Mistral's tekken.json (v15), no HF tokenizer files;
# transformers loads it through mistral-common.
RUN uv pip install --system --no-cache "mistral-common>=1.13"

ENTRYPOINT ["guidellm"]