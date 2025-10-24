FROM nvcr.io/nvidia/rapidsai/base:25.10-cuda13-py3.13

WORKDIR /work

# 1. Copy uv (The fast installer)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

COPY requirements.txt .

ENV UV_CACHE_DIR="/tmp/uv-cache"

RUN uv pip install --system -r requirements.txt \
    && uv pip install --system --upgrade jupyterlab \
    && rm -rf ${UV_CACHE_DIR}