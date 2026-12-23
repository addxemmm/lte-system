[English](README.md) | [简体中文](README.zh-CN.md)

# lte-system 2.1 (Go + srsRAN_4G)

![CI](https://github.com/addxemmm/lte-system/actions/workflows/ci.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-green)
![Go](https://img.shields.io/badge/go-1.22-blue)
![srsRAN](https://img.shields.io/badge/srsRAN_4G-release_23_11-orange)

Stateless, database-free LTE self-hosted base-station toolkit: one Go binary
embeds a bilingual Web console and a versioned `/api/v1` HTTP API while
orchestrating `srsepc` / `srsenb` (srsRAN_4G), `tcpdump`, `tshark`, `hashcat`
and optional ACR1281U SIM programming inside one container. No Node or nginx
runtime is required.

> **Use restriction:** Use only owned test SIMs and terminals, on
> frequencies you are licensed or authorized to use, with verified physical
> shielding when required. Do not connect to or test public/third-party networks.

> **Version and default ports:** Current source is **2.1**:
> Web console and same-origin management gateway on **18081**; the independent
> full API on **8081** is disabled and unpublished unless explicitly enabled
> (`LTE_EXPOSE_API=true`, plus `docker-compose.test.yml` in bridge mode). The
> already-published Docker Hub `2.1` image retains its old baked-in UI default
> `8080`; run it with explicit `LTE_UI_LISTEN=0.0.0.0:18081` and mapping
> `18081:18081` as described in [DEPLOY](docs/DEPLOY.md). Container creation or
> image replacement never starts the LTE cell.

**Languages:** Active documentation is available in English and Chinese; dated
historical records, archived legacy docs and legal notice/license files retain
their original format. See [docs/README.md](docs/README.md) for the complete
index; first-time users should read [docs/QUICKSTART.md](docs/QUICKSTART.md),
[Quick start](#quick-start) and [docs/USAGE.md](docs/USAGE.md).

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Web console](#web-console)
- [API overview](#api-overview)
- [SIM and subscribers](#sim-and-subscribers)
- [Data and persistence](#data-and-persistence)
- [SDR hardware](#sdr-hardware)
- [Diagnostics, capture and audit](#diagnostics-capture-and-audit)
- [Operations and verification](#operations-and-verification)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Contributing and license](#contributing-and-license)

## Features

- **One embedded console and API.** Six bilingual console pages (overview, cell
  control, UE devices, subscribers, network diagnostics, settings/help) ship
  inside the same `/usr/local/bin/lte-system` binary via `go:embed`. There is
  no Node/npm/nginx stage.
- **Standard `/api/v1` only.** Correct HTTP status codes, uniform
  `{"code","message","data","request_id"}` envelopes, OpenAPI 3.0 and Postman
  collections; legacy root routes and singleton `/api/v1/ue` are removed.
- **Optional static bearer token.** A non-empty YAML `api_token` (or
  `LTE_API_TOKEN` override) requires `Authorization: Bearer TOKEN` on every
  route; empty allows anonymous access. The console gateway keeps tokens
  memory-only and permits only management reads plus cell start/stop.
- **Multi-UE session snapshots.** `GET /api/v1/ues` exposes atomically published
  EPC snapshots with schema 1/2 compatibility, per-IMSI lookup, APN policy and
  stale/missing/invalid state distinction — never log-line splicing.
- **Subscribers and flexible SIM programming.** Stop-only subscriber CRUD and
  CSV replacement preserve native SQN; with an ACR1281U writer, `/simcards`
  writes IMSI/Ki/OPc/auth/AMF/ACC/ADM/SPN/QCI/ICCID per `sim_profiles.yaml`;
  without a reader the endpoint returns `503` and attach is unaffected.
- **APN policy and network plan.** Configurable APN mismatch policy
  (`strict` default, opt-in `restricted`), UE subnet `/24`, UE-to-UE
  `isolated`/`allow`, uplink `network: "auto"` or explicit container interface,
  and scoped forwarding/NAT/MSS rules managed per lifecycle.
- **Read-only connectivity diagnostics.** `diagnostics/connectivity` aggregates
  registration, PDN, CHAP, user-plane and DNS evidence without stopping the
  cell, sending probes or exposing credentials; a single diagnostic slot returns
  `429/42901` when busy.
- **Bounded capture and audit tools.** Optional packet capture, capture download
  endpoints, wordlist upload and PAP/CHAP audit jobs with explicit preconditions
  and closed failure semantics; per-IMSI credential binding is not claimed.

## Architecture

```text
Browser (embedded console)            Postman / API client
        │ console + same-origin        │ direct full API 8081 (opt-in)
        │ /api/v1 gateway on :18081    │
        ▼                               ▼
┌────────────────────── container ltesystem ──────────────────────┐
│ /usr/local/bin/lte-system (Go + go:embed console)               │
│   auth / request-id / audit → handlers → Manager (lifecycle)    │
│                                              │                  │
│      srsepc (EPC) · srsenb (eNB) · tcpdump · tshark · hashcat   │
│      pySim + ACR1281U (optional writer)                         │
│      /data volume: conf/, log/, last_start.json, user_db.csv    │
└──────────────────────────────┬──────────────────────────────────┘
                               ▼
          USB3 USRP B210 (stock/compat FPGA) or bladeRF
```

The project code is Go (MIT); the image bundles srsRAN_4G `release_23_11` and
other native components under their own terms. See
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md),
[deploy/docker/README.md](deploy/docker/README.md) and
[NOTICE.md](NOTICE.md) / [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Requirements

| Component | Requirement |
|---|---|
| Server | Ubuntu 22.04 x86_64 SDR host; development machines only edit/test/sync |
| Docker | Docker Engine + Compose v2; **Compose >= 2.36.0** for bridge fixed `interface_name` |
| SDR | USRP B210 (genuine `stock` or BlackSDR-compatible `compat` FPGA) or supported bladeRF; USB3 and adequate power |
| Antenna | 700–2700 MHz wideband antenna(s) on TX/RX and RX2; see [docs/SDR.md](docs/SDR.md) |
| SIM | Own test SIMs whose Ki/OPc/IMSI match `user_db.csv`; optional ACR1281U PC/SC reader for `/simcards` |
| Data volume | Persistent volume mounted at `/data` (logical `lte-data`; resolve actual name before backup) |
| Ports | Host `LTE_UI_PORT` (default `18081`) free; for dual-port tests also `LTE_API_PORT` (default `8081`) free and different |
| Development | Go 1.22+ (`go.mod`), Python 3 for script tests, Node only for JS tests |

## Quick start

All Docker, SDR and RF commands run on the SDR server. Development machines
edit, run Go/Python tests and manage Git. `HOST` is the server address; never
commit real tokens, IMSIs, keys or host-specific data.

### 1. Deploy the default bridge (Web only)

```bash
cd ~/lte-system
sudo docker compose -f deploy/docker/docker-compose.bridge.yml up -d --build
curl --fail http://127.0.0.1:18081/ui-config.json; echo
```

The bridge Compose fixes the container uplink as `eth0`, publishes only Web
`18081`, uses `restart: "no"`, `/dev/bus/usb`, `privileged`, a persistent
`/data` volume and `UHD_FPGA=compat` (BlackSDR-compatible board; switch to
`stock` for a genuine B210). It seeds static configs and starts only the
management service; no cell or RF is started.

For a token-protected deployment, create a private `configs/app.yaml` from
[`configs/app.yaml.example`](configs/app.yaml.example) and set `api_token`, or
pass a non-empty `LTE_API_TOKEN` in the environment. A non-empty environment
value overrides YAML; an empty environment value does **not** erase a file
token. Restart the service after any change. To disable authentication, clear
both sources. Full details: [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

### 2. Open the console and inspect

Open `http://HOST:18081` (anonymous mode connects automatically; enter the token
when required). The console's same-origin `/api/v1` gateway permits only
management reads and cell start/stop; use the optional direct API `8081` for
SIM, subscriber mutations, capture and audit.

For direct full-API or Postman testing, add the test override; the UI and API
host ports must differ:

```bash
sudo docker compose \
  -f deploy/docker/docker-compose.bridge.yml \
  -f deploy/docker/docker-compose.test.yml up -d --build
BASE=http://127.0.0.1:8081 bash scripts/smoke.sh
```

`docker-compose.test.yml` sets `LTE_EXPOSE_API=true` and publishes
`${LTE_API_PORT:-8081}:8081`. Never combine the bridge base and host base
(`docker-compose.yml`) files. Dual-port tests must list both the bridge base and
the test override, and `LTE_UI_PORT` and `LTE_API_PORT` must differ.

### 3. Start a cell

The saved-profile form (`{}`) reuses a previously verified profile. On a fresh
volume, send a complete initial configuration (replace placeholders, validate
band, APN, MCC/MNC and DNS reachability first):

```bash
BASE=http://127.0.0.1:8081
# Reuse saved profile:
curl -fsS -X POST "$BASE/api/v1/cell" -H 'Content-Type: application/json' -d '{}'
# First installation example only:
curl -fsS -X POST "$BASE/api/v1/cell" -H 'Content-Type: application/json' \
  -d '{"band":"7","apn":"srsapn","mcc":"001","mnc":"01","network":"auto",
       "dns":"192.168.100.1","full_net_name":"MyLTE","short_net_name":"MyLTE"}'
```

- `network: "auto"` resolves the container namespace's default IPv4 uplink;
  `resolved_network` reports the interface actually used. Under bridge it is
  `eth0`.
- `dns` must be reachable from the UE path; do not hand Docker's loopback
  resolver to the handset.
- Starting may take about 6–10 seconds and requires a stopped cell. `409`
  means running/transitioning, `422` invalid fields, `503` missing SDR/dependency.
- Container creation never starts the cell.

### 4. Handset setup and verification

1. Use one distinct IMSI per SIM matching credential rows in `user_db.csv`.
2. Select the configured test network. On Android, the APN **Name** is a local
   label; the **APN** field must match the server APN. An explicitly wrong APN
   is rejected (or gets a restricted bearer only in opt-in `restricted` mode);
   an omitted APN uses the default.
3. Disable Wi-Fi, enable cellular data, toggle airplane mode to establish a new
   default bearer.
4. Check `GET /api/v1/ues` and `GET /api/v1/diagnostics/connectivity`; open
   websites by domain on two attached handsets for multi-UE validation.

See [docs/QUICKSTART.md](docs/QUICKSTART.md) and [docs/USAGE.md](docs/USAGE.md) for
the complete flow.

### 5. Stop

```bash
curl --fail -X DELETE http://127.0.0.1:8081/api/v1/cell
```

Stopping the cell stops its processes and management-owned network rules while
the console/API stays available. Stopping the whole system is a separate
container action (`docker stop --timeout 210 ltesystem` after verifying the
container identity); see [docs/WEB_UI.md](docs/WEB_UI.md).

## Configuration

| Setting | Default | Meaning |
|---|---|---|
| `LTE_UI_PORT` | `18081` | Host port for the console (bridge Compose) |
| `LTE_API_PORT` | `8081` | Host port for the direct API only with test override |
| `LTE_EXPOSE_API` | `false` | Strict boolean; enables and binds the direct full API listener |
| `LTE_API_TOKEN` | empty | Non-empty overrides YAML `api_token`; empty does not clear it |
| `LTE_IMAGE` | `ltesystem-dep:2.1` | Image reference for Compose/build |
| `LTE_UI_LISTEN` / `LTE_LISTEN` | `0.0.0.0:18081` / `0.0.0.0:8081` | In-container listen addresses (host mode overrides) |
| `LTE_UI_PORT` = `LTE_API_PORT` | rejected in tests | Both host ports must differ |
| `LTE_BRIDGE_SUBNET` | `172.30.8.0/24` | Bridge subnet; must not overlap UE pool `172.16.0.0/24`, LAN or VPN |
| `UHD_FPGA` | `compat` | FPGA image selection (`compat` BlackSDR clone, `stock` genuine B210) |
| `LTE_CONFIG` | `/app/configs/app.yaml` | Private YAML path, selected via read-only bind mount |

YAML settings (`configs/app.yaml.example`) include listener addresses,
`ui_allowed_hosts`, `expose_api`, `api_token`, `data_dir`/`conf_dir`/`log_dir`,
native tool paths, `default_sdr`, `default_device_args`, `default_tx_gain` (80),
`default_rx_gain` (40), `default_n_prb` (25), `default_dns`, network display
names, `sim_defaults`, pcap/log names and `max_upload_bytes` (8 MiB).
Complete table with precedence and examples: [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

## Web console

The console at `http://HOST:18081` has six pages:

| Page | Purpose |
|---|---|
| Overview | Cell state, current UE sessions, network plan, topology and service readiness |
| Cell control | Start with saved `{}`, saved-profile form, or explicit parameters; stop cell; view readiness |
| UE devices | Current session table, address/APN/policy per IMSI (snapshot freshness validated) |
| Subscribers | Read-only provisioned subscriber list and current registration state |
| Network diagnostics | Manually trigger the bounded read-only connectivity diagnostic |
| Settings & help | Version, auth/session dialog, theme, language and help |

The UI never starts a cell automatically; actions require explicit confirmation.
Console tokens live in page memory only and disappear on reload. The same-origin
gateway permits only `GET` management reads plus `POST/DELETE /api/v1/cell`;
crack, SIM, upload, subscriber mutation and capture routes return `404` there.
Console mutations also require `X-LTE-UI: 1` and same-origin checks.

## API overview

Base URL for the direct API: `http://HOST:8081/api/v1` (only when exposed).
`GET /ui-config.json` is the console's public five-field metadata (`version`,
`api_exposed`, `api_port`, `ui_port`, `auth_required`).

| Group | Endpoints |
|---|---|
| Cell & network | `GET /cell`, `POST /cell`, `DELETE /cell`, `GET /network` |
| UE sessions | `GET /ues`, `GET /ues/{imsi}` |
| Subscribers | `GET /subscribers`, `GET /subscribers/{imsi}`, `POST /subscribers`, `PATCH /subscribers/{imsi}`, `DELETE /subscribers/{imsi}`, `POST /config/subscribers` |
| Diagnostics | `GET /diagnostics/connectivity` |
| SIM & tools | `POST /simcards`, `POST /config/wordlist`, `GET /captures/{id}` |
| Audit | `POST /crack/jobs`, `GET /crack/result` |
| Meta | `GET /profile`, `GET /health` |

All routes are protected by the optional Bearer token. Mutations generally
require a stopped cell and return `409` while running; JSON bodies must be one
object; uploads are bounded (default 8 MiB). Error codes: `40001` bad JSON,
`40101` auth, `40401` not found, `40501` method, `40901` lifecycle conflict,
`41201` precondition/dictionary/capture/hardware, `41301` too large, `42201`
validation, `42202` capture decode, `42901` diagnostic busy, `50001` internal,
`50301` SDR/reader unavailable, `50302` tshark/dependency unavailable.
See [docs/API.md](docs/API.md), [OpenAPI](docs/api/openapi.yaml) and
[postman/README.md](postman/README.md) for complete fields, status codes and
examples.

## SIM and subscribers

- **No card reader:** skip `/api/v1/simcards` entirely. Seed or upload a
  `user_db.csv` matching the already-programmed test SIMs; `/simcards` returning
  `503` is expected, not a fault.
- **Subscriber record format:**
  `Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc` with a trailing empty
  line. `Auth` is `mil`/`xor`; `IP_alloc` uses `dynamic`. Never commit real keys.
  Row format: see `configs/user_db.csv.example`; keep the trailing empty line.
- **With a card reader:** stop the cell, call `POST /api/v1/simcards` with
  required `imsi` and optional `ki/op/opc/op_type/auth/amf/acc/adm/spn/sqn/qci/card/mcc/mnc/iccid/mnc3`.
  New rows append to `user_db.csv`; existing SQN values are preserved. Card
  types and ICCID constraints live in `configs/sim_profiles.yaml`; `testsim`
  Ki is factory-set and must match the CSV.
- **Subscriber mutations:** use `/api/v1/subscribers` (stopped-only). CSV
  replacement via `/config/subscribers` validates every row and preserves the
  latest SQN for existing IMSIs; it is intended for credential rotation, never
  for rolling back EPC state.

See [docs/SIM.md](docs/SIM.md) and [configs/README.md](configs/README.md).

## Data and persistence

| Path under `/data` | Contents |
|---|---|
| `last_start.json` | Last successful start profile (reused by `{}`) |
| `conf/user_db.csv` | Subscriber database, seeded from example if absent; contains secrets |
| `conf/epc_run.conf`, `conf/enb_run.conf`, `conf/rr.conf` | Rendered per start; `sib.conf`/`rb.conf` seeded from image when absent |
| `conf/sib.conf`, `conf/rb.conf`, `conf/sim_profiles.yaml` | Static radio config and card profiles |
| `log/srsLTE_epc.log`, `log/srsLTE_enb.log` | Native EPC/eNB logs |
| `log/lte_data.pcap`, `log/srsLTE_enb.pcap`, `log/srsLTE_enb_s1ap.pcap`, `log/srsLTE_epc.pcap` | Optional captures (configurable) |
| `log/ue-sessions.json` | Atomic current UE snapshot (not a database) |
| `wordlist.list` | Optional dictionary for audit jobs |

The project has no management database; all durable state is files under the
persistent `/data` volume. Resolve the real Docker volume from the existing
container before backup or upgrade; never assume the logical name and never use
`docker compose down -v`. See [docs/DEPLOY.md](docs/DEPLOY.md).

## SDR hardware

| Hardware | Notes |
|---|---|
| USRP B210 genuine | Use `UHD_FPGA=stock`; UHD 4.x firmware/fpga in `firmware/uhd/ettus-B210-stock/` |
| BlackSDR B210mini clone | Default `UHD_FPGA=compat`; vendor firmware in `firmware/uhd/blacksdr-B210mini-clone/` |
| bladeRF | `sdr: "bladerf"` or `auto` detection; place the model-matching `hosted*.rbf` in `firmware/bladerf/` |
| Antenna | 700–2700 MHz wideband antenna on TX/RX and RX2; 1–3 m test distance |
| Defaults | `n_prb=25` (5 MHz) on VM USB; `tx_gain=80`, `rx_gain=40` |

`POST /api/v1/cell` accepts `sdr` (`uhd|bladerf|zmq|auto`), `device_args`
(`auto` + detected B210 injects VM-USB stabilising parameters), `tx_gain`,
`rx_gain`, `n_prb` and `network`. Details and common HF/USB errors:
[docs/SDR.md](docs/SDR.md), [firmware/README.md](firmware/README.md).

## Diagnostics, capture and audit

- **Connectivity diagnostics** (`GET /api/v1/diagnostics/connectivity`): read-only
  aggregate evidence for registration, PDN, CHAP observability, user-plane/DNS
  samples and network configuration. It does not stop the cell, start captures
  or send probes; a missing CHAP observation does not imply LTE attach failure.
  One diagnostic runs at a time; parallel requests return `429/42901`.
- **Capture integrity:** live S1AP/SGi captures may end with an incomplete
  record; diagnostics read a bounded private complete-record prefix and report
  `incomplete`, bad format/DLT or empty capture instead of claiming "no CHAP".
- **Capture download:** `GET /api/v1/captures/{id}` for `lte-data`, `s1ap`,
  `enb`, `epc` (only when the file exists; only via the direct API).
- **Audit tools:** `POST /api/v1/crack/jobs` with an empty body runs the legacy
  capture-wide audit (`ownership_verified=false`); explicit
  `{"imsi":"...","confirm_ownership":true}` returns `412` because reliable per-UE
  credential binding is unavailable. `GET /api/v1/crack/result` follows the
  same boundary. `POST /api/v1/config/wordlist` replaces the dictionary
  atomically for the next job.
- **Restricted APN policy:** `apn_mismatch_policy=restricted` admits a
  restricted default bearer for valid explicit mismatches after SIM/AKA checks
  and drops user-plane traffic bidirectionally; `strict` remains the default.
  Validate real handset behaviour separately before claiming Internet success.

Details: [docs/API.md](docs/API.md), [NETWORK_DIAGNOSTICS](docs/NETWORK_DIAGNOSTICS_2026-09-07.md),
[CAPTURE_INTEGRITY](docs/CAPTURE_INTEGRITY_2026-09-07.md),
[APN_RESTRICTED_ACCESS](docs/APN_RESTRICTED_ACCESS_2026-09-07.md),
[MULTI_UE](docs/MULTI_UE_2026-09-07.md).

## Operations and verification

Development-machine checks:

```bash
go test ./...
go vet ./...
python -m unittest discover -s scripts/tests -v
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/lte-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

Read-only server smoke (never starts a cell):

```bash
BASE=http://127.0.0.1:8081 bash scripts/smoke.sh
```

Operational rules: one cell per container; stop the cell before subscriber/SIM
changes or diagnostics mutations; preserve the actual data volume and avoid
global `iptables`/Docker pruning; `restart: "no"` means manual start after
reboot. Deployment, backup, upgrade and rollback steps are in
[docs/DEPLOY.md](docs/DEPLOY.md); verification evidence in
[docs/releases/2.1-automation-acceptance.md](docs/releases/2.1-automation-acceptance.md)
and [docs/WEB_UI_RELEASE_2026-09-09.md](docs/WEB_UI_RELEASE_2026-09-09.md).

## Troubleshooting

| Symptom | First check |
|---|---|
| `8081` connection refused | Direct API is opt-in; set `LTE_EXPOSE_API=true` and publish 8081 (bridge: add `docker-compose.test.yml`) |
| Console `8080` mismatch | Current source uses 18081; old published image retains baked 8080 metadata; align `LTE_UI_LISTEN` and host mapping |
| `401` | Provide the effective token (`api_token` or non-empty `LTE_API_TOKEN`) |
| `409` on mutation | Stop the cell before subscriber/SIM/start changes |
| No network found by handset | Check `GET /cell`, band/channel support, `n_prb` 25, USB3/power, antenna placement |
| Phone attaches but IP only / no domains | Check APN, PCO DNS reachability, `/ues`, `/diagnostics/connectivity`; see DNS notes in DEPLOY |
| Duplicate IMSI devices | Each device needs a distinct IMSI; repeated IMSI replaces the session |
| `/simcards` returns `503` | No reader detected; skip SIM programming if using pre-written cards |
| Diagnostics `429` | Another diagnostic is running; wait and retry |
| Container won't auto-start | By design `restart: "no"`; start manually after verifying identity |

Full guide: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Documentation

| Document | Contents |
|---|---|
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Shortest path to attach a handset |
| [docs/USAGE.md](docs/USAGE.md) | Complete console/API operator manual |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Env, YAML, Compose overlays, paths |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, lifecycle, data flow, boundaries |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Symptom matrix, error codes, FAQ |
| [docs/DEPLOY.md](docs/DEPLOY.md) | Build/deploy, volume backup, upgrade, rollback |
| [docs/WEB_UI.md](docs/WEB_UI.md) | Console gateway, ports, token, Host/Origin/TLS |
| [docs/RULES.md](docs/RULES.md) | Lifecycle, persistence and multi-UE rules |
| [docs/API.md](docs/API.md) · [OpenAPI](docs/api/openapi.yaml) · [Postman](postman/README.md) | API contract and client usage |
| [docs/SIM.md](docs/SIM.md) · [configs/README.md](configs/README.md) | SIM programming, card profiles, CSV |
| [docs/SDR.md](docs/SDR.md) | B210/BlackSDR/bladeRF, antennas, RF errors |
| [docs/MIGRATION.md](docs/MIGRATION.md) | Historical architecture mapping and migrations |
| [docs/RELEASING.md](docs/RELEASING.md) · [CHANGELOG.md](CHANGELOG.md) | Automated releases and history |
| [deploy/docker/README.md](deploy/docker/README.md) · [scripts/README.md](scripts/README.md) | Docker internals and scripts |
| [AGENTS.md](AGENTS.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) | Development, contributing and security policies |
| [NOTICE.md](NOTICE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · [LICENSE](LICENSE) | Third-party terms and project license |

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md) for checks, API contract rules and PR
requirements, and [SECURITY.md](SECURITY.md) for the threat model and private
reporting. Before publishing any image, review third-party/firmware terms in
[NOTICE.md](NOTICE.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and
[deploy/docker/README.md](deploy/docker/README.md).

Project-owned code is MIT ([LICENSE](LICENSE)); the image bundles AGPL/GPL and
other native components with their own terms — do not label the entire image
"MIT".
