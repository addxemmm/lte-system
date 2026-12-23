[English](CONFIGURATION.md) | [简体中文](CONFIGURATION.zh-CN.md)

# Configuration reference — lte-system 2.1

Single reference for environment variables, private YAML, Compose overlays,
ports and storage paths. Procedures and rollback steps are in
[DEPLOY.md](DEPLOY.md) and [WEB_UI.md](WEB_UI.md).

## 1. Precedence

```text
built-in defaults
  └─ YAML (configs/app.yaml or LTE_CONFIG)
      └─ non-empty environment overrides (LTE_*)
          └─ request fields (POST /api/v1/cell) for that cell start
```

- YAML `api_token`: trimmed; empty allows anonymous access. A non-empty
  `LTE_API_TOKEN` overrides YAML. An empty or whitespace-only environment value
  does **not** erase a YAML token. Clear both sources to disable authentication.
- For cell start parameters, request fields override the saved profile, which
  overrides server defaults. `{}` simply reuses the saved profile.
- Configuration is loaded only at API startup; changes require a service/container
  restart.

### YAML discovery

Explicit `LTE_CONFIG` selects one file. Otherwise the search order is:

1. `/app/configs/app.yaml` (baked into the Docker image)
2. `configs/app.yaml` (repository checkout)
3. `/data/app.yaml` (optional volume file)

A selected or discovered file that is missing/unreadable/invalid fails startup.
If no configuration file is found and no non-empty environment token exists,
startup also fails — anonymous mode requires an existing valid file with an empty
`api_token`. Adding `/data/app.yaml` does not override the baked-in first match.

## 2. Environment variables

### Deployment / Compose variables

| Variable | Default | Meaning |
|---|---|---|
| `LTE_UI_PORT` | `18081` | Host port mapped to container Web `18081` (bridge base) |
| `LTE_API_PORT` | `8081` | Host port for direct API in `docker-compose.test.yml`; must differ from `LTE_UI_PORT` |
| `LTE_EXPOSE_API` | `false` | Strict `true`/`false`; binds the direct full API listener and allows publishing; other nonempty values fail startup |
| `LTE_API_TOKEN` | empty | Non-empty value overrides YAML `api_token`; empty does not clear file token |
| `LTE_IMAGE` | `ltesystem-dep:2.1` | Image reference composed/deployed; explicit override for built or verified Hub images |
| `LTE_VERSION` | `2.1` | Compose build arg `OCI_VERSION`; must match `VERSION` |
| `LTE_REVISION` | `unknown` | Compose build arg `OCI_REVISION`; commit revision |
| `LTE_BRIDGE_SUBNET` | `172.30.8.0/24` | Dedicated bridge subnet; must not overlap UE pool `172.16.0.0/24`, LAN, VPN or other bridges |
| `LTE_CONFIG` | `/app/configs/app.yaml` | Container path to private YAML; can be bind-mounted read-only |

### Runtime overrides inside the container

Set these to override the effective YAML values; empty values leave YAML/defaults
unchanged (except `LTE_EXPOSE_API`, whose non-empty value must be `true`/`false`).

| Variable | YAML key | Meaning |
|---|---|---|
| `LTE_API_TOKEN` | `api_token` | Non-empty static bearer token |
| `LTE_UI_LISTEN` | `ui_listen_addr` | Web console listen address, default `0.0.0.0:18081` in bridge |
| `LTE_LISTEN` | `listen_addr` | Direct API listen address, default `0.0.0.0:8081` when exposed |
| `LTE_EXPOSE_API` | `expose_api` | Whether the direct API socket is created; equal UI/API ports are rejected when true |
| `LTE_DATA_DIR` | `data_dir` | Persistent state root (default `/data`) |
| `LTE_SRSEPC_BIN` | `srsepc_bin` | Path/name of `srsepc` |
| `LTE_SRSENB_BIN` | `srsenb_bin` | Path/name of `srsenb` |
| `LTE_PYSIM_DIR` | `pysim_dir` | Directory containing pySim tools |
| `LTE_UI_PORT`, `LTE_API_PORT`, `LTE_IMAGE`, `LTE_VERSION`, `LTE_REVISION` | — | Compose interpolation only; not read by the Go server |

### Compose-injected environment

