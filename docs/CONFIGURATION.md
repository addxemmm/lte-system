# Configuration reference / 配置参考 — lte-system 2.1

Single reference for environment variables, private YAML, Compose overlays,
ports and storage paths. Procedures and rollback steps are in
[DEPLOY.md](DEPLOY.md) and [WEB_UI.md](WEB_UI.md).
本页集中说明环境变量、私有 YAML、Compose overlay、端口与存储路径；部署与回滚流程见
[DEPLOY.md](DEPLOY.md) 与 [WEB_UI.md](WEB_UI.md)。

## 1. Precedence / 优先级

```text
built-in defaults
  └─ YAML (configs/app.yaml or LTE_CONFIG)
      └─ non-empty environment overrides (LTE_*)
          └─ request fields (POST /api/v1/cell) for that cell start
```

- YAML `api_token`: trimmed; empty allows anonymous access. A non-empty
  `LTE_API_TOKEN` overrides YAML. An empty or whitespace-only environment value
  does **not** erase a YAML token. Clear both sources to disable authentication.
  `api_token` 留空开放匿名访问；非空 `LTE_API_TOKEN` 覆盖 YAML；空环境值不会
  清除文件令牌，两个来源都清空才关闭鉴权。
- For cell start parameters, request fields override the saved profile, which
  overrides server defaults. `{}` simply reuses the saved profile.
  小区参数优先级：请求字段 > 保存的 profile > 服务端默认值。
- Configuration is loaded only at API startup; changes require a service/container
  restart. 配置只在启动时加载，修改后必须重启。

### YAML discovery / 配置文件查找

Explicit `LTE_CONFIG` selects one file. Otherwise the search order is:

1. `/app/configs/app.yaml` (baked into the Docker image)
2. `configs/app.yaml` (repository checkout)
3. `/data/app.yaml` (optional volume file)

A selected or discovered file that is missing/unreadable/invalid fails startup.
If no configuration file is found and no non-empty environment token exists,
startup also fails — anonymous mode requires an existing valid file with an empty
`api_token`. Adding `/data/app.yaml` does not override the baked-in first match.
指定或发现的配置不可用会启动失败；无文件且无环境令牌时也启动失败（开放模式需要
有效配置文件）；`/data/app.yaml` 不会覆盖镜像内置的第一项。

## 2. Environment variables / 环境变量

### Deployment / Compose variables / 部署变量

| Variable / 变量 | Default / 默认 | Meaning / 含义 |
|---|---|---|
| `LTE_UI_PORT` | `18081` | Host port mapped to container Web `18081` (bridge base) / Web 宿主端口 |
| `LTE_API_PORT` | `8081` | Host port for direct API in `docker-compose.test.yml`; must differ from `LTE_UI_PORT` / 独立 API 宿主端口 |
| `LTE_EXPOSE_API` | `false` | Strict `true`/`false`; binds the direct full API listener and allows publishing; other nonempty values fail startup / 严格布尔开关 |
| `LTE_API_TOKEN` | empty | Non-empty value overrides YAML `api_token`; empty does not clear file token / 环境令牌覆盖 |
| `LTE_IMAGE` | `ltesystem-dep:2.1` | Image reference composed/deployed; explicit override for built or verified Hub images / 镜像引用 |
| `LTE_VERSION` | `2.1` | Compose build arg `OCI_VERSION`; must match `VERSION` / OCI 版本 |
| `LTE_REVISION` | `unknown` | Compose build arg `OCI_REVISION`; commit revision / OCI revision |
| `LTE_BRIDGE_SUBNET` | `172.30.8.0/24` | Dedicated bridge subnet; must not overlap UE pool `172.16.0.0/24`, LAN, VPN or other bridges / bridge 网段 |
| `LTE_CONFIG` | `/app/configs/app.yaml` | Container path to private YAML; can be bind-mounted read-only / YAML 路径 |

### Runtime overrides inside the container / 容器运行时覆盖

Set these to override the effective YAML values; empty values leave YAML/defaults
unchanged (except `LTE_EXPOSE_API`, whose non-empty value must be `true`/`false`).

