# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/golang:1.26-bookworm AS contour
ARG CONTOUR_VERSION=1.33.8
RUN git clone --depth 1 --branch "v${CONTOUR_VERSION}" https://github.com/projectcontour/contour /src
WORKDIR /src
RUN B=github.com/projectcontour/contour/internal/build && \
    CGO_ENABLED=0 go build -mod=readonly -tags "oidc gcp osusergo netgo" \
      -ldflags "-s -w -X ${B}.Version=v${CONTOUR_VERSION} -X ${B}.Sha=$(git rev-parse HEAD) -X ${B}.Branch=v${CONTOUR_VERSION}" \
      -o /opt/bitnami/contour/bin/contour ./cmd/contour

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="Contour container image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/contour" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="contour" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="1.33.8"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates procps
COPY --from=contour /opt/bitnami/contour /opt/bitnami/contour
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true
RUN ln -s /opt/bitnami/contour/bin/contour /bin/contour

ENV APP_VERSION="1.33.8" \
    BITNAMI_APP_NAME="contour" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/contour/bin:$PATH"

USER 1001
ENTRYPOINT [ "contour" ]
