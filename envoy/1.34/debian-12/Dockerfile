# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

# Envoy's upstream release binary; a from-source build needs Bazel and hours of CPU.
FROM docker.io/envoyproxy/envoy:v1.34.14 AS envoy

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="Envoy image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/envoy" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="envoy" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="1.34.14"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates procps
COPY --from=envoy /usr/local/bin/envoy /opt/bitnami/envoy/bin/envoy
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true

ENV APP_VERSION="1.34.14" \
    BITNAMI_APP_NAME="envoy" \
    IMAGE_REVISION="0" \
    PATH="/opt/bitnami/envoy/bin:$PATH"

USER 1001
ENTRYPOINT [ "/opt/bitnami/envoy/bin/envoy" ]
CMD [ "-c", "/opt/bitnami/envoy/conf/envoy.yaml" ]