| Variable / 变量 | YAML key / 对应键 | Meaning / 含义 |
|---|---|---|
| `LTE_API_TOKEN` | `api_token` | Non-empty static bearer token / 固定 Bearer 令牌 |
| `LTE_UI_LISTEN` | `ui_listen_addr` | Web console listen address, default `0.0.0.0:18081` in bridge / 控制台监听地址 |
| `LTE_LISTEN` | `listen_addr` | Direct API listen address, default `0.0.0.0:8081` when exposed / 完整 API 监听地址 |
| `LTE_EXPOSE_API` | `expose_api` | Whether the direct API socket is created; equal UI/API ports are rejected when true / 是否启用独立 API |
| `LTE_DATA_DIR` | `data_dir` | Persistent state root (default `/data`) / 数据根目录 |
| `LTE_SRSEPC_BIN` | `srsepc_bin` | Path/name of `srsepc` / EPC 程序 |
| `LTE_SRSENB_BIN` | `srsenb_bin` | Path/name of `srsenb` / eNB 程序 |
| `LTE_PYSIM_DIR` | `pysim_dir` | Directory containing pySim tools / pySim 目录 |
| `LTE_UI_PORT`, `LTE_API_PORT`, `LTE_IMAGE`, `LTE_VERSION`, `LTE_REVISION` | — | Compose interpolation only; not read by the Go server / 仅 Compose 使用 |

### Compose-injected environment / Compose 注入变量

From `deploy/docker/docker-compose.bridge.yml` / `docker-compose.yml`:
`LTE_CONFIG`, `LTE_UI_LISTEN`, `LTE_EXPOSE_API`, `LTE_LISTEN`, `LTE_API_TOKEN`,
`UHD_FPGA` (`compat` by default), `UHD_IMAGES_DIR` (`/usr/share/uhd/images`).
`docker-compose.test.yml` only changes `LTE_EXPOSE_API` to `true` and publishes
`${LTE_API_PORT}:8081`.

## 3. YAML reference / YAML 配置项

Template: [`configs/app.yaml.example`](../configs/app.yaml.example). Keep the
real `configs/app.yaml` private and out of Git; mount it read-only when needed.
示例见 `configs/app.yaml.example`；真实配置不得提交，可通过只读 bind mount 挂载。

| Key / 键 | Default / 默认 | Purpose / 用途 |
|---|---|---|
| `ui_listen_addr` | `:18081` | Web console listen address (`LTE_UI_LISTEN` overrides) / 控制台监听 |
| `ui_allowed_hosts` | `[]` | Extra DNS hostnames accepted for the console, hostname only (no scheme/port). Empty also accepts literal IP addresses and `localhost` / 允许的额外控制台主机名 |
| `expose_api` | `false` | Bind the direct full API listener (`LTE_EXPOSE_API` overrides) / 是否启用独立 API |
| `listen_addr` | `:8081` | Direct API listen address (`LTE_LISTEN` overrides) / 完整 API 监听 |
| `api_token` | `""` | Static bearer token; empty allows anonymous access; restart required on change / 固定令牌 |
| `data_dir` | `/data` | Persistent root (`LTE_DATA_DIR` overrides) / 数据目录 |
| `conf_dir` | empty → `<data_dir>/conf` | Rendered config and subscriber CSV directory / 配置与订户目录 |
| `log_dir` | empty → `<data_dir>/log` | Logs, captures and UE snapshot directory / 日志与抓包目录 |
| `srsepc_bin`, `srsenb_bin` | `srsepc`, `srsenb` | srsRAN executables / srsRAN 程序 |
| `tcpdump_bin`, `tshark_bin`, `hashcat_bin` | `tcpdump`, `tshark`, `hashcat` | Capture/diagnostic/audit tools / 抓包、解码与审计工具 |
| `pysim_dir` | `/opt/pysim` | pySim scripts directory / pySim 目录 |
| `default_sdr` | `auto` | Default SDR selection (`uhd`, `bladerf`, `zmq`, `auto`) / 默认 SDR |
| `default_device_args` | `auto` | Default device arguments; `auto` + detected B210 injects VM-USB stable UHD arguments / 默认设备参数 |
| `default_tx_gain`, `default_rx_gain` | `80`, `40` | Default RF gains / 默认增益 |
| `default_n_prb` | `25` | Default resource blocks (5 MHz VM-USB safe; 50/100 on bare metal after validation) / 默认 PRB |
| `default_dns` | `8.8.8.8` | Default UE PCO DNS when a start omits `dns` / 默认手机 DNS |
| `default_full_net_name`, `default_short_net_name` | `srsRAN`, `srsRAN` | Default operator display names (NITZ) / 默认识别名 |
| `sim_defaults` | see below / 见下 | Defaults used by `POST /api/v1/simcards` when fields are omitted / 写卡默认值 |
| `pcap_lte_data`, `pcap_enb`, `pcap_s1ap`, `pcap_epc` | `lte_data.pcap`, `srsLTE_enb.pcap`, `srsLTE_enb_s1ap.pcap`, `srsLTE_epc.pcap` | Capture filenames under `log_dir` / 抓包文件名 |
| `epc_log_name`, `enb_log_name` | `srsLTE_epc.log`, `srsLTE_enb.log` | Native log filenames under `log_dir` / 原生日志文件名 |
| `max_upload_bytes` | `8388608` (8 MiB) | Upload bound for multipart uploads / 上传上限 |

