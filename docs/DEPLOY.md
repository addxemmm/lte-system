[English](DEPLOY.md) | [简体中文](DEPLOY.zh-CN.md)

# Deployment and rollback

> Current source defaults are UI **18081**, API **8081**, with API exposure still opt-in. The immutable published Hub 2.1 image retains its old baked-in UI default/`EXPOSE 8080`; it was not overwritten. Run it with explicit `LTE_UI_LISTEN=0.0.0.0:18081` and publish `18081:18081`; the current server uses this configuration. Bare `8080/tcp` metadata is not host publishing nor an active listener. See [port unification record](PORTS_2026-09-09.md).
>
> Development machines only edit, test and manage Git. Docker builds, container replacement and SDR validation run on the server. The version remains **2.1**. Container creation starts management services but never starts the LTE cell automatically.

> **Breaking deployment default:** The direct `HOST:8081` API used by older clients is no longer listening or published by default. The default entry is the Web console on `HOST:18081` and its limited same-origin management gateway. Legacy clients or full-API tests must explicitly set `LTE_EXPOSE_API=true`; bridge deployments must also add `docker-compose.test.yml` to publish 8081.

## 1. Files, ports and scope

| Mode | Compose files | Host entry | Direct full API |
|---|---|---|---|
| bridge default | `deploy/docker/docker-compose.bridge.yml` | `${LTE_UI_PORT:-18081}:18081` | Disabled, not published |
| bridge test | bridge + `deploy/docker/docker-compose.test.yml` | `${LTE_UI_PORT:-18081}:18081` | `${LTE_API_PORT:-8081}:8081`, enabled |
| host default | `deploy/docker/docker-compose.yml` | `${LTE_UI_LISTEN:-0.0.0.0:18081}` | Disabled; no port map |
| host test | host base + `LTE_EXPOSE_API=true` | `LTE_UI_LISTEN` | `LTE_LISTEN` (default `0.0.0.0:8081`); still no `ports` |

Never combine the bridge and host **base files**. `docker-compose.test.yml` is only a bridge test override. `LTE_UI_PORT` and `LTE_API_PORT` must differ during tests. The application rejects equal internal UI/API listen ports only when `expose_api=true`. Dockerfile `EXPOSE` metadata is not network isolation.

The console's same-origin `/api/v1` includes only management reads plus `GET/POST/DELETE /api/v1/cell`, all behind the original Bearer-token gate. It does not proxy crack, SIM, upload, capture or subscriber writes. Access the full API only through the explicitly enabled direct listener. See [Web UI](WEB_UI.md) for the exact route list.

## 2. Synchronize source and local validation

Deployment scripts package **working-tree contents of Git-tracked files**. Stage new files with `git add`; tracked unstaged edits are included. Real subscriber databases, wordlists, private `configs/app.yaml`, `.env*`, runtime logs and captures are excluded. Sync/build scripts neither recreate containers nor start a cell.

```powershell
# Windows development host: sync; -Build builds remotely without replacement.
./scripts/deploy_from_windows.ps1 -HostAlias TARGET -Build
```

```bash
# Linux development host: sync and remote build, no container replacement.
bash scripts/deploy_to_ubuntu.sh addx@TARGET
```

Run before handoff or server build:

```bash
go test ./...
go vet ./...
python -m unittest discover -s scripts/tests -v
```

Do not run Docker builds/containers, radio probes or long-lived services on the development machine.

## 3. Configuration, token, Host and TLS

Private server `.env` example; never commit a real token:

```dotenv
LTE_IMAGE=ltesystem-dep:WEB_TEST_TAG
LTE_UI_PORT=18081
LTE_API_PORT=8081
LTE_EXPOSE_API=false
LTE_API_TOKEN=TOKEN
```

Bridge container addresses are fixed at `0.0.0.0:18081` and `0.0.0.0:8081`; host mode can override them with `LTE_UI_LISTEN`/`LTE_LISTEN`. `LTE_EXPOSE_API` is a strict boolean accepting only `true`/`false`. A nonempty `LTE_API_TOKEN` overrides YAML `api_token`; an empty environment value does not erase the YAML token. Never put the token in an image, URL, Git or `/ui-config.json`.

For a private YAML, select it through a read-only bind mount and keep it outside the image/Git:

```yaml
services:
  lte-system:
    environment:
      LTE_CONFIG: /run/lte-system/app.yaml
    volumes:
      - type: bind
        source: /ABSOLUTE/PATH/app.yaml
        target: /run/lte-system/app.yaml
        read_only: true
        bind:
          create_host_path: false
```

List every custom console DNS name in YAML `ui_allowed_hosts` as a hostname only, without scheme/port. An empty list accepts literal IPs and localhost by default. An anonymous console still lets any reachable user invoke gateway-permitted cell start/stop; the Host allowlist does not replace a token, firewall or trusted management network.