From `deploy/docker/docker-compose.bridge.yml` / `docker-compose.yml`:
`LTE_CONFIG`, `LTE_UI_LISTEN`, `LTE_EXPOSE_API`, `LTE_LISTEN`, `LTE_API_TOKEN`,
`UHD_FPGA` (`compat` by default), `UHD_IMAGES_DIR` (`/usr/share/uhd/images`).
`docker-compose.test.yml` only changes `LTE_EXPOSE_API` to `true` and publishes
`${LTE_API_PORT}:8081`.

## 3. YAML reference

Template: [`configs/app.yaml.example`](../configs/app.yaml.example). Keep the
real `configs/app.yaml` private and out of Git; mount it read-only when needed.

| Key | Default | Purpose |
|---|---|---|
| `ui_listen_addr` | `:18081` | Web console listen address (`LTE_UI_LISTEN` overrides) |
| `ui_allowed_hosts` | `[]` | Extra DNS hostnames accepted for the console, hostname only (no scheme/port). Empty also accepts literal IP addresses and `localhost` |
| `expose_api` | `false` | Bind the direct full API listener (`LTE_EXPOSE_API` overrides) |
| `listen_addr` | `:8081` | Direct API listen address (`LTE_LISTEN` overrides) |
| `api_token` | `""` | Static bearer token; empty allows anonymous access; restart required on change |
| `data_dir` | `/data` | Persistent root (`LTE_DATA_DIR` overrides) |
| `conf_dir` | empty → `<data_dir>/conf` | Rendered config and subscriber CSV directory |
| `log_dir` | empty → `<data_dir>/log` | Logs, captures and UE snapshot directory |
| `srsepc_bin`, `srsenb_bin` | `srsepc`, `srsenb` | srsRAN executables |
| `tcpdump_bin`, `tshark_bin`, `hashcat_bin` | `tcpdump`, `tshark`, `hashcat` | Capture/diagnostic/audit tools |
| `pysim_dir` | `/opt/pysim` | pySim scripts directory |
| `default_sdr` | `auto` | Default SDR selection (`uhd`, `bladerf`, `zmq`, `auto`) |
| `default_device_args` | `auto` | Default device arguments; `auto` + detected B210 injects VM-USB stable UHD arguments |
| `default_tx_gain`, `default_rx_gain` | `80`, `40` | Default RF gains |
| `default_n_prb` | `25` | Default resource blocks (5 MHz VM-USB safe; 50/100 on bare metal after validation) |
| `default_dns` | `8.8.8.8` | Default UE PCO DNS when a start omits `dns` |
| `default_full_net_name`, `default_short_net_name` | `srsRAN`, `srsRAN` | Default operator display names (NITZ) |
| `sim_defaults` | see below | Defaults used by `POST /api/v1/simcards` when fields are omitted |
| `pcap_lte_data`, `pcap_enb`, `pcap_s1ap`, `pcap_epc` | `lte_data.pcap`, `srsLTE_enb.pcap`, `srsLTE_enb_s1ap.pcap`, `srsLTE_epc.pcap` | Capture filenames under `log_dir` |
| `epc_log_name`, `enb_log_name` | `srsLTE_epc.log`, `srsLTE_enb.log` | Native log filenames under `log_dir` |
| `max_upload_bytes` | `8388608` (8 MiB) | Upload bound for multipart uploads |

`sim_defaults` fields: `ki`, `opc`, `op`, `op_type`, `auth`, `amf`, `acc`, `adm`,
`spn`, `iccid`, `card`, `qci`. They mirror the legacy test-SIM defaults so old
clients keep working; never put production credentials in the example.

## 4. Cell start fields

`POST /api/v1/cell` accepts `{}` (reuse saved profile) or any subset of the
following fields to override saved/server defaults. See [API.md](API.md) for
exact validation and responses.

| Field | Default | Meaning |
|---|---|---|
| `band` | from profile / required initially | LTE band |
| `apn` | profile / server default | Single configured APN; UE matching is case-insensitive, explicitly wrong APN is rejected unless restricted policy |
| `mcc`, `mnc` | profile | PLMN identity |
| `network` | `auto` | `auto` resolves namespace IPv4 default uplink, or an explicit interface such as `eth0`; report uses `resolved_network` |
| `dns` | `default_dns` | UE-reachable IPv4 resolver handed via PCO |
| `ue_subnet` | `172.16.0.0/24` | RFC1918 `/24` UE pool; `.1` is SGi |
| `ue_access` | `isolated` | `isolated` blocks UE-to-UE; `allow` permits it; not a full firewall |
| `apn_mismatch_policy` | `strict` | `strict` rejects explicit wrong APN; `restricted` allows a restricted bearer with bidirectional SPGW drops; persisted in profile |
| `sdr` | `default_sdr` | `uhd`, `bladerf`, `zmq`, `auto` |
| `device_args` | `auto` | Passed through to `enb.conf`; explicit values win |
| `tx_gain`, `rx_gain` | `default_tx_gain`, `default_rx_gain` | RF gains |
| `n_prb` | `default_n_prb` | Resource blocks |
| `full_net_name`, `short_net_name` | profile / defaults | NITZ display names |

