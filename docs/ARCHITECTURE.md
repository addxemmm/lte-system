[English](ARCHITECTURE.md) | [简体中文](ARCHITECTURE.zh-CN.md)

# Architecture — lte-system 2.1

This page explains the runtime topology, Go packages, cell lifecycle, data
ownership and trust boundaries. Exact API fields live in [API.md](API.md);
deployment details live in [DEPLOY.md](DEPLOY.md) and
[deploy/docker/README.md](../deploy/docker/README.md).

## 1. Container topology

```text
Browser (embedded console)           Postman / API client
        │ :18081 pages + same-origin │ direct full API :8081 (opt-in)
        │ limited gateway            │
        └──────────────┬─────────────┘
                       ▼
┌──────────────────── container ltesystem ──────────────────────┐
│ /usr/local/bin/lte-system (Go, go:embed internal/webui/static)│
│   auth → request-id/audit → API handlers → LTE Manager        │
│   ├─ srsenb (eNB) + srsepc (EPC)                              │
│   ├─ tcpdump → SGi capture (lte_data.pcap)                    │
│   ├─ tshark / hashcat on demand (diagnostics/audit)           │
│   └─ pySim + ACR1281U via pcscd (optional SIM writer)         │
│   /data volume (conf, log, last_start.json, wordlist)         │
│   /dev/bus/usb → B210 (stock/compat FPGA) or bladeRF         │
└────────────────────────────────────────────────────────────────┘
```

The project-owned management plane, console and tooling orchestration are Go;
`srsepc`/`srsenb` (srsRAN_4G), UHD, firmware, pySim and system packages retain
their upstream implementations and licenses.

## 2. Go packages

| Package | Responsibility |
|---|---|
| `cmd/server` | Entry point, config loading, listener binding, signal handling |
| `internal/config` | YAML + env loading, listener validation, data paths, sim defaults |
| `internal/api` | `/api/v1` routing, auth, audit, request ID, handlers, subscribers, diagnostics, UE endpoints |
| `internal/webui` | Embedded console, `/ui-config.json`, same-origin management gateway, Host/Origin checks |
| `internal/lte` | Manager lifecycle, conf rendering, band/EARFCN mapping, APN policy, UE network plan, diagnostics |
| `internal/subscriber` | `user_db.csv` parsing/validation, atomic writes, shared mutation lock |
| `internal/sim` | Reader detection (USB/PCSC/pySim) and flexible SIM programming |
| `internal/crack` | CHAP/PAP audit jobs, capture snapshots and integrity metadata |
| `internal/parser` | EPC/UE/session/user-plane log and capture parsing |
| `internal/sdr` | UHD/bladeRF/ZMQ detection and device selection |
| `internal/sysop` | Process-group management without shell injection |
| `internal/deploy` | Compose/deployment contract checks |

## 3. Listeners and gateway

- `ui_listen_addr` (default `:18081`) always starts the console. Static assets
  are embedded in the binary; no Node/npm/nginx runtime exists.
- `listen_addr` (default `:8081`) binds only when `expose_api: true`
  (`LTE_EXPOSE_API=true`). Equal UI/API ports are rejected only in that mode.
- The console's same-origin `/api/v1` is a **restricted gateway**: it forwards
  only management reads (`cell`, `network`, `ues`, `ues/{imsi}`, `subscribers`,
  `subscribers/{imsi}`, `profile`, `health`, `diagnostics/connectivity`) and
  `GET/POST/DELETE /api/v1/cell`. Gateway mutations require same-origin and
  `X-LTE-UI: 1`; forwarded requests still pass the original Bearer gate, audit
  and request-ID middleware. The gateway never injects a token and does not
  proxy SIM, capture, upload, crack or subscriber-write routes.
- `GET /ui-config.json` is public and contains exactly `version`,
  `api_exposed`, `api_port`, `ui_port`, `auth_required` with `no-store`.
- All standard responses share `{"code","message","data","request_id"}` and an
  `X-Request-ID` header. No CORS is enabled; cross-origin browser requests are
  rejected.

## 4. Cell lifecycle

1. Startup/entrypoint: the container entrypoint selects UHD FPGA (`stock` /
   `compat`), seeds or refreshes `/data`, starts `pcscd`, probes UHD/bladeRF,
   then executes the Go binary. Container creation never starts a cell.
2. Management start: `POST /api/v1/cell` validates parameters, resolves profile
   inheritance (`request > saved profile > defaults`), requires the cell stopped,
   builds the UE network plan, renders `/data/conf/epc_run.conf`,
   `enb_run.conf` and `rr.conf`, then launches native processes and the
   `tcpdump` SGi capture under the Manager's process tracking.
3. Running: `srsenb`/`srsepc` publish `/data/log/ue-sessions.json` atomically
   each second (run ID, PID, schema, timestamps, unique sessions). The Go
   consumer validates metadata and freshness before serving `GET /ues`.
