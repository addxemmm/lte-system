[English](WEB_UI.md) | [简体中文](WEB_UI.zh-CN.md)

# Web UI

The Web UI and Go API compile into the same `/usr/local/bin/lte-system` binary. Assets under `internal/webui/static` are packaged with `go:embed`. The image has no Node or nginx build/runtime layer; frontend changes require a new Go binary.

The version remains **2.1**. This page describes the general deployment contract. The 2026-09-09 test deployment is recorded in the [acceptance report](WEB_UI_RELEASE_2026-09-09.md).

## 1. Two listener surfaces

| Scenario | Web Console | Direct full API | Notes |
|---|---|---|---|
| bridge default | `HOST:${LTE_UI_PORT:-18081}` → `:18081` | Not listening or published | Recommended; publishes only the console port |
| bridge test | `HOST:${LTE_UI_PORT:-18081}` → `:18081` | `HOST:${LTE_API_PORT:-8081}` → `:8081` | Explicitly enabled by `docker-compose.test.yml` |
| host default | `${LTE_UI_LISTEN:-0.0.0.0:18081}` | Not listening | Host network has no `ports` isolation layer |
| host test | `LTE_UI_LISTEN` | `LTE_LISTEN` (default `0.0.0.0:8081`) | Set `LTE_EXPOSE_API=true`; do not use `ports` |

`ui_listen_addr` (default `:18081`) always starts the console. `listen_addr` (default `:8081`) defines the direct full-API address and binds only when `expose_api: true`. `LTE_UI_LISTEN` and `LTE_LISTEN` override the addresses. `LTE_EXPOSE_API` strictly accepts case-insensitive `true` or `false`; any other nonempty value fails startup.

Equal console/API listen ports are rejected only when `expose_api=true`. In bridge tests, `LTE_UI_PORT` and `LTE_API_PORT` must also differ or Docker cannot publish both host ports. `EXPOSE` is image metadata, not a firewall; the actual boundary is the application listener, Compose publishing and host firewall.

## 2. Console gateway scope

The console's same-origin `/api/v1` is **not a full API proxy**. It permits only the management reads and cell lifecycle calls used by the UI:

- `GET /api/v1/cell`, `POST /api/v1/cell`, `DELETE /api/v1/cell`
- `GET /api/v1/network`
- `GET /api/v1/ues`, `GET /api/v1/ues/{imsi}`
- `GET /api/v1/subscribers`, `GET /api/v1/subscribers/{imsi}`
- `GET /api/v1/profile`
- `GET /api/v1/health`
- `GET /api/v1/diagnostics/connectivity`

The gateway does not expose crack, SIM programming, subscriber mutation/upload, capture-file or other capture/upload routes. Those remain available only through the explicitly enabled direct full API on `:8081`. Console `POST`/`DELETE` calls additionally require same-origin validation and `X-LTE-UI: 1`. The gateway never injects a server-side token; forwarded requests still pass through the original Bearer-token, audit and request-ID middleware.

`GET /ui-config.json` is always available on the console listener with `no-store`. It contains exactly five non-sensitive fields: `version`, `api_exposed`, `api_port`, `ui_port` and `auth_required`; it contains no token, SIM secret, internal configuration or log data.

## 3. Browser authentication

A nonempty YAML `api_token` enables authentication; a nonempty `LTE_API_TOKEN` overrides YAML at startup. Compose's empty `LTE_API_TOKEN` does not erase a file token. Clear both sources to disable authentication. Token precedence is:

1. Nonempty `LTE_API_TOKEN` / nonempty environment value
2. Selected YAML's nonempty `api_token` / selected YAML value
3. Empty means anonymous

The browser accepts the token in the console dialog, keeps it only in current-page memory and adds `Authorization: Bearer TOKEN` to same-origin API requests; a refresh requires re-entry. Never put a token in a URL, `ui-config.json`, image build argument or Git. In anonymous mode, anyone who can reach the console can invoke permitted cell start/stop operations. Enable a strong token outside a single-user network even with Host validation.

## 4. Host, DNS and TLS

`ui_allowed_hosts` is a YAML list. Each entry is a hostname only, without scheme or port:

```yaml
ui_allowed_hosts:
  - lte-console.example.internal
```

An empty list accepts literal IP addresses or localhost by default. Add every custom DNS name explicitly when accessing the console by name. Host behavior of the independent legacy/full API is unchanged. The Host allowlist reduces DNS-rebinding risk but does not replace a token or network access control; do not expose an anonymous console directly to an untrusted network.