`sim_defaults` fields: `ki`, `opc`, `op`, `op_type`, `auth`, `amf`, `acc`, `adm`,
`spn`, `iccid`, `card`, `qci`. They mirror the legacy test-SIM defaults so old
clients keep working; never put production credentials in the example.
写卡默认值与旧版兼容；不得把生产凭据写入示例。

## 4. Cell start fields / 小区启动字段

`POST /api/v1/cell` accepts `{}` (reuse saved profile) or any subset of the
following fields to override saved/server defaults. See [API.md](API.md) for
exact validation and responses. 可发送 `{}` 或部分/完整字段覆盖存档默认值。

| Field / 字段 | Default / 默认 | Meaning / 含义 |
|---|---|---|
| `band` | from profile / required initially | LTE band / 频段 |
| `apn` | profile / server default | Single configured APN; UE matching is case-insensitive, explicitly wrong APN is rejected unless restricted policy / 配置 APN |
| `mcc`, `mnc` | profile | PLMN identity / 网络 PLMN |
| `network` | `auto` | `auto` resolves namespace IPv4 default uplink, or an explicit interface such as `eth0`; report uses `resolved_network` / 上行接口策略 |
| `dns` | `default_dns` | UE-reachable IPv4 resolver handed via PCO / 手机可达 DNS |
| `ue_subnet` | `172.16.0.0/24` | RFC1918 `/24` UE pool; `.1` is SGi / UE 私网 |
| `ue_access` | `isolated` | `isolated` blocks UE-to-UE; `allow` permits it; not a full firewall / UE 间策略 |
| `apn_mismatch_policy` | `strict` | `strict` rejects explicit wrong APN; `restricted` allows a restricted bearer with bidirectional SPGW drops; persisted in profile / APN 不匹配策略 |
| `sdr` | `default_sdr` | `uhd`, `bladerf`, `zmq`, `auto` / SDR 类型 |
| `device_args` | `auto` | Passed through to `enb.conf`; explicit values win / 设备参数 |
| `tx_gain`, `rx_gain` | `default_tx_gain`, `default_rx_gain` | RF gains / 增益 |
| `n_prb` | `default_n_prb` | Resource blocks / PRB |
| `full_net_name`, `short_net_name` | profile / defaults | NITZ display names / 网络显示名 |

## 5. Ports, Compose files and exposure / 端口与编排

