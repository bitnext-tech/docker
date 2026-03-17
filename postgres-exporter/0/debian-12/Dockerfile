# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/golang:1.26-bookworm AS exporter
ARG POSTGRES_EXPORTER_VERSION=0.21.1
RUN git clone --depth 1 --branch "v${POSTGRES_EXPORTER_VERSION}" https://github.com/prometheus-community/postgres_exporter /src
WORKDIR /src
RUN V=github.com/prometheus/common/version && \
    CGO_ENABLED=0 go build -ldflags "-s -w -X ${V}.Version=${POSTGRES_EXPORTER_VERSION} -X ${V}.Revision=$(git rev-parse HEAD) -X ${V}.Branch=HEAD" \
      -o /opt/bitnami/postgres-exporter/bin/postgres_exporter ./cmd/postgres_exporter

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="PostgreSQL exporter image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/postgres-exporter" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="postgres-exporter" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="0.21.1"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates procps
COPY --from=exporter /opt/bitnami/postgres-exporter /opt/bitnami/postgres-exporter
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true

ENV APP_VERSION="0.21.1" \
    BITNAMI_APP_NAME="postgres-exporter" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/postgres-exporter/bin:$PATH"

EXPOSE 9187

WORKDIR /opt/bitnami/postgres-exporter
USER 1001
ENTRYPOINT [ "postgres_exporter" ]
