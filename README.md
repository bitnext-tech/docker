# bitnext-tech/docker

Container images forked from [bitnami/containers](https://github.com/bitnami/containers) (Apache-2.0).
Images publish to `ghcr.io/bitnext-tech/<name>` for `linux/amd64` and `linux/arm64`.

| Image | Version | Pull |
|---|---|---|
| argo-cd | 3.5.9 | `ghcr.io/bitnext-tech/argo-cd:3.5.9-debian-12-r0` |
| contour | 1.33.8 | `ghcr.io/bitnext-tech/contour:1.33.8-debian-12-r0` |
| dex | 2.46.1 | `ghcr.io/bitnext-tech/dex:2.46.1-debian-12-r0` |
| envoy | 1.34.14 | `ghcr.io/bitnext-tech/envoy:1.34.14-debian-12-r0` |
| kubectl | 1.37.3 | `ghcr.io/bitnext-tech/kubectl:1.37.3-debian-12-r0` |
| nginx | 1.31.10 | `ghcr.io/bitnext-tech/nginx:1.31.10-debian-12-r0` |
| os-shell | 12 | `ghcr.io/bitnext-tech/os-shell:12-debian-12-r0` |
| postgres-exporter | 0.21.1 | `ghcr.io/bitnext-tech/postgres-exporter:0.21.1-debian-12-r0` |
| postgresql | 18.7.0 | `ghcr.io/bitnext-tech/postgresql:18.7.0-debian-12-r0` |
| redis | 8.10.3 | `ghcr.io/bitnext-tech/redis:8.10.3-debian-12-r0` |
| redis-exporter | 1.99.0 | `ghcr.io/bitnext-tech/redis-exporter:1.99.0-debian-12-r0` |
| redis-sentinel | 8.10.3 | `ghcr.io/bitnext-tech/redis-sentinel:8.10.3-debian-12-r0` |

Each image keeps Bitnami's `/opt/bitnami` layout and entrypoint scripts, so the
[charts](https://github.com/bitnext-tech/charts) work unchanged. Unlike upstream, the
Dockerfiles build from upstream source (checksum-pinned) on `debian:bookworm-slim`.
They no longer depend on `downloads.bitnami.com` or `bitnami/minideb`.

## Differences from Bitnami

- redis: core server only. RediSearch, RedisJSON, RedisBloom and RedisTimeSeries are not built.
- postgresql: core, contrib and pgaudit. PostGIS, pgvector, orafce and pljava are not built.
- envoy: upstream's release binary (1.34 line, matching contour 1.33), not a source build.
  Bazel needs hours of CPU.
- nginx: upstream modules only. The third-party vts, geoip2, brotli, njs and substitutions-filter modules are not built.
- os-shell: yq, wait-for-port, render-template and ini-file. Bitnami's `scuttle` is dropped; no chart uses it.
- argo-cd: also bundles helm 4.3.2 and kustomize 5.8.3, with the UI built from source.

## Layout and release

`<app>/<major.minor>/debian-12/Dockerfile`. Bump `APP_VERSION` or `IMAGE_REVISION` in the
Dockerfile, push to `main`, and the `release` workflow builds the changed image on native
amd64 and arm64 runners and pushes the tags `<version>-debian-12-r<rev>`, `<version>`,
`<major.minor>`, `<major>` and (newest version of an app) `latest`.
Pull requests build without pushing. Run the workflow manually to rebuild all or one app.
