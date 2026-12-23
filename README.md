# lte-system 2.1（Go + srsRAN_4G）

![CI](https://github.com/addxemmm/lte-system/actions/workflows/ci.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-green)
![Go](https://img.shields.io/badge/go-1.22-blue)
![srsRAN](https://img.shields.io/badge/srsRAN_4G-release_23_11-orange)

Stateless, database-free LTE self-hosted base-station toolkit: one Go binary
embeds a bilingual Web console and a versioned `/api/v1` HTTP API while
orchestrating `srsepc` / `srsenb` (srsRAN_4G), `tcpdump`, `tshark`, `hashcat`
and optional ACR1281U SIM programming inside one container. No Node or nginx
runtime is required.

无状态、无数据库的 LTE 自建基站实验工具：一个 Go 二进制内嵌中英双语 Web 控制台与
版本化 `/api/v1` HTTP API，并编排容器内的 `srsepc` / `srsenb`（srsRAN_4G）、
`tcpdump`、`tshark`、`hashcat` 以及可选的 ACR1281U 写卡，无需 Node 或 nginx 运行时。

> **使用限制 / Use restriction:** Use only owned test SIMs and terminals, on
> frequencies you are licensed or authorized to use, with verified physical
> shielding when required. Do not connect to or test public/third-party networks.
> 仅限自有测试 SIM 与终端、已获许可或授权的频点；按要求确认物理屏蔽，不得接入或
> 测试公众或第三方网络。

> **版本与默认端口 / Version and default ports:** Current source is **2.1**:
> Web console and same-origin management gateway on **18081**; the independent
> full API on **8081** is disabled and unpublished unless explicitly enabled
> (`LTE_EXPOSE_API=true`, plus `docker-compose.test.yml` in bridge mode). The
> already-published Docker Hub `2.1` image retains its old baked-in UI default
> `8080`; run it with explicit `LTE_UI_LISTEN=0.0.0.0:18081` and mapping
> `18081:18081` as described in [DEPLOY](docs/DEPLOY.md). Container creation or
> image replacement never starts the LTE cell.
>
> 当前源码为 **2.1**：前端 18081，独立完整 API 8081 默认关闭且不发布，需显式
> 启用；已发布 Hub `2.1` 镜像保留旧默认 8080，使用时按部署文档显式对齐监听与映射。
> 构建或重建容器不会自动启动小区。

**English / 中文:** 文档为逐段中英双语。完整入口见
[docs/README.md](docs/README.md)；首次使用见 [docs/QUICKSTART.md](docs/QUICKSTART.md)、
[README 快速开始](#quick-start--快速开始) 与 [docs/USAGE.md](docs/USAGE.md)。

## Contents / 目录

- [Features / 功能](#features--功能)
- [Architecture / 架构](#architecture--架构)
- [Requirements / 环境要求](#requirements--环境要求)
- [Quick start / 快速开始](#quick-start--快速开始)
- [Configuration / 配置](#configuration--配置)
- [Web console / Web 控制台](#web-console--web-控制台)
- [API overview / API 概览](#api-overview--api-概览)
- [SIM and subscribers / SIM 与订户](#sim-and-subscribers--sim-与订户)
- [Data and persistence / 数据与持久化](#data-and-persistence--数据与持久化)
- [SDR hardware / 射频硬件](#sdr-hardware--射频硬件)
- [Diagnostics, capture and audit / 诊断、抓包与审计](#diagnostics-capture-and-audit--诊断抓包与审计)
- [Operations and verification / 运维与验收](#operations-and-verification--运维与验收)
- [Troubleshooting / 故障排查](#troubleshooting--故障排查)
- [Documentation / 文档索引](#documentation--文档索引)
- [Contributing and license / 参与与许可](#contributing-and-license--参与与许可)

## Features / 功能

- **One embedded console and API.** Six bilingual console pages (overview, cell
  control, UE devices, subscribers, network diagnostics, settings/help) ship
  inside the same `/usr/local/bin/lte-system` binary via `go:embed`.
  同一 Go 二进制内嵌六页中英控制台与 API，无 Node/npm/nginx 阶段。
- **Standard `/api/v1` only.** Correct HTTP status codes, uniform
  `{"code","message","data","request_id"}` envelopes, OpenAPI 3.0 and Postman
  collections; legacy root routes and singleton `/api/v1/ue` are removed.
  仅保留标准 `/api/v1`，旧根路径与单条 `/api/v1/ue` 已移除。
- **Optional static bearer token.** A non-empty YAML `api_token` (or
  `LTE_API_TOKEN` override) requires `Authorization: Bearer TOKEN` on every
  route; empty allows anonymous access. The console gateway keeps tokens
  memory-only and permits only management reads plus cell start/stop.
  可选固定 Bearer 鉴权；控制台同源网关只转发管理只读与小区启停，令牌仅存页面内存。
- **Multi-UE session snapshots.** `GET /api/v1/ues` exposes atomically published
  EPC snapshots with schema 1/2 compatibility, per-IMSI lookup, APN policy and
  stale/missing/invalid state distinction — never log-line splicing.
  多 UE 会话来自原子快照并区分缺失/过期/非法，不拼接日志。
- **Subscribers and flexible SIM programming.** Stop-only subscriber CRUD and
  CSV replacement preserve native SQN; with an ACR1281U writer, `/simcards`
  writes IMSI/Ki/OPc/auth/AMF/ACC/ADM/SPN/QCI/ICCID per `sim_profiles.yaml`;
  without a reader the endpoint returns `503` and attach is unaffected.
  订户管理与 CSV 替换仅在停站时可用并保留 SQN；写卡接口在读写卡器时自动可用。
- **APN policy and network plan.** Configurable APN mismatch policy
  (`strict` default, opt-in `restricted`), UE subnet `/24`, UE-to-UE
  `isolated`/`allow`, uplink `network: "auto"` or explicit container interface,
  and scoped forwarding/NAT/MSS rules managed per lifecycle.
  支持严格/受限 APN 策略、UE 网段与隔离策略，以及自动或指定上行接口。
- **Read-only connectivity diagnostics.** `diagnostics/connectivity` aggregates
  registration, PDN, CHAP, user-plane and DNS evidence without stopping the
  cell, sending probes or exposing credentials; a single diagnostic slot returns
  `429/42901` when busy.
  只读连通性诊断不停止小区、不发探测、不泄露凭据。
- **Bounded capture and audit tools.** Optional packet capture, capture download
  endpoints, wordlist upload and PAP/CHAP audit jobs with explicit preconditions
  and closed failure semantics; per-IMSI credential binding is not claimed.
  抓包、字典与认证审计有明确前置条件；按 IMSI 归属仍不声明支持。

## Architecture / 架构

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
详见架构文档、Docker 详解与第三方说明。

## Requirements / 环境要求

| Component / 组件 | Requirement / 要求 |
|---|---|
| Server / 服务器 | Ubuntu 22.04 x86_64 SDR host; development machines only edit/test/sync / Ubuntu 22.04 服务器；开发机只编辑、测试与同步 |
| Docker | Docker Engine + Compose v2; **Compose >= 2.36.0** for bridge fixed `interface_name` / bridge 需 Compose 2.36+ |
| SDR / 射频 | USRP B210 (genuine `stock` or BlackSDR-compatible `compat` FPGA) or supported bladeRF; USB3 and adequate power / B210 或 bladeRF、USB3 与供电 |
| Antenna / 天线 | 700–2700 MHz wideband antenna(s) on TX/RX and RX2; see [docs/SDR.md](docs/SDR.md) / 宽频天线接 TX/RX 与 RX2 |
| SIM / 卡 | Own test SIMs whose Ki/OPc/IMSI match `user_db.csv`; optional ACR1281U PC/SC reader for `/simcards` / 测试卡与可选写卡器 |
| Data volume / 数据卷 | Persistent volume mounted at `/data` (logical `lte-data`; resolve actual name before backup) / 持久卷挂载 `/data` |
| Ports / 端口 | Host `LTE_UI_PORT` (default `18081`) free; for dual-port tests also `LTE_API_PORT` (default `8081`) free and different / 端口空闲且互不相同 |
| Development / 开发 | Go 1.22+ (`go.mod`), Python 3 for script tests, Node only for JS tests / Go 1.22+ 与 Python 3 |

## Quick start / 快速开始

All Docker, SDR and RF commands run on the SDR server. Development machines
edit, run Go/Python tests and manage Git. `HOST` is the server address; never
commit real tokens, IMSIs, keys or host-specific data.
Docker、SDR 与射频命令仅在服务器运行；开发机仅编辑、测试与同步。

### 1. Deploy the default bridge (Web only) / 部署默认 bridge（仅 Web）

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
bridge 默认只发布 Web 18081、固定容器出口 `eth0`、使用持久卷、手动启停；创建容器
不会启动小区或发射射频。

For a token-protected deployment, create a private `configs/app.yaml` from
[`configs/app.yaml.example`](configs/app.yaml.example) and set `api_token`, or
pass a non-empty `LTE_API_TOKEN` in the environment. A non-empty environment
value overrides YAML; an empty environment value does **not** erase a file
token. Restart the service after any change. To disable authentication, clear
both sources. Full details: [docs/CONFIGURATION.md](docs/CONFIGURATION.md).
启用鉴权时在私有 YAML 填写 `api_token` 或设置非空 `LTE_API_TOKEN`；空环境变量
不会清除文件令牌，两个来源都清空才关闭鉴权。

### 2. Open the console and inspect / 打开控制台并检查

Open `http://HOST:18081` (anonymous mode connects automatically; enter the token
when required). The console's same-origin `/api/v1` gateway permits only
management reads and cell start/stop; use the optional direct API `8081` for
SIM, subscriber mutations, capture and audit.
打开 `http://HOST:18081`；需要令牌时在连接对话框输入。控制台网关只读管理与启停，
其余完整接口需显式开放 8081。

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
(`docker-compose.yml`) files. 双端口测试须同时列出 bridge 基础文件与 test
override，`LTE_UI_PORT` 与 `LTE_API_PORT` 不得相同；host 基础与 bridge 基础不可叠加。

### 3. Start a cell / 启动小区

The saved-profile form (`{}`) reuses a previously verified profile. On a fresh
volume, send a complete initial configuration (replace placeholders, validate
band, APN, MCC/MNC and DNS reachability first):

```bash
BASE=http://127.0.0.1:8081
# Reuse saved profile / 复用存档：
curl -fsS -X POST "$BASE/api/v1/cell" -H 'Content-Type: application/json' -d '{}'
# First installation example only / 仅首次安装示例：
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

### 4. Handset setup and verification / 手机设置与验证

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
the complete flow. 完整入网与多终端验证流程见快速开始与使用手册。

### 5. Stop / 停止

```bash
curl --fail -X DELETE http://127.0.0.1:8081/api/v1/cell
```

Stopping the cell stops its processes and management-owned network rules while
the console/API stays available. Stopping the whole system is a separate
container action (`docker stop --timeout 210 ltesystem` after verifying the
container identity); see [docs/WEB_UI.md](docs/WEB_UI.md).
停止小区不停止管理面；停止整个容器需另行确认容器身份并允许 210 秒优雅退出。

## Configuration / 配置

| Setting / 配置 | Default / 默认 | Meaning / 含义 |
|---|---|---|
| `LTE_UI_PORT` | `18081` | Host port for the console (bridge Compose) / Web 宿主端口 |
| `LTE_API_PORT` | `8081` | Host port for the direct API only with test override / 独立 API 宿主端口 |
| `LTE_EXPOSE_API` | `false` | Strict boolean; enables and binds the direct full API listener / 严格布尔开关 |
| `LTE_API_TOKEN` | empty | Non-empty overrides YAML `api_token`; empty does not clear it / 非空环境令牌覆盖 YAML |
| `LTE_IMAGE` | `ltesystem-dep:2.1` | Image reference for Compose/build / 镜像引用 |
| `LTE_UI_LISTEN` / `LTE_LISTEN` | `0.0.0.0:18081` / `0.0.0.0:8081` | In-container listen addresses (host mode overrides) / 容器内监听地址 |
| `LTE_UI_PORT` = `LTE_API_PORT` | rejected in tests | Both host ports must differ / 两端口须不同 |
| `LTE_BRIDGE_SUBNET` | `172.30.8.0/24` | Bridge subnet; must not overlap UE pool `172.16.0.0/24`, LAN or VPN / bridge 网段 |
| `UHD_FPGA` | `compat` | FPGA image selection (`compat` BlackSDR clone, `stock` genuine B210) / FPGA 选择 |
| `LTE_CONFIG` | `/app/configs/app.yaml` | Private YAML path, selected via read-only bind mount / 配置文件路径 |

YAML settings (`configs/app.yaml.example`) include listener addresses,
`ui_allowed_hosts`, `expose_api`, `api_token`, `data_dir`/`conf_dir`/`log_dir`,
native tool paths, `default_sdr`, `default_device_args`, `default_tx_gain` (80),
`default_rx_gain` (40), `default_n_prb` (25), `default_dns`, network display
names, `sim_defaults`, pcap/log names and `max_upload_bytes` (8 MiB).
Complete table with precedence and examples: [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

## Web console / Web 控制台

The console at `http://HOST:18081` has six pages / 控制台包含六页：

| Page / 页面 | Purpose / 用途 |
|---|---|
| Overview 概览 | Cell state, current UE sessions, network plan, topology and service readiness / 小区、UE、网络计划与拓扑 |
| Cell control 小区控制 | Start with saved `{}`, saved-profile form, or explicit parameters; stop cell; view readiness / 启动、停止与状态 |
| UE devices UE 设备 | Current session table, address/APN/policy per IMSI (snapshot freshness validated) / 当前 UE 会话 |
| Subscribers 授权订户 | Read-only provisioned subscriber list and current registration state / 只读订户清单 |
| Network diagnostics 网络诊断 | Manually trigger the bounded read-only connectivity diagnostic / 手动只读连通性诊断 |
| Settings & help 设置与帮助 | Version, auth/session dialog, theme, language and help / 版本、会话、主题、语言与帮助 |

The UI never starts a cell automatically; actions require explicit confirmation.
Console tokens live in page memory only and disappear on reload. The same-origin
gateway permits only `GET` management reads plus `POST/DELETE /api/v1/cell`;
crack, SIM, upload, subscriber mutation and capture routes return `404` there.
Console mutations also require `X-LTE-UI: 1` and same-origin checks.
前端不会自动启动小区；令牌仅驻留内存；控制台网关不代理写卡、抓包、破解或订户写接口。

## API overview / API 概览

Base URL for the direct API: `http://HOST:8081/api/v1` (only when exposed).
`GET /ui-config.json` is the console's public five-field metadata (`version`,
`api_exposed`, `api_port`, `ui_port`, `auth_required`).
直接 API 基地址为 `http://HOST:8081/api/v1`（显式启用后）；`/ui-config.json`
为五字段公开元数据。

| Group / 分组 | Endpoints / 接口 |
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
完整字段、状态码与示例见 [docs/API.md](docs/API.md)、
[OpenAPI](docs/api/openapi.yaml) 与 [postman/README.md](postman/README.md)。

## SIM and subscribers / SIM 与订户

- **No card reader:** skip `/api/v1/simcards` entirely. Seed or upload a
  `user_db.csv` matching the already-programmed test SIMs; `/simcards` returning
  `503` is expected, not a fault.
  无写卡器时跳过 `/api/v1/simcards`，直接使用已写好的测试卡；该接口返回 503 属正常。
- **Subscriber record format:**
  `Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc` with a trailing empty
  line. `Auth` is `mil`/`xor`; `IP_alloc` uses `dynamic`. Never commit real keys.
  行格式见 `configs/user_db.csv.example`；末尾保留空行。
- **With a card reader:** stop the cell, call `POST /api/v1/simcards` with
  required `imsi` and optional `ki/op/opc/op_type/auth/amf/acc/adm/spn/sqn/qci/card/mcc/mnc/iccid/mnc3`.
  New rows append to `user_db.csv`; existing SQN values are preserved. Card
  types and ICCID constraints live in `configs/sim_profiles.yaml`; `testsim`
  Ki is factory-set and must match the CSV.
  有写卡器时先停站，`imsi` 必填其余可选；新行自动追加并保留已有 SQN。
- **Subscriber mutations:** use `/api/v1/subscribers` (stopped-only). CSV
  replacement via `/config/subscribers` validates every row and preserves the
  latest SQN for existing IMSIs; it is intended for credential rotation, never
  for rolling back EPC state.
  订户增删改与批量 CSV 替换均仅在停站时允许，并保留既有 IMSI 的最新 SQN。

See [docs/SIM.md](docs/SIM.md) and [configs/README.md](configs/README.md).

## Data and persistence / 数据与持久化

| Path under `/data` / 路径 | Contents / 内容 |
|---|---|
| `last_start.json` | Last successful start profile (reused by `{}`) / 上次启动配置 |
| `conf/user_db.csv` | Subscriber database, seeded from example if absent; contains secrets / 订户库（含密钥） |
| `conf/epc_run.conf`, `conf/enb_run.conf`, `conf/rr.conf` | Rendered per start; `sib.conf`/`rb.conf` seeded from image when absent / 每次启动渲染 |
| `conf/sib.conf`, `conf/rb.conf`, `conf/sim_profiles.yaml` | Static radio config and card profiles / 静态配置与卡型 |
| `log/srsLTE_epc.log`, `log/srsLTE_enb.log` | Native EPC/eNB logs / 原生日志 |
| `log/lte_data.pcap`, `log/srsLTE_enb.pcap`, `log/srsLTE_enb_s1ap.pcap`, `log/srsLTE_epc.pcap` | Optional captures (configurable) / 可选抓包 |
| `log/ue-sessions.json` | Atomic current UE snapshot (not a database) / 当前 UE 原子快照 |
| `wordlist.list` | Optional dictionary for audit jobs / 审计字典 |

The project has no management database; all durable state is files under the
persistent `/data` volume. Resolve the real Docker volume from the existing
container before backup or upgrade; never assume the logical name and never use
`docker compose down -v`. See [docs/DEPLOY.md](docs/DEPLOY.md).
项目无管理数据库，状态均位于 `/data` 持久卷；备份升级前必须从现有容器解析真实卷名，
禁止 `down -v`。

## SDR hardware / 射频硬件

| Hardware / 硬件 | Notes / 说明 |
|---|---|
| USRP B210 genuine | Use `UHD_FPGA=stock`; UHD 4.x firmware/fpga in `firmware/uhd/ettus-B210-stock/` / 正版 B210 使用 stock 镜像 |
| BlackSDR B210mini clone | Default `UHD_FPGA=compat`; vendor firmware in `firmware/uhd/blacksdr-B210mini-clone/` / 兼容板使用 compat 镜像 |
| bladeRF | `sdr: "bladerf"` or `auto` detection; place the model-matching `hosted*.rbf` in `firmware/bladerf/` / 按型号放置 rbf |
| Antenna | 700–2700 MHz wideband antenna on TX/RX and RX2; 1–3 m test distance / 宽频天线与测试距离 |
| Defaults | `n_prb=25` (5 MHz) on VM USB; `tx_gain=80`, `rx_gain=40` / VM 默认 25 PRB |

`POST /api/v1/cell` accepts `sdr` (`uhd|bladerf|zmq|auto`), `device_args`
(`auto` + detected B210 injects VM-USB stabilising parameters), `tx_gain`,
`rx_gain`, `n_prb` and `network`. Details and common HF/USB errors:
[docs/SDR.md](docs/SDR.md), [firmware/README.md](firmware/README.md).

## Diagnostics, capture and audit / 诊断、抓包与审计

- **Connectivity diagnostics** (`GET /api/v1/diagnostics/connectivity`): read-only
  aggregate evidence for registration, PDN, CHAP observability, user-plane/DNS
  samples and network configuration. It does not stop the cell, start captures
  or send probes; a missing CHAP observation does not imply LTE attach failure.
  One diagnostic runs at a time; parallel requests return `429/42901`.
  只读聚合诊断，不停止小区或发探测；并发返回 429。
- **Capture integrity:** live S1AP/SGi captures may end with an incomplete
  record; diagnostics read a bounded private complete-record prefix and report
  `incomplete`, bad format/DLT or empty capture instead of claiming "no CHAP".
  活跃抓包可能存在不完整尾记录，诊断只读取有界完整前缀并显式标注不完整。
- **Capture download:** `GET /api/v1/captures/{id}` for `lte-data`, `s1ap`,
  `enb`, `epc` (only when the file exists; only via the direct API).
- **Audit tools:** `POST /api/v1/crack/jobs` with an empty body runs the legacy
  capture-wide audit (`ownership_verified=false`); explicit
  `{"imsi":"...","confirm_ownership":true}` returns `412` because reliable per-UE
  credential binding is unavailable. `GET /api/v1/crack/result` follows the
  same boundary. `POST /api/v1/config/wordlist` replaces the dictionary
  atomically for the next job.
  显式 IMSI 审计因缺少可靠逐 UE 凭据绑定返回 412；空 body 为既有整包流程。
- **Restricted APN policy:** `apn_mismatch_policy=restricted` admits a
  restricted default bearer for valid explicit mismatches after SIM/AKA checks
  and drops user-plane traffic bidirectionally; `strict` remains the default.
  Validate real handset behaviour separately before claiming Internet success.
  受限 APN 策略需显式启用，且不把注册或承载活跃当作可上网证明。

Details: [docs/API.md](docs/API.md), [NETWORK_DIAGNOSTICS](docs/NETWORK_DIAGNOSTICS_2026-09-07.md),
[CAPTURE_INTEGRITY](docs/CAPTURE_INTEGRITY_2026-09-07.md),
[APN_RESTRICTED_ACCESS](docs/APN_RESTRICTED_ACCESS_2026-09-07.md),
[MULTI_UE](docs/MULTI_UE_2026-09-07.md).

## Operations and verification / 运维与验收

Development-machine checks / 开发机检查：

```bash
go test ./...
go vet ./...
python -m unittest discover -s scripts/tests -v
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/lte-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

Read-only server smoke (never starts a cell) / 服务器只读冒烟：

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

## Troubleshooting / 故障排查

| Symptom / 现象 | First check / 先检查 |
|---|---|
| `8081` connection refused | Direct API is opt-in; set `LTE_EXPOSE_API=true` and publish 8081 (bridge: add `docker-compose.test.yml`) / 显式启用后端 |
| Console `8080` mismatch | Current source uses 18081; old published image retains baked 8080 metadata; align `LTE_UI_LISTEN` and host mapping / 对齐监听与端口 |
| `401` | Provide the effective token (`api_token` or non-empty `LTE_API_TOKEN`) / 核对令牌来源与优先级 |
| `409` on mutation | Stop the cell before subscriber/SIM/start changes / 先停站 |
| No network found by handset | Check `GET /cell`, band/channel support, `n_prb` 25, USB3/power, antenna placement / 检查射频参数与硬件 |
| Phone attaches but IP only / no domains | Check APN, PCO DNS reachability, `/ues`, `/diagnostics/connectivity`; see DNS notes in DEPLOY / 核对 APN、DNS 与诊断 |
| Duplicate IMSI devices | Each device needs a distinct IMSI; repeated IMSI replaces the session / 每台设备使用独立 IMSI |
| `/simcards` returns `503` | No reader detected; skip SIM programming if using pre-written cards / 无写卡器时属正常 |
| Diagnostics `429` | Another diagnostic is running; wait and retry / 诊断槽忙 |
| Container won't auto-start | By design `restart: "no"`; start manually after verifying identity / 手动启动容器 |

Full guide: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Documentation / 文档索引

| Document / 文档 | Contents / 内容 |
|---|---|
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Shortest path to attach a handset / 最短入网流程 |
| [docs/USAGE.md](docs/USAGE.md) | Complete console/API operator manual / 完整使用说明 |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Env, YAML, Compose overlays, paths / 配置总表 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, lifecycle, data flow, boundaries / 架构说明 |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Symptom matrix, error codes, FAQ / 排障与常见问题 |
| [docs/DEPLOY.md](docs/DEPLOY.md) | Build/deploy, volume backup, upgrade, rollback / 部署与回滚 |
| [docs/WEB_UI.md](docs/WEB_UI.md) | Console gateway, ports, token, Host/Origin/TLS / 控制台与端口契约 |
| [docs/RULES.md](docs/RULES.md) | Lifecycle, persistence and multi-UE rules / 使用规则 |
| [docs/API.md](docs/API.md) · [OpenAPI](docs/api/openapi.yaml) · [Postman](postman/README.md) | API contract and client usage / 接口契约 |
| [docs/SIM.md](docs/SIM.md) · [configs/README.md](configs/README.md) | SIM programming, card profiles, CSV / 写卡与订户库 |
| [docs/SDR.md](docs/SDR.md) | B210/BlackSDR/bladeRF, antennas, RF errors / 射频硬件 |
| [docs/MIGRATION.md](docs/MIGRATION.md) | Historical architecture mapping and migrations / 架构迁移 |
| [docs/RELEASING.md](docs/RELEASING.md) · [CHANGELOG.md](CHANGELOG.md) | Automated releases and history / 发布与变更 |
| [deploy/docker/README.md](deploy/docker/README.md) · [scripts/README.md](scripts/README.md) | Docker internals and scripts / Docker 与脚本说明 |
| [AGENTS.md](AGENTS.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) | Development, contributing and security policies / 开发与安全政策 |
| [NOTICE.md](NOTICE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · [LICENSE](LICENSE) | Third-party terms and project license / 第三方说明与许可 |

## Contributing and license / 参与与许可

See [CONTRIBUTING.md](CONTRIBUTING.md) for checks, API contract rules and PR
requirements, and [SECURITY.md](SECURITY.md) for the threat model and private
reporting. Before publishing any image, review third-party/firmware terms in
[NOTICE.md](NOTICE.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and
[deploy/docker/README.md](deploy/docker/README.md).
贡献流程与检查见贡献指南，威胁模型见安全政策；发布前须核对第三方与固件条款。

Project-owned code is MIT ([LICENSE](LICENSE)); the image bundles AGPL/GPL and
other native components with their own terms — do not label the entire image
"MIT". 项目自有代码为 MIT；镜像包含各自许可的原生组件，不得将整镜像标为 MIT。
