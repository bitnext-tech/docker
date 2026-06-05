# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/golang:1.26-bookworm AS exporter
ARG REDIS_EXPORTER_VERSION=1.99.0
RUN git clone --depth 1 --branch "v${REDIS_EXPORTER_VERSION}" https://github.com/oliver006/redis_exporter /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w -X main.BuildVersion=v${REDIS_EXPORTER_VERSION} -X main.BuildCommitSha=$(git rev-parse HEAD) -X main.BuildDate=$(date -u +%Y-%m-%d)" \
      -o /opt/bitnami/redis-exporter/bin/redis_exporter .

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="Redis exporter image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/redis-exporter" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="redis-exporter" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="1.99.0"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates procps
COPY --from=exporter /opt/bitnami/redis-exporter /opt/bitnami/redis-exporter
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true

ENV APP_VERSION="1.99.0" \
    BITNAMI_APP_NAME="redis-exporter" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/redis-exporter/bin:$PATH"

EXPOSE 9121

WORKDIR /opt/bitnami/redis-exporter
USER 1001
ENTRYPOINT [ "redis_exporter" ]
