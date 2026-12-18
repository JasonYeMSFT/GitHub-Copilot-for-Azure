FROM ubuntu:24.04

USER root
ENV npm_config_registry=https://packagefeedproxy.microsoft.io/npm/
ENV USE_COPILOT_CLI_VERSION=1.0.112
RUN command apt-get update && apt-get install -y --no-install-recommends build-essential python3 libicu74
RUN command -v apt-get >/dev/null 2>&1 || { echo "harbor-exporter: base image must provide apt-get (Debian/Ubuntu). Pass installRuntime=false if your image already has Node.js + vally-cli."; exit 1; } && \
    apt-get update && apt-get install -y --no-install-recommends curl ca-certificates gnupg && \
    curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get install -y --no-install-recommends nodejs && \
    npm install -g @microsoft/vally-cli@0.16.0 && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /app
ENTRYPOINT []