4. Stop: `DELETE /api/v1/cell` is idempotent, stops only children and rules
   created by this Manager, and waits with bounded grace. Foreign same-name
   processes block a new start but are never adopted or killed. Container stop
   allows 210 s (`stop_grace_period: 210s`).
5. Persistence: subscriber mutations, bulk CSV replacement and SIM programming
   require a stopped cell and are serialized with start; existing SQNs are
   preserved on writes.

## 5. Network and data path

- EPC and eNB run in the same container. SGi lives in the container network
  namespace; the Manager owns scoped IPv4 forwarding, NAT, return and MSS rules
  during the cell lifecycle and removes only its own rules on stop.
- `network: "auto"` resolves the current namespace's main-table default IPv4
  route and records `resolved_network` separately; explicit interface names
  remain supported but are namespace-specific. The default bridge Compose fixes
  container uplink to `eth0` (Compose >= 2.36.0).
- `ue_subnet` is a canonical RFC1918 `/24` (default `172.16.0.0/24`); `.1` is
  SGi and `.2`–`.254` are UE addresses. `ue_access=isolated` blocks UE-to-UE
  forwarding; `allow` permits it. Both retain uplink NAT/return/MSS rules. This
  is not a complete firewall against host/EPC-local services.
- Container DNS and UE PCO DNS are separate; `dns` must be reachable from the
  UE path. `default_dns` is the fallback when a start omits it.

## 6. Subscribers, SIM and telemetry

- Authoritative persistent subscriber state is `/data/conf/user_db.csv`
  (`Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc`) with an in-process
  mutex coordinating first seed, API replacement, subscriber CRUD and SIM
  append. External EPC SQN write-backs are not coordinated by that mutex, so
  the cell must be stopped for changes.
- `POST /simcards` uses an ACR1281U reader through `pcscd` and pinned pySim
  (2023-07-09 plus project `cards.py`); missing reader returns `503`, missing
  card `412`.
- EPC schemas 1/2 carry registration, bearer and APN access policy. The Go
  consumer rejects missing/invalid/null fields and contradictory policy values,
  and never exposes credential material in subscriber responses.
- Read-only diagnostics (`internal/lte/diagnostic.go`, `internal/parser`) read
  bounded prefixes of existing captures; they never stop the cell or start
  captures. One diagnostic runs at a time (`429` when busy).

## 7. Audit and capture integrity

- Captures (`lte_data.pcap`, `srsLTE_enb.pcap`, `srsLTE_enb_s1ap.pcap`,
  `srsLTE_epc.pcap`) live under `/data/log/`; active files may end with an
  incomplete record. Diagnostics inspect a bounded private immutable prefix and
  report `incomplete`, bad format/DLT or empty capture instead of implying
  absence.
- `/api/v1/crack/jobs` supports legacy capture-wide audit (empty body,
  `ownership_verified=false`) and a fail-closed explicit IMSI form that returns
  `412` because reliable per-UE credential binding is unavailable. No route
  claims per-IMSI ownership.
- CHAP/PAP evidence is independent of LTE attach/AKA and does not decide
  restricted APN user-plane authorization.

## 8. Deployment and trust boundaries

| Boundary | Reality |
|---|---|
| Host ports | Only console `18081` by default; direct API `8081` only when explicitly enabled and published |
| Auth | Optional shared bearer token; empty token means anonymous access to all routes |
| Transport | HTTP; tokens and data are unencrypted on the wire. Use trusted LAN or SSH tunnel/TLS proxy |
| Browser origin | Host/Origin checks reduce CSRF/DNS-rebinding risk but are not authentication; forwarded-protocol headers are not trusted |
| Container | `privileged: true` and `/dev/bus/usb` are required for existing UHD/TUN/NAT/reader behavior; do not share with untrusted workloads |
| RF | Build/test on dev; RF operations only on the authorized SDR host with owned test devices and shields |
| Data | `user_db.csv`, captures and logs contain sensitive material; restrict permissions and never publish |

See [../SECURITY.md](../SECURITY.md), [WEB_UI.md](WEB_UI.md) and
[DEPLOY.md](DEPLOY.md).

## 9. Build and supply chain

- `deploy/docker/Dockerfile` is the canonical three-stage build: pinned srsRAN
  core with local patches (`third_party/srsran`) and CPU CTests, Go + embedded
  console, runtime image. `Dockerfile.web-upgrade` is only for a confirmed
  identical 2.1 core. `deploy/docker/entrypoint.sh`, `select-uhd-fpga.sh` and
  firmware directories complete the runtime story.
- The project adds no management database; the only persistent artifacts are
  files under `/data`. Release automation, digests and evidence rules are in
  [RELEASING.md](RELEASING.md); third-party obligations are in
  [../NOTICE.md](../NOTICE.md) and [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).