Origin validation uses direct `r.TLS` as seen by Go and currently does not trust `X-Forwarded-Proto`. Ordinary TLS termination can make the browser's `https` Origin disagree with backend HTTP, causing 403 on mutations. Validate same-origin/direct-TLS behavior before adding a proxy; do not weaken checks by spoofing Origin or forwarded-protocol headers.

## 4. Resolve and back up the actual data volume

`lte-data` is a logical name; the actual volume depends on the Compose project. Resolve it from the existing container, ensure no SIM/upload operation is in flight, never assume a bare `lte-data`, and never run `down -v`.

```bash
set -euo pipefail
umask 077
RELEASE=$(date -u +%Y%m%dT%H%M%SZ)
OLD_IMAGE=$(docker inspect ltesystem --format '{{.Image}}')
PROJECT=$(docker inspect ltesystem --format '{{index .Config.Labels "com.docker.compose.project"}}')
DATA_VOLUME=$(docker inspect ltesystem --format '{{range .Mounts}}{{if and (eq .Destination "/data") (eq .Type "volume")}}{{.Name}}{{end}}{{end}}')
test -n "$PROJECT" && test -n "$DATA_VOLUME"
docker volume inspect "$DATA_VOLUME" >/dev/null
BACKUP_DIR="$HOME/lte-backups/$RELEASE"
mkdir -p "$BACKUP_DIR"; chmod 700 "$BACKUP_DIR"
printf '%s\n' "$OLD_IMAGE" > "$BACKUP_DIR/image-id.txt"
printf '%s\n' "$PROJECT" > "$BACKUP_DIR/project.txt"
printf '%s\n' "$DATA_VOLUME" > "$BACKUP_DIR/volume.txt"
# Optional only when rollback-image retention is requested; the current test deployment keeps no rollback image per user request.
# docker tag "$OLD_IMAGE" "ltesystem-dep:rollback-$RELEASE"
docker stop --time 210 ltesystem
docker run --rm --network none --read-only --entrypoint tar \
  --mount "type=volume,src=$DATA_VOLUME,dst=/data,readonly" \
  --mount "type=bind,src=$BACKUP_DIR,dst=/backup" \
  "$OLD_IMAGE" czf /backup/data.tgz -C /data .
tar tzf "$BACKUP_DIR/data.tgz" >/dev/null
sha256sum "$BACKUP_DIR/data.tgz" > "$BACKUP_DIR/data.tgz.sha256"
```

If backup fails, immediately `docker start ltesystem` and do not replace it. The backup contains private subscriber data; restrict permissions and never upload it. Retaining the same volume also retains the newest SQN.

## 5. Two build paths

### 5.1 Canonical full build

`deploy/docker/Dockerfile` is the canonical release path: it rebuilds the pinned srsRAN core, runs CPU CTests, builds the Go+embed console and assembles the full runtime. Use it for releases or any core/UHD/dependency change.

```bash
export LTE_IMAGE="ltesystem-dep:$RELEASE"
docker compose -p "$PROJECT" -f deploy/docker/docker-compose.bridge.yml config --quiet
docker compose -p "$PROJECT" -f deploy/docker/docker-compose.bridge.yml build
```

### 5.2 Web upgrade on a verified 2.1 core

`deploy/docker/Dockerfile.web-upgrade` is only for an existing image whose core is confirmed identical to the current 2.1 core. `RUNTIME_BASE` is mandatory: pass `ltesystem-dep:2.1` or an immutable image ID/digest explicitly. It uses the server's cached `golang:1.26.8-bookworm` to compile a fresh Go+embed frontend, then replaces only `/usr/local/bin/lte-system` and `/app/configs/app.yaml` derived from non-secret `configs/app.yaml.example`. srsRAN, UHD, pySIM, system libraries and entrypoint remain from the base.

```bash
BASE_IMAGE=ltesystem-dep:2.1       # or a verified immutable sha256 image reference
REVISION=$(git rev-parse HEAD)
WEB_IMAGE="ltesystem-dep:web-test-${REVISION:0:12}"
docker build -f deploy/docker/Dockerfile.web-upgrade \
  --build-arg RUNTIME_BASE="$BASE_IMAGE" \
  --build-arg OCI_VERSION=2.1 \
  --build-arg OCI_REVISION="$REVISION" \
  -t "$WEB_IMAGE" .
```

This build has no token build argument and never bakes a real token. OCI `version`/`revision` labels are overridden by build args. Because the parent 2.1 image may carry legacy `EXPOSE 8081` metadata, inspection of the incremental image may show both 18081/8081; that publishes nothing. The boundary remains `LTE_EXPOSE_API=false` plus Compose publishing only 18081. The canonical full image declares only 18081.

The incremental build is not a general upgrade path. Use the canonical Dockerfile whenever the base core is not explicitly matched, VERSION/core/dependencies change, or a formal release is produced.

