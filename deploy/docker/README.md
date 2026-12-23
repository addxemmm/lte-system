[English](README.md) | [简体中文](README.zh-CN.md)

# Docker Guide

Run Docker only on the SDR server; development hosts only edit, run Go/Python tests and manage Git. This work remains version **2.1**. Building or creating a container never starts the LTE cell automatically.

## Files

| File | Purpose |
|---|---|
| `Dockerfile` | Canonical three-stage full build: srsRAN + CPU CTests, Go+embed, runtime |
| `Dockerfile.web-upgrade` | Replace Go+embed and example config only on an identical, verified 2.1 core |
| `docker-compose.bridge.yml` | Recommended bridge base deployment, publishes Web `18081` only |
| `docker-compose.test.yml` | Bridge test override, explicitly enables and publishes full API `8081` |
| `docker-compose.yml` | Host-network compatibility/rollback base deployment, no `ports` |
| `entrypoint.sh` | FPGA selection, data seeding, PC/SC, radio probe, start Go |
| `select-uhd-fpga.sh` | `stock` / `compat` / `auto` FPGA selection |

Never merge the bridge and host base Compose files. Only `docker-compose.test.yml` may be added as the second file for bridge testing.

## Architecture

Canonical Dockerfile:

```text
ubuntu:22.04 srs-builder
  └─ pinned srsRAN_4G + local patches + seven CPU CTests
golang:1.22-bookworm go-builder
  └─ cmd/ + internal/ (including internal/webui/static go:embed assets)
ubuntu:22.04 runtime
  └─ srsRAN/UHD/pySIM/tools + one /usr/local/bin/lte-system
```

Frontend assets live under `internal/webui/static`; `COPY internal/ ./internal/` includes every embed input. There is no Node/npm/nginx stage. The canonical image declares `EXPOSE 18081`. Port 8081 is the direct full API enabled only for explicit test/legacy use. `EXPOSE` neither publishes a port nor creates a security boundary.

## Listeners and Compose

| Base/override | `LTE_UI_LISTEN` | `LTE_EXPOSE_API` | `LTE_LISTEN` | Host publishing |
|---|---|---|---|---|
| bridge base | `0.0.0.0:18081` | `false` | `0.0.0.0:8081` (not bound) | `${LTE_UI_PORT:-18081}:18081` |
| bridge + test | same | `true` | `0.0.0.0:8081` | UI + `${LTE_API_PORT:-8081}:8081` |
| host base | `${LTE_UI_LISTEN:-0.0.0.0:18081}` | `${LTE_EXPOSE_API:-false}` | `${LTE_LISTEN:-0.0.0.0:8081}` | host namespace, no `ports` |

`LTE_EXPOSE_API` accepts only `true`/`false`. The application rejects equal internal UI/API ports only when it is true. Bridge test values `LTE_UI_PORT`/`LTE_API_PORT` must also differ or Docker publishing fails.

Default 18081 serves static console assets, a five-field non-sensitive `/ui-config.json`, and a limited same-origin management gateway. The gateway retains the original Bearer-token gate and includes only management reads and cell start/stop; it does not proxy crack, SIM, upload or capture. The full API is available only after explicitly enabling its direct listener. This breaks legacy clients that assumed `HOST:8081` was available by default.

## Token, Host and TLS

A nonempty `LTE_API_TOKEN` overrides YAML `api_token`; an empty environment value does not erase the file value. The browser keeps the token only in current-page memory and sets the Bearer header on same-origin requests; re-enter it after refresh. Never put a real token in build args, images, Git or URLs.

YAML `ui_allowed_hosts: []` accepts literal IP/localhost by default. List custom DNS names explicitly as hostname-only values without scheme/port. Restrict anonymous mode to trusted networks and prefer a token to reduce DNS-rebinding and unauthenticated cell-control risk.

Origin comparison uses direct TLS state and does not trust `X-Forwarded-Proto`. Ordinary TLS termination may make browser `https` Origin disagree with backend HTTP and return 403 for UI mutations; validate same-origin behavior end to end before adding a proxy.

## Full build

The full Dockerfile is the only canonical path for formal releases or core/dependency changes. It retains the pinned srsRAN revision, local patches and CPU CTests; upstream upgrades require patch review. The Docker build context is the repository root.

```bash
docker build -f deploy/docker/Dockerfile \
  -t ltesystem-dep:FULL_TAG .
```

