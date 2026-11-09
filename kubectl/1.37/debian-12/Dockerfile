# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/golang:1.26-bookworm AS kubectl
ARG KUBECTL_VERSION=1.37.3
RUN git clone --depth 1 --branch "v${KUBECTL_VERSION}" https://github.com/kubernetes/kubernetes /src
WORKDIR /src
RUN V=k8s.io/component-base/version && \
    MINOR=$(echo "${KUBECTL_VERSION}" | cut -d. -f2) && \
    CGO_ENABLED=0 go build -trimpath \
      -ldflags "-s -w -X ${V}.gitVersion=v${KUBECTL_VERSION} -X ${V}.gitMajor=1 -X ${V}.gitMinor=${MINOR} -X ${V}.gitCommit=$(git rev-parse HEAD) -X ${V}.gitTreeState=clean -X ${V}.buildDate=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
      -o /opt/bitnami/kubectl/bin/kubectl ./cmd/kubectl

FROM docker.io/library/golang:1.26-bookworm AS yq
ARG YQ_VERSION=4.54.3
RUN git clone --depth 1 --branch "v${YQ_VERSION}" https://github.com/mikefarah/yq /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/yq .

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="kubectl image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/kubectl" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="kubectl" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="1.37.3"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates gettext git jq procps
COPY --from=yq /opt/bitnami/common/bin/ /opt/bitnami/common/bin/
COPY --from=kubectl /opt/bitnami/kubectl /opt/bitnami/kubectl
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN mkdir /.kube && chmod g+rwX /.kube
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true

ENV APP_VERSION="1.37.3" \
    BITNAMI_APP_NAME="kubectl" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/common/bin:/opt/bitnami/kubectl/bin:$PATH"

USER 1001
ENTRYPOINT [ "kubectl" ]
CMD [ "--help" ]