| Mode / 模式 | Command / 命令 | Host publishing / 宿主发布 |
|---|---|---|
| Bridge default / bridge 默认 | `docker compose -f deploy/docker/docker-compose.bridge.yml up -d` | `${LTE_UI_PORT:-18081}:18081` only / 仅 Web |
| Bridge test / bridge 测试 | base + `docker-compose.test.yml` | UI `${LTE_UI_PORT:-18081}:18081`, API `${LTE_API_PORT:-8081}:8081` |
| Host default / host 默认 | `docker compose -f deploy/docker/docker-compose.yml up -d` | Host namespace, UI `LTE_UI_LISTEN` (default `0.0.0.0:18081`), no `ports` / host 网络无端口映射 |
| Host test / host 测试 | host base + non-empty `LTE_EXPOSE_API=true` | UI `LTE_UI_LISTEN`, API `LTE_LISTEN` (default `0.0.0.0:8081`) |

- Never combine the bridge base and host base files. `docker-compose.test.yml`
  applies only to the bridge base and sets `LTE_EXPOSE_API=true`.
  bridge 与 host 基础文件不可叠加；test override 只配合 bridge。
- Header `EXPOSE 18081` is image metadata; actual reachability requires listener
  binding plus Compose `ports`. Published Hub `2.1` image retains legacy baked
  `8080` UI default; align `LTE_UI_LISTEN` and host mapping to 18081 if using it.
  `EXPOSE` 只是元数据；已发布 Hub 镜像需按部署文档对齐端口。
- The console's same-origin gateway forwards only management reads plus
  `GET/POST/DELETE /api/v1/cell`; direct API exposes all operations.
  控制台网关只转发有限路由；完整操作走独立 API。

## 6. Storage layout / 存储布局

| Path / 路径 | Notes / 说明 |
|---|---|
| `/data/last_start.json` | Last successful cell profile; reused by `{}` / 上次启动配置 |
| `/data/conf/user_db.csv` | Subscriber DB; seeded from `configs/user_db.csv.example` if missing; contains authentication keys / 订户库 |
| `/data/conf/epc_run.conf`, `enb_run.conf`, `rr.conf` | Rendered when starting a cell / 启动时渲染 |
| `/data/conf/sib.conf`, `rb.conf` | Copied from bundled configs if missing (static; not overwritten on start) / 静态配置 |
| `/data/log/srsLTE_epc.log`, `srsLTE_enb.log` | Native logs / 原生日志 |
| `/data/log/lte_data.pcap`, `srsLTE_enb.pcap`, `srsLTE_enb_s1ap.pcap`, `srsLTE_epc.pcap` | Optional captures (tcpdump/tshark) / 可选抓包 |
| `/data/log/ue-sessions.json` | Atomic EPC snapshot for `/ues` (not source-archived or committed) / UE 快照 |
| `/data/wordlist.list` | Audit dictionary, seeded from wordlist example / 字典 |
| `/data/app.yaml` | Optional private YAML, only chosen if earlier discovery paths are absent / 可选配置 |

The actual Docker volume name depends on the Compose project (logical
`lte-data`). Before backup/upgrade resolve it from the running container with
`docker inspect`; never use `down -v`. 真实卷名由 Compose 项目决定，备份前从容器
解析；禁止 `down -v`。

## 7. Auth and network protections / 鉴权与网络保护

- Non-empty token requires `Authorization: Bearer TOKEN` on every route; only
  one header is accepted; query/cookie/body tokens are ignored; scheme is
  case-insensitive, token value is case-sensitive. Missing/wrong/duplicate
  authorization returns `401/40101` with `WWW-Authenticate: Bearer`.
  令牌保护全部路由，只接受单个 Authorization 头。
- The browser keeps the token only in memory and clears it on refresh.
  浏览器令牌仅存内存。
- `ui_allowed_hosts` restricts console Host names (literal IPs/localhost accepted
  by default). Origin checks require matching scheme and Host and do not trust
  `X-Forwarded-Proto`; an ordinary TLS-terminating proxy may need explicit
  validation. Anonymous mode remains anonymous for every reachable client.
  Host/Origin 校验不替代鉴权；TLS 反代需验证同源行为。

## 8. Related references / 相关参考

- [DEPLOY.md](DEPLOY.md) — build, volume backup, upgrade, rollback, hardware probes.
- [WEB_UI.md](WEB_UI.md) — console gateway, ports, token, Host/Origin/TLS.
- [API.md](API.md) — static token details, requests and error codes.
- [USAGE.md](USAGE.md) — operator workflows.
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — common failures.