## Fast Web upgrade

After a full build cache has been cleared, `Dockerfile.web-upgrade` may reuse an existing `ltesystem-dep:2.1` (or immutable image ID/digest) **only after its core is confirmed identical**. `RUNTIME_BASE` has no default, so omission fails the build. Its Go builder uses the server-cached `golang:1.26.8-bookworm`.

```bash
REVISION=$(git rev-parse HEAD)
docker build -f deploy/docker/Dockerfile.web-upgrade \
  --build-arg RUNTIME_BASE=ltesystem-dep:2.1 \
  --build-arg OCI_VERSION=2.1 \
  --build-arg OCI_REVISION="$REVISION" \
  -t "ltesystem-dep:web-test-${REVISION:0:12}" .
```

The app layer replaces only:

- `/usr/local/bin/lte-system` (fresh Go + embedded Web UI)
- `/app/configs/app.yaml` (from non-secret repository `configs/app.yaml.example`)
- OCI version/revision/base labels

It does not rebuild/replace srsRAN, UHD, pySIM, system packages or the normal entrypoint, and accepts no token build argument. A parent 2.1 image may retain legacy `EXPOSE 8081` metadata; default Compose still publishes only 18081 and `LTE_EXPOSE_API=false` does not bind the direct API. Formal releases return to the full Dockerfile.

The read-only comparison from the actual 2.1 base (`c18151d`) to this candidate found no C++, firmware or static-radio-config changes; only the application example config and third-party documentation differed. This candidate therefore meets the incremental prerequisite. Recheck every other base.

## Server start and stop

Default bridge:

```bash
COMPOSE=deploy/docker/docker-compose.bridge.yml
docker compose -p "$PROJECT" -f "$COMPOSE" config --quiet
docker compose -p "$PROJECT" -f "$COMPOSE" up -d --no-build --force-recreate
curl -fsS http://127.0.0.1:${LTE_UI_PORT:-18081}/ui-config.json
docker compose -p "$PROJECT" -f "$COMPOSE" stop
```

Bridge dual-port test:

```bash
BASE=deploy/docker/docker-compose.bridge.yml
TEST=deploy/docker/docker-compose.test.yml
test "${LTE_UI_PORT:-18081}" != "${LTE_API_PORT:-8081}"
docker compose -p "$PROJECT" -f "$BASE" -f "$TEST" config --quiet
docker compose -p "$PROJECT" -f "$BASE" -f "$TEST" up -d --no-build --force-recreate
BASE=http://127.0.0.1:${LTE_API_PORT:-8081} bash scripts/smoke.sh
```

For a host test, set private environment `LTE_EXPOSE_API=true` and use only `docker-compose.yml`; host networking uses no `ports` and never adds the test override.

## Normal entrypoint and management-only override

The normal `entrypoint.sh` preserves full LTE behavior: select FPGA; create/refresh static `/data` configuration and a missing wordlist; start `pcscd`; probe UHD/bladeRF; then execute Go. It does not start a cell.

For a management test that must avoid probing a shared SDR, use a private Compose override:

```yaml
services:
  lte-system:
    entrypoint: ["/usr/local/bin/lte-system"]
```

Use it only while mounting the same actual, **already seeded** `lte-data` volume; never use it for an empty volume or first deployment. It skips FPGA selection, static-config refresh, wordlist seeding, PC/SC and radio probes. Restore the normal entrypoint for initial seeding, full LTE or SIM-programming behavior. See the [deployment guide](../../docs/DEPLOY.md) and [Web UI](../../docs/WEB_UI.md).

## Preserved deployment contracts

- Fixed bridge `eth0`, Compose >= 2.36.0; default `172.30.8.0/24` does not overlap UE `172.16.0.0/24`.
- Host/bridge preserve `/dev/bus/usb`, `lte-data:/data`, `privileged`, `UHD_FPGA=compat` and the 210-second stop grace.
- Resolve the actual volume from the existing container; never `down -v` or overwrite the newest SQN during upgrade/rollback.
- Back up the data volume; retain old images/caches until acceptance, then clean only selected obsolete artifacts according to the user's retention choice. The current test deployment explicitly does not retain rollback images.

---
**Navigation:** [README](../../README.md) · [DEPLOY](../../docs/DEPLOY.md) · [WEB_UI](../../docs/WEB_UI.md) · [SDR](../../docs/SDR.md)