Origin validation is strict: the current implementation derives `http`/`https` from direct TLS on the request and does not trust `X-Forwarded-Proto`. With an ordinary TLS-terminating reverse proxy, the browser sends an `https` Origin while the Go backend sees HTTP, so state-changing requests return 403. Validate Origin end to end before deploying a TLS proxy; this release does not use forwarded-protocol headers as a bypass. The UI and gateway must remain same-origin and the proxy must not broaden gateway routes.

## 5. Compose start and stop

Default bridge (console port only):

```bash
COMPOSE=deploy/docker/docker-compose.bridge.yml
docker compose -p "$PROJECT" -f "$COMPOSE" config --quiet
docker compose -p "$PROJECT" -f "$COMPOSE" up -d --no-build --force-recreate
curl -fsS http://127.0.0.1:${LTE_UI_PORT:-18081}/ui-config.json
docker compose -p "$PROJECT" -f "$COMPOSE" stop
```

Bridge dual-port test (include both files in this order):

```bash
COMPOSE_BASE=deploy/docker/docker-compose.bridge.yml
COMPOSE_TEST=deploy/docker/docker-compose.test.yml
test "${LTE_UI_PORT:-18081}" != "${LTE_API_PORT:-8081}"
docker compose -p "$PROJECT" -f "$COMPOSE_BASE" -f "$COMPOSE_TEST" config --quiet
docker compose -p "$PROJECT" -f "$COMPOSE_BASE" -f "$COMPOSE_TEST" up -d --no-build --force-recreate
curl -fsS http://127.0.0.1:${LTE_UI_PORT:-18081}/ui-config.json
BASE=http://127.0.0.1:${LTE_API_PORT:-8081} bash scripts/smoke.sh
docker compose -p "$PROJECT" -f "$COMPOSE_BASE" -f "$COMPOSE_TEST" stop
```

When authentication is enabled, add the Bearer header to curl and pass the same private `LTE_API_TOKEN` to smoke. Container creation starts only the Go management service and **does not automatically start the LTE cell**; an operator must explicitly confirm any cell start in the console.

### Management boot without hardware probes

The normal `/entrypoint.sh` retains full LTE behavior: FPGA selection, `/data` seeding, `pcscd` startup and UHD/bladeRF probes. When SDR/USB is shared with another container, a private override can execute only the Go binary:

```yaml
services:
  lte-system:
    entrypoint: ["/usr/local/bin/lte-system"]
```

Use this override only with a **confirmed, already seeded deployment that keeps mounting the same actual `lte-data` volume**. It skips static `sib.conf`/`rb.conf` refresh, first-run `wordlist.list` seeding, FPGA selection, PC/SC and startup radio probes; do not use it with a new empty volume. Resolve the actual volume from the existing container and inspect expected `/data/conf`, subscriber, profile and log state read-only first. Use the normal base entrypoint for initial seeding or full LTE/SIM behavior. Direct Go startup still does not start a cell automatically.

---
## Stop the cell versus stop the system

- The console's Stop Cell action stops the manager's cell and child processes, leaving Web/API available.
- To stop the whole system, stop the LTE container after verifying its name/ID, allowing 210 seconds for graceful shutdown. Web/API then go offline; the container, image and data volume remain.

```bash
# Server only; verify that this is the LTE container, not GSM.
docker inspect -f '{{.Name}} {{.Id}} {{.Config.Image}} {{.State.Status}}' ltesystem
docker stop --timeout 210 ltesystem
docker inspect -f '{{.State.Status}} exit={{.State.ExitCode}}' ltesystem
ss -ltn '( sport = :18081 or sport = :8081 )'
```

Adapt checks for custom names/ports. Do not substitute `down`, `--remove-orphans` or `down -v` on a shared Compose project: these may affect GSM or data volumes. Stopping neither publishes an image/Release nor automatically restores service. Before a separately requested restart, verify the original configuration and data mounts.

The 2026-09-09 test instance is now stopped; see the [acceptance/shutdown record](WEB_UI_RELEASE_2026-09-09.md).

---
**Navigation:** [README](../README.md) · [DEPLOY](DEPLOY.md) · [Docker](../deploy/docker/README.md) · [API](API.md) · [Releasing](RELEASING.md)
