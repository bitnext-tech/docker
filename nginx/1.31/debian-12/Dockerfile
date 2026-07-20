# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/golang:1.26-bookworm AS render-template
ARG RENDER_TEMPLATE_VERSION=1.0.10
RUN git clone --depth 1 --branch "v${RENDER_TEMPLATE_VERSION}" https://github.com/bitnami/render-template /src
WORKDIR /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/render-template ./cmd/render-template 2>/dev/null || \
    CGO_ENABLED=0 go build -ldflags "-s -w" -o /opt/bitnami/common/bin/render-template .

FROM docker.io/library/debian:bookworm-slim AS nginx
ARG NGINX_VERSION=1.31.10
ARG NGINX_SHA256=a9b690957fca84abdae8a9b52d66b1bb459282d7f01fe4b94b498ed8e977bdb3
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl libgeoip-dev libpcre2-dev libssl-dev libxml2-dev libxslt1-dev zlib1g-dev
RUN mkdir /src && cd /src && \
    curl -SsLf "https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz" -o nginx.tar.gz && \
    echo "${NGINX_SHA256}  nginx.tar.gz" | sha256sum -c - && \
    tar -zxf nginx.tar.gz --strip-components=1
WORKDIR /src
# Upstream modules only: the third-party vts, geoip2, brotli, njs and substitutions-filter modules are not built.
RUN ./configure --prefix=/opt/bitnami/nginx \
      --with-http_stub_status_module --with-stream --with-http_gzip_static_module --with-mail \
      --with-http_realip_module --with-http_v2_module --with-http_ssl_module --with-mail_ssl_module \
      --with-http_gunzip_module --with-threads --with-http_auth_request_module --with-http_sub_module \
      --with-http_geoip_module --with-compat --with-stream_realip_module --with-stream_ssl_module \
      --with-stream_ssl_preread_module --with-cc-opt=-Wno-stringop-overread && \
    make -j"$(nproc)" && make install && \
    mkdir -p /opt/bitnami/nginx/modules

FROM docker.io/library/debian:bookworm-slim

ARG TARGETARCH

LABEL org.opencontainers.image.base.name="docker.io/library/debian:bookworm-slim" \
      org.opencontainers.image.description="NGINX image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/nginx" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="nginx" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="1.31.10"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates gettext libcrypt1 libgcc-s1 libgeoip1 libicu72 liblzma5 libpcre2-8-0 libssl3 libstdc++6 libxml2 libxslt1.1 openssl procps zlib1g
COPY --from=render-template /opt/bitnami/common /opt/bitnami/common
COPY --from=nginx /opt/bitnami/nginx /opt/bitnami/nginx
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true
RUN ln -sf /dev/stdout /opt/bitnami/nginx/logs/access.log
RUN ln -sf /dev/stderr /opt/bitnami/nginx/logs/error.log

COPY rootfs /
RUN /opt/bitnami/scripts/nginx/postunpack.sh
ENV APP_VERSION="1.31.10" \
    BITNAMI_APP_NAME="nginx" \
    IMAGE_REVISION="0" \
    NGINX_HTTPS_PORT_NUMBER="" \
    NGINX_HTTP_PORT_NUMBER="" \
    PATH="/opt/bitnami/common/bin:/opt/bitnami/nginx/sbin:$PATH"

EXPOSE 8080 8443

STOPSIGNAL SIGQUIT
WORKDIR /app
USER 1001
ENTRYPOINT [ "/opt/bitnami/scripts/nginx/entrypoint.sh" ]
CMD [ "/opt/bitnami/scripts/nginx/run.sh" ]
