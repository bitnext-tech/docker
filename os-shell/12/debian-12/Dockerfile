# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/golang:1.26-bookworm AS yq
ARG YQ_VERSION=4.54.3
RUN git clone --depth 1 --branch "v${YQ_VERSION}" https://github.com/mikefarah/yq /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/yq .

FROM docker.io/library/golang:1.26-bookworm AS wait-for-port
ARG WAIT_FOR_PORT_VERSION=1.0.11
RUN git clone --depth 1 --branch "v${WAIT_FOR_PORT_VERSION}" https://github.com/bitnami/wait-for-port /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/wait-for-port .

FROM docker.io/library/golang:1.26-bookworm AS render-template
ARG RENDER_TEMPLATE_VERSION=1.0.10
RUN git clone --depth 1 --branch "v${RENDER_TEMPLATE_VERSION}" https://github.com/bitnami/render-template /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/render-template ./cmd/render-template 2>/dev/null || \
    CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/render-template .

FROM docker.io/library/golang:1.26-bookworm AS ini-file
ARG INI_FILE_VERSION=1.4.10
RUN git clone --depth 1 --branch "v${INI_FILE_VERSION}" https://github.com/bitnami/ini-file /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/ini-file .

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="Minimal shell utilities image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/os-shell" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="os-shell" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="12"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates curl jq procps
COPY --from=yq /opt/bitnami/common/bin/ /opt/bitnami/common/bin/
COPY --from=wait-for-port /opt/bitnami/common/bin/ /opt/bitnami/common/bin/
COPY --from=render-template /opt/bitnami/common/bin/ /opt/bitnami/common/bin/
COPY --from=ini-file /opt/bitnami/common/bin/ /opt/bitnami/common/bin/
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN useradd -r -u 1001 -g root os-shell
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true

ENV APP_VERSION="12" \
    BITNAMI_APP_NAME="os-shell" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/common/bin:$PATH"

USER 1001
