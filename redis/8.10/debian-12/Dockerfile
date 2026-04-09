# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/golang:1.26-bookworm AS wait-for-port
ARG WAIT_FOR_PORT_VERSION=1.0.11
RUN git clone --depth 1 --branch "v${WAIT_FOR_PORT_VERSION}" https://github.com/bitnami/wait-for-port /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/wait-for-port .

FROM docker.io/library/debian:bookworm-slim AS redis
ARG REDIS_VERSION=8.10.3
ARG REDIS_SHA256=edde778f6bdee7581e42fc139ca9e07e2822212092f7501f99989656e3629d02
RUN apt-get update && apt-get install -y --no-install-recommends build-essential ca-certificates curl libssl-dev pkg-config
RUN mkdir /src && cd /src && \
    curl -SsLf "https://download.redis.io/releases/redis-${REDIS_VERSION}.tar.gz" -o redis.tar.gz && \
    echo "${REDIS_SHA256}  redis.tar.gz" | sha256sum -c - && \
    tar -zxf redis.tar.gz --strip-components=1
WORKDIR /src
# Core server only: the optional modules need Rust, cmake and boost.
RUN make -C src -j"$(nproc)" BUILD_TLS=yes && \
    make -C src install PREFIX=/opt/bitnami/redis && \
    mkdir -p /opt/bitnami/redis/etc && \
    sed '/^loadmodule /d' redis.conf > /opt/bitnami/redis/etc/redis-default.conf

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="Redis container image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/redis" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="redis" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="8.10.3"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates libgcc-s1 libgomp1 libssl3 libstdc++6 procps
COPY --from=wait-for-port /opt/bitnami/common /opt/bitnami/common
COPY --from=redis /opt/bitnami/redis /opt/bitnami/redis
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true
RUN ln -s /opt/bitnami/scripts/redis/entrypoint.sh /entrypoint.sh
RUN ln -s /opt/bitnami/scripts/redis/run.sh /run.sh

COPY rootfs /
RUN /opt/bitnami/scripts/redis/postunpack.sh
ENV APP_VERSION="8.10.3" \
    BITNAMI_APP_NAME="redis" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/common/bin:/opt/bitnami/redis/bin:$PATH"

EXPOSE 6379

USER 1001
ENTRYPOINT [ "/opt/bitnami/scripts/redis/entrypoint.sh" ]
CMD [ "/opt/bitnami/scripts/redis/run.sh" ]