## 5. Ports, Compose files and exposure

| Mode | Command | Host publishing |
|---|---|---|
| Bridge default | `docker compose -f deploy/docker/docker-compose.bridge.yml up -d` | `${LTE_UI_PORT:-18081}:18081` only |
| Bridge test | base + `docker-compose.test.yml` | UI `${LTE_UI_PORT:-18081}:18081`, API `${LTE_API_PORT:-8081}:8081` |
| Host default | `docker compose -f deploy/docker/docker-compose.yml up -d` | Host namespace, UI `LTE_UI_LISTEN` (default `0.0.0.0:18081`), no `ports` |
| Host test | host base + non-empty `LTE_EXPOSE_API=true` | UI `LTE_UI_LISTEN`, API `LTE_LISTEN` (default `0.0.0.0:8081`) |

- Never combine the bridge base and host base files. `docker-compose.test.yml`
  applies only to the bridge base and sets `LTE_EXPOSE_API=true`.
- Header `EXPOSE 18081` is image metadata; actual reachability requires listener
  binding plus Compose `ports`. Published Hub `2.1` image retains legacy baked
  `8080` UI default; align `LTE_UI_LISTEN` and host mapping to 18081 if using it.
- The console's same-origin gateway forwards only management reads plus
  `GET/POST/DELETE /api/v1/cell`; direct API exposes all operations.

## 6. Storage layout

| Path | Notes |
|---|---|
| `/data/last_start.json` | Last successful cell profile; reused by `{}` |
| `/data/conf/user_db.csv` | Subscriber DB; seeded from `configs/user_db.csv.example` if missing; contains authentication keys |
| `/data/conf/epc_run.conf`, `enb_run.conf`, `rr.conf` | Rendered when starting a cell |
| `/data/conf/sib.conf`, `rb.conf` | Copied from bundled configs if missing (static; not overwritten on start) |
| `/data/log/srsLTE_epc.log`, `srsLTE_enb.log` | Native logs |
| `/data/log/lte_data.pcap`, `srsLTE_enb.pcap`, `srsLTE_enb_s1ap.pcap`, `srsLTE_epc.pcap` | Optional captures (tcpdump/tshark) |
| `/data/log/ue-sessions.json` | Atomic EPC snapshot for `/ues` (not source-archived or committed) |
| `/data/wordlist.list` | Audit dictionary, seeded from wordlist example |
| `/data/app.yaml` | Optional private YAML, only chosen if earlier discovery paths are absent |

The actual Docker volume name depends on the Compose project (logical
`lte-data`). Before backup/upgrade resolve it from the running container with
`docker inspect`; never use `down -v`.

## 7. Auth and network protections

- Non-empty token requires `Authorization: Bearer TOKEN` on every route; only
  one header is accepted; query/cookie/body tokens are ignored; scheme is
  case-insensitive, token value is case-sensitive. Missing/wrong/duplicate
  authorization returns `401/40101` with `WWW-Authenticate: Bearer`.
- The browser keeps the token only in memory and clears it on refresh.
- `ui_allowed_hosts` restricts console Host names (literal IPs/localhost accepted
  by default). Origin checks require matching scheme and Host and do not trust
  `X-Forwarded-Proto`; an ordinary TLS-terminating proxy may need explicit
  validation. Anonymous mode remains anonymous for every reachable client.

## 8. Related references

- [DEPLOY.md](DEPLOY.md) — build, volume backup, upgrade, rollback, hardware probes.
- [WEB_UI.md](WEB_UI.md) — console gateway, ports, token, Host/Origin/TLS.
- [API.md](API.md) — static token details, requests and error codes.
- [USAGE.md](USAGE.md) — operator workflows.
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — common failures.
