# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0
# Modifications Copyright bitnext-tech contributors.

FROM docker.io/library/debian:bookworm-slim AS postgresql
ARG POSTGRESQL_VERSION=18.7
ARG POSTGRESQL_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
ARG PGAUDIT_VERSION=18.0
ARG PGAUDIT_SHA256=988e8afeda320ebe0a3e632ef6b6bce5d3a08346c2e100a173a585c9521d1fa5
RUN apt-get update && apt-get install -y --no-install-recommends \
      bison build-essential ca-certificates curl bzip2 flex libicu-dev libldap2-dev liblz4-dev \
      libedit-dev libreadline-dev libssl-dev libxml2-dev libxslt1-dev libzstd-dev pkg-config uuid-dev zlib1g-dev
RUN mkdir /src && cd /src && \
    curl -SsLf "https://ftp.postgresql.org/pub/source/v${POSTGRESQL_VERSION}/postgresql-${POSTGRESQL_VERSION}.tar.bz2" -o pg.tar.bz2 && \
    echo "${POSTGRESQL_SHA256}  pg.tar.bz2" | sha256sum -c - && \
    tar -jxf pg.tar.bz2 --strip-components=1
WORKDIR /src
# Core server, contrib modules and pgaudit.
RUN ./configure --prefix=/opt/bitnami/postgresql --with-libedit-preferred --with-openssl --with-libxml \
      --with-libxslt --with-readline --with-icu --with-uuid=e2fs --with-ldap --with-lz4 --with-zstd \
      CFLAGS=-O2 && \
    make world-bin -j"$(nproc)" && \
    make install-world-bin
RUN mkdir /pgaudit && cd /pgaudit && \
    curl -SsLf "https://github.com/pgaudit/pgaudit/archive/refs/tags/${PGAUDIT_VERSION}.tar.gz" -o pgaudit.tar.gz && \
    echo "${PGAUDIT_SHA256}  pgaudit.tar.gz" | sha256sum -c - && \
    tar -zxf pgaudit.tar.gz --strip-components=1 && \
    make USE_PGXS=1 PG_CONFIG=/opt/bitnami/postgresql/bin/pg_config && \
    make USE_PGXS=1 PG_CONFIG=/opt/bitnami/postgresql/bin/pg_config install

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
      org.opencontainers.image.description="PostgreSQL container image maintained by bitnext-tech" \
      org.opencontainers.image.documentation="https://github.com/bitnext-tech/docker/tree/main/postgresql" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/bitnext-tech/docker" \
      org.opencontainers.image.title="postgresql" \
      org.opencontainers.image.vendor="bitnext-tech" \
      org.opencontainers.image.version="18.7.0"

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates libbsd0 libbz2-1.0 libedit2 libffi8 libgcc-s1 libgmp10 libgnutls30 libhogweed6 libicu72 libidn2-0 libldap-2.5-0 liblz4-1 liblzma5 libmd0 libnettle8 libp11-kit0 libreadline8 libsasl2-2 libsqlite3-0 libssl3 libstdc++6 libtasn1-6 libtinfo6 libunistring2 libuuid1 libxml2 libxslt1.1 libzstd1 locales procps zlib1g
COPY --from=nss-wrapper /opt/bitnami/common/lib /opt/bitnami/common/lib
COPY --from=postgresql /opt/bitnami/postgresql /opt/bitnami/postgresql
RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true
RUN update-locale LANG=C.UTF-8 LC_MESSAGES=POSIX && \
    DEBIAN_FRONTEND=noninteractive dpkg-reconfigure locales && \
    echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen
RUN /opt/bitnami/scripts/locales/generate-locales.sh

COPY rootfs /
RUN /opt/bitnami/scripts/postgresql/postunpack.sh
ENV APP_VERSION="18.7.0" \
    BITNAMI_APP_NAME="postgresql" \
    IMAGE_REVISION="0" \
    LANG="en_US.UTF-8" \
    LANGUAGE="en_US:en" \
    NSS_WRAPPER_LIB="/opt/bitnami/common/lib/libnss_wrapper.so" \
    PATH="/opt/bitnami/common/bin:/opt/bitnami/postgresql/bin:$PATH"

VOLUME [ "/bitnami/postgresql", "/docker-entrypoint-initdb.d", "/docker-entrypoint-preinitdb.d" ]

EXPOSE 5432

USER 1001
ENTRYPOINT [ "/opt/bitnami/scripts/postgresql/entrypoint.sh" ]
CMD [ "/opt/bitnami/scripts/postgresql/run.sh" ]
