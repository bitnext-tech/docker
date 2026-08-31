# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/node:24-bookworm AS ui
ARG ARGOCD_VERSION=3.5.9
RUN git clone --depth 1 --branch "v${ARGOCD_VERSION}" https://github.com/argoproj/argo-cd /src
WORKDIR /src/ui
RUN npm install -g corepack@0.34.6 && corepack enable && pnpm install --frozen-lockfile
ENV ARGO_VERSION=${ARGOCD_VERSION} NODE_ENV=production NODE_ONLINE_ENV=online NODE_OPTIONS=--max_old_space_size=8192
RUN pnpm build

FROM docker.io/library/golang:1.26-bookworm AS argocd
ARG ARGOCD_VERSION=3.5.9
RUN git clone --depth 1 --branch "v${ARGOCD_VERSION}" https://github.com/argoproj/argo-cd /src
WORKDIR /src
COPY --from=ui /src/ui/dist/app ui/dist/app
RUN GIT_TAG="v${ARGOCD_VERSION}" GIT_TREE_STATE=clean GIT_COMMIT="$(git rev-parse HEAD)" make argocd-all && \
    mkdir -p /opt/bitnami/argo-cd/bin /opt/bitnami/argo-cd/hack /opt/bitnami/argo-cd/app && \
    cp dist/argocd /opt/bitnami/argo-cd/bin/argocd && \
    cp hack/gpg-wrapper.sh hack/git-verify-wrapper.sh /opt/bitnami/argo-cd/hack/ && \
    for n in server repo-server cmp-server application-controller dex notifications applicationset-controller k8s-auth commit-server util; do \
      ln -s /opt/bitnami/argo-cd/bin/argocd "/opt/bitnami/argo-cd/bin/argocd-$n"; \
    done

FROM docker.io/library/golang:1.26-bookworm AS helm
ARG HELM_VERSION=4.3.2
RUN git clone --depth 1 --branch "v${HELM_VERSION}" https://github.com/helm/helm /src
WORKDIR /src
RUN V=helm.sh/helm/v4/internal/version && \
    CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X ${V}.version=v${HELM_VERSION} -X ${V}.gitCommit=$(git rev-parse HEAD) -X ${V}.gitTreeState=clean" \
      -o /opt/bitnami/helm/bin/helm ./cmd/helm

FROM docker.io/library/golang:1.27-bookworm AS kustomize
ARG KUSTOMIZE_VERSION=5.8.3
RUN git clone --depth 1 --branch "kustomize/v${KUSTOMIZE_VERSION}" https://github.com/kubernetes-sigs/kustomize /src
WORKDIR /src/kustomize
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X sigs.k8s.io/kustomize/api/provenance.version=v${KUSTOMIZE_VERSION}" \
      -o /opt/bitnami/kustomize/bin/kustomize .

FROM docker.io/library/debian:bookworm-slim AS nss-wrapper
ARG NSS_WRAPPER_VERSION=1.1.16
ARG NSS_WRAPPER_SHA256=dc79ab072779be4403b45b60cd044dd13780d4bb9675d27abf1932ada7c8a88d
RUN apt-get update && apt-get install -y --no-install-recommends build-essential ca-certificates cmake curl pkg-config
RUN mkdir /src && cd /src && \
    curl -SsLf "https://ftp.samba.org/pub/cwrap/nss_wrapper-${NSS_WRAPPER_VERSION}.tar.gz" -o nss.tar.gz && \
    echo "${NSS_WRAPPER_SHA256}  nss.tar.gz" | sha256sum -c - && \
    tar -zxf nss.tar.gz --strip-components=1 && \
    cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/opt/bitnami/common -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_BUILD_TYPE=Release && \
    cmake --build build -j"$(nproc)" && cmake --install build

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="Argo CD image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/argo-cd" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="argo-cd" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="3.5.9"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates git git-lfs gnupg openssh-client procps
COPY --from=nss-wrapper /opt/bitnami/common/lib /opt/bitnami/common/lib
COPY --from=helm /opt/bitnami/helm /opt/bitnami/helm
COPY --from=kustomize /opt/bitnami/kustomize /opt/bitnami/kustomize
COPY --from=argocd /opt/bitnami/argo-cd /opt/bitnami/argo-cd
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true

COPY rootfs /
RUN /opt/bitnami/scripts/argo-cd/postunpack.sh
ENV APP_VERSION="3.5.9" \
    BITNAMI_APP_NAME="argo-cd" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/common/bin:/opt/bitnami/helm/bin:/opt/bitnami/argo-cd/bin:/opt/bitnami/argo-cd/hack:/opt/bitnami/kustomize/bin:$PATH"

USER 1001
ENTRYPOINT [ "/opt/bitnami/scripts/argo-cd/entrypoint.sh" ]
CMD [ "argocd", "--help" ]