For this test candidate, a read-only comparison from the actual 2.1 base (`c18151d`) to current source found no C++, firmware or static-radio-configuration changes; differences were limited to the application example config and third-party documentation. This establishes the incremental-core prerequisite only for this base/candidate pair, not for other tags.

## 6. Test-image replacement and validation

Build first and complete the section 4 backup, then recreate the default bridge deployment. Reuse the original `PROJECT`, actual volume and private env/override; do not modify other containers. These commands do not start a cell.

```bash
export LTE_IMAGE="$WEB_IMAGE"
COMPOSE=deploy/docker/docker-compose.bridge.yml
docker compose -p "$PROJECT" -f "$COMPOSE" config --quiet
docker compose -p "$PROJECT" -f "$COMPOSE" up -d --no-build --force-recreate
ACTUAL_VOLUME=$(docker inspect ltesystem --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}')
test "$ACTUAL_VOLUME" = "$DATA_VOLUME"
curl -fsS http://127.0.0.1:${LTE_UI_PORT:-18081}/ui-config.json
docker logs --tail 50 ltesystem
```

Validate the 18081 page/assets and five-field `/ui-config.json`; with a token, verify unauthorized gateway requests return 401 and authorized requests succeed; confirm 8081 is not listening/published by default; verify permitted console routes and gateway 404 for crack/SIM/upload/capture. Confirm in a browser that the token is page-memory only and clears on refresh. Do not select “Start cell” during basic smoke validation.

### Dual-port full API test

```bash
COMPOSE_BASE=deploy/docker/docker-compose.bridge.yml
COMPOSE_TEST=deploy/docker/docker-compose.test.yml
test "${LTE_UI_PORT:-18081}" != "${LTE_API_PORT:-8081}"
docker compose -p "$PROJECT" -f "$COMPOSE_BASE" -f "$COMPOSE_TEST" config --quiet
docker compose -p "$PROJECT" -f "$COMPOSE_BASE" -f "$COMPOSE_TEST" up -d --no-build --force-recreate
BASE=http://127.0.0.1:${LTE_API_PORT:-8081} bash scripts/smoke.sh
```

The test override explicitly sets `LTE_EXPOSE_API=true` while retaining 18081. In host-mode tests, set only that environment value: do not add the test override or use `ports`. Smoke reads only `/api/v1/cell` and `/api/v1/profile`; it never starts/stops a cell, programs a SIM, uploads, captures or cracks.

## 7. Management mode without hardware probes

The normal `/entrypoint.sh` retains full LTE semantics: select FPGA, refresh/seed `/data`, start `pcscd`, probe UHD/bladeRF, then execute Go. If a management test must avoid probing an SDR used by another task, create a private override:

```yaml
services:
  lte-system:
    entrypoint: ["/usr/local/bin/lte-system"]
```

Use it only after confirming `docker_lte-data` (or the actual volume resolved from the existing container) is already seeded and will be mounted unchanged. This skips FPGA selection, `sib.conf`/`rb.conf` refresh, first-run `wordlist.list` seeding, PC/SC and radio probes; do not use it for an empty volume or first deployment. Direct Go startup does not start a cell automatically. Restore the normal entrypoint for full LTE or SIM-programming behavior.

## 8. Rollback

This section applies only to deployments that chose to retain a rollback image. The current test deployment keeps data backups and source snapshots, not obsolete images or tags; recovery without the old image requires a rebuild rather than the fast switch below.

```bash
export LTE_IMAGE="ltesystem-dep:rollback-$RELEASE"
docker compose -p "$PROJECT" -f deploy/docker/docker-compose.bridge.yml up -d --no-build --force-recreate
curl -fsS http://127.0.0.1:${LTE_UI_PORT:-18081}/ui-config.json
```

Keep the same data volume during image rollback. Restore `data.tgz` only when necessary, with the service stopped and SHA-256 verified; restoration overwrites names and must not roll back newer SQNs. Retain the old image and backup; do not clean build cache before acceptance. A host rollback must restore the host compose and profile network/DNS together, not only the image.

## 9. Bridge and runtime boundaries

- Bridge needs Compose >= 2.36.0 for fixed container `eth0`; default `172.30.8.0/24` must not overlap the `172.16.0.0/24` UE pool, LAN, VPN or another bridge.
- `/dev/bus/usb`, `lte-data:/data`, `privileged`, `UHD_FPGA=compat` and `stop_grace_period: 210s` remain identical across host/bridge.
- Container creation starts management only; cell start remains explicit, and bridge profiles should use network `auto`. Container DNS and UE PCO DNS are separate settings.
- Do not flush host iptables, globally set FORWARD to ACCEPT, or modify a shared GSM container.

---
**Navigation:** [Docs Index](README.md) · [Web UI](WEB_UI.md) · [API](API.md) · [Docker](../deploy/docker/README.md) · [Migration](MIGRATION.md)
