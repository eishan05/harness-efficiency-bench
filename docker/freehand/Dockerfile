FROM python:3.12-slim-bookworm

# Freehand (microsoft/FreeHand, PyPI `freehand-ai`): minimal coding-agent harness
# with one bash tool, a ~200-word runtime prompt, and a model-editable transcript.
ARG FREEHAND_VERSION=0.1.2

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git ripgrep \
    && rm -rf /var/lib/apt/lists/*

RUN python -m pip install --no-cache-dir "freehand-ai==${FREEHAND_VERSION}" \
    && test "$(freehand --version)" = "freehand ${FREEHAND_VERSION}"

COPY run-agent /opt/harness/run-agent
RUN chmod +x /opt/harness/run-agent

ENV HOME=/freehand-home \
    FREEHAND_HOME=/freehand-home/.freehand
WORKDIR /workspace
