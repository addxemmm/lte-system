[English](CONFIGURATION.md) | [简体中文](CONFIGURATION.zh-CN.md)

# 配置参考 — lte-system 2.1

本页集中说明环境变量、私有 YAML、Compose overlay、端口与存储路径。部署与回滚流程见
[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 与 [WEB_UI.zh-CN.md](WEB_UI.zh-CN.md)。

## 1. 优先级

```text
built-in defaults
  └─ YAML (configs/app.yaml or LTE_CONFIG)
      └─ non-empty environment overrides (LTE_*)
          └─ request fields (POST /api/v1/cell) for that cell start
```

- YAML `api_token`：去除首尾空白；留空允许匿名访问。非空 `LTE_API_TOKEN` 覆盖 YAML。
  空值或仅含空白的环境变量**不会**清除 YAML 令牌。要关闭鉴权，必须清空两个来源。
- 小区启动参数：请求字段覆盖保存的 profile，后者覆盖服务端默认值。`{}` 仅复用保存的
  profile。
- 配置只在 API 启动时加载；修改后需重启服务/容器。

### 配置文件查找

显式 `LTE_CONFIG` 会选择单个文件。否则按以下顺序查找：

1. `/app/configs/app.yaml`（内置于 Docker 镜像）
2. `configs/app.yaml`（仓库检出目录）
3. `/data/app.yaml`（可选卷文件）

指定或发现的文件若缺失/不可读/无效，会导致启动失败。若既未找到配置文件、也不存在非空
环境令牌，启动同样失败——匿名模式要求存在有效配置文件且其 `api_token` 为空。添加
`/data/app.yaml` 不会覆盖镜像内置的首个匹配项。

## 2. 环境变量

### 部署变量

| 变量 | 默认 | 含义 |
|---|---|---|
| `LTE_UI_PORT` | `18081` | 映射到容器 Web `18081` 的宿主端口（bridge 基础文件） |
| `LTE_API_PORT` | `8081` | `docker-compose.test.yml` 中直接 API 的宿主端口；必须与 `LTE_UI_PORT` 不同 |
| `LTE_EXPOSE_API` | `false` | 严格 `true`/`false`；绑定直接完整 API 监听并允许发布；其他非空值导致启动失败 |
| `LTE_API_TOKEN` | 空 | 非空值覆盖 YAML `api_token`；空值不会清除文件令牌 |
| `LTE_IMAGE` | `ltesystem-dep:2.1` | Compose/部署使用的镜像引用；可显式覆盖为自建或已验证的 Hub 镜像 |
| `LTE_VERSION` | `2.1` | Compose 构建参数 `OCI_VERSION`；必须与 `VERSION` 一致 |
| `LTE_REVISION` | `unknown` | Compose 构建参数 `OCI_REVISION`；提交 revision |
| `LTE_BRIDGE_SUBNET` | `172.30.8.0/24` | 专用 bridge 网段；不得与 UE 地址池 `172.16.0.0/24`、LAN、VPN 或其他 bridge 重叠 |
| `LTE_CONFIG` | `/app/configs/app.yaml` | 私有 YAML 的容器路径；可只读 bind mount |

### 容器运行时覆盖

设置以下变量可覆盖生效的 YAML 值；空值会保持 YAML/默认值不变（`LTE_EXPOSE_API` 例外：
其非空值必须是 `true`/`false`）。

| 变量 | 对应 YAML 键 | 含义 |
|---|---|---|
| `LTE_API_TOKEN` | `api_token` | 非空静态 Bearer 令牌 |
| `LTE_UI_LISTEN` | `ui_listen_addr` | Web 控制台监听地址，bridge 中默认 `0.0.0.0:18081` |
| `LTE_LISTEN` | `listen_addr` | 直接 API 监听地址，启用时默认 `0.0.0.0:8081` |
| `LTE_EXPOSE_API` | `expose_api` | 是否创建直接 API 套接字；启用时拒绝相同的 UI/API 端口 |
| `LTE_DATA_DIR` | `data_dir` | 持久状态根目录（默认 `/data`） |
| `LTE_SRSEPC_BIN` | `srsepc_bin` | `srsepc` 的路径/名称 |
| `LTE_SRSENB_BIN` | `srsenb_bin` | `srsenb` 的路径/名称 |
| `LTE_PYSIM_DIR` | `pysim_dir` | 包含 pySim 工具的目录 |
| `LTE_UI_PORT`、`LTE_API_PORT`、`LTE_IMAGE`、`LTE_VERSION`、`LTE_REVISION` | — | 仅供 Compose 插值；Go 服务不读取 |

### Compose 注入变量

来自 `deploy/docker/docker-compose.bridge.yml` / `docker-compose.yml`：
`LTE_CONFIG`、`LTE_UI_LISTEN`、`LTE_EXPOSE_API`、`LTE_LISTEN`、`LTE_API_TOKEN`、
`UHD_FPGA`（默认 `compat`）、`UHD_IMAGES_DIR`（`/usr/share/uhd/images`）。
`docker-compose.test.yml` 仅将 `LTE_EXPOSE_API` 改为 `true` 并发布
`${LTE_API_PORT}:8081`。

## 3. YAML 配置项

模板：[`configs/app.yaml.example`](../configs/app.yaml.example)。真实的
`configs/app.yaml` 必须私有且不入 Git；需要时以只读方式挂载。

| 键 | 默认 | 用途 |
|---|---|---|
| `ui_listen_addr` | `:18081` | Web 控制台监听地址（`LTE_UI_LISTEN` 覆盖） |
| `ui_allowed_hosts` | `[]` | 控制台额外接受的 DNS 主机名，仅主机名（不含 scheme/端口）。留空时也接受字面 IP 与 `localhost` |
| `expose_api` | `false` | 绑定直接完整 API 监听（`LTE_EXPOSE_API` 覆盖） |
| `listen_addr` | `:8081` | 直接 API 监听地址（`LTE_LISTEN` 覆盖） |
| `api_token` | `""` | 静态 Bearer 令牌；留空允许匿名访问；修改后需重启 |
| `data_dir` | `/data` | 持久根目录（`LTE_DATA_DIR` 覆盖） |
| `conf_dir` | 空 → `<data_dir>/conf` | 渲染配置与订户 CSV 目录 |
| `log_dir` | 空 → `<data_dir>/log` | 日志、抓包与 UE 快照目录 |
| `srsepc_bin`、`srsenb_bin` | `srsepc`、`srsenb` | srsRAN 可执行程序 |
| `tcpdump_bin`、`tshark_bin`、`hashcat_bin` | `tcpdump`、`tshark`、`hashcat` | 抓包/诊断/审计工具 |
| `pysim_dir` | `/opt/pysim` | pySim 脚本目录 |
| `default_sdr` | `auto` | 默认 SDR 选择（`uhd`、`bladerf`、`zmq`、`auto`） |
| `default_device_args` | `auto` | 默认设备参数；`auto` 且检测到 B210 时注入 VM-USB 稳定 UHD 参数 |
| `default_tx_gain`、`default_rx_gain` | `80`、`40` | 默认射频增益 |
| `default_n_prb` | `25` | 默认资源块（VM-USB 安全的 5 MHz；裸机经验证后才可用 50/100） |
| `default_dns` | `8.8.8.8` | 启动时省略 `dns` 的默认 UE PCO DNS |
| `default_full_net_name`、`default_short_net_name` | `srsRAN`、`srsRAN` | 默认运营商显示名（NITZ） |
| `sim_defaults` | 见下 | 省略字段时 `POST /api/v1/simcards` 使用的默认值 |
| `pcap_lte_data`、`pcap_enb`、`pcap_s1ap`、`pcap_epc` | `lte_data.pcap`、`srsLTE_enb.pcap`、`srsLTE_enb_s1ap.pcap`、`srsLTE_epc.pcap` | `log_dir` 下的抓包文件名 |
| `epc_log_name`、`enb_log_name` | `srsLTE_epc.log`、`srsLTE_enb.log` | `log_dir` 下的原生日志文件名 |
| `max_upload_bytes` | `8388608`（8 MiB） | multipart 上传大小上限 |

`sim_defaults` 字段：`ki`、`opc`、`op`、`op_type`、`auth`、`amf`、`acc`、`adm`、
`spn`、`iccid`、`card`、`qci`。它们与旧版测试 SIM 默认值一致，以兼容旧客户端；绝不要
在示例中写入生产凭据。

## 4. 小区启动字段

`POST /api/v1/cell` 接受 `{}`（复用保存的 profile），也可用以下字段的任意子集覆盖保存
值/服务端默认值。精确校验与响应见 [API.zh-CN.md](API.zh-CN.md)。

| 字段 | 默认 | 含义 |
|---|---|---|
| `band` | 来自 profile / 首次必填 | LTE 频段 |
| `apn` | profile / 服务端默认 | 单一配置 APN；UE 匹配不区分大小写，除非启用受限策略，否则显式错误 APN 被拒绝 |
| `mcc`、`mnc` | profile | PLMN 标识 |
| `network` | `auto` | `auto` 解析命名空间 IPv4 默认上行，或显式接口如 `eth0`；报告使用 `resolved_network` |
| `dns` | `default_dns` | 通过 PCO 下发的手机可达 IPv4 解析器 |
| `ue_subnet` | `172.16.0.0/24` | RFC1918 `/24` UE 地址池；`.1` 为 SGi |
| `ue_access` | `isolated` | `isolated` 阻止 UE 互访；`allow` 允许互访；不是完整防火墙 |
| `apn_mismatch_policy` | `strict` | `strict` 拒绝显式错误 APN；`restricted` 允许受限承载并由 SPGW 双向丢弃；持久化到 profile |
| `sdr` | `default_sdr` | `uhd`、`bladerf`、`zmq`、`auto` |
| `device_args` | `auto` | 透传给 `enb.conf`；显式值优先 |
| `tx_gain`、`rx_gain` | `default_tx_gain`、`default_rx_gain` | 射频增益 |
| `n_prb` | `default_n_prb` | 资源块 |
| `full_net_name`、`short_net_name` | profile / 默认值 | NITZ 显示名 |

## 5. 端口与编排

| 模式 | 命令 | 宿主发布 |
|---|---|---|
| bridge 默认 | `docker compose -f deploy/docker/docker-compose.bridge.yml up -d` | 仅 `${LTE_UI_PORT:-18081}:18081` |
| bridge 测试 | 基础文件 + `docker-compose.test.yml` | UI `${LTE_UI_PORT:-18081}:18081`、API `${LTE_API_PORT:-8081}:8081` |
| host 默认 | `docker compose -f deploy/docker/docker-compose.yml up -d` | host 命名空间，UI `LTE_UI_LISTEN`（默认 `0.0.0.0:18081`），无 `ports` |
| host 测试 | host 基础文件 + 非空 `LTE_EXPOSE_API=true` | UI `LTE_UI_LISTEN`、API `LTE_LISTEN`（默认 `0.0.0.0:8081`） |

- 绝不能叠加 bridge 基础文件与 host 基础文件。`docker-compose.test.yml` 仅适用于 bridge
  基础文件，并将 `LTE_EXPOSE_API` 设为 `true`。
- 头部 `EXPOSE 18081` 只是镜像元数据；实际可达还要求监听绑定与 Compose `ports`。已发布
  Hub `2.1` 镜像保留旧的 `8080` UI 默认值；使用它时需将 `LTE_UI_LISTEN` 与宿主映射对齐到
  18081。
- 控制台同源网关只转发管理只读与 `GET/POST/DELETE /api/v1/cell`；直接 API 暴露全部操作。

## 6. 存储布局

| 路径 | 说明 |
|---|---|
| `/data/last_start.json` | 上次成功的小区 profile；`{}` 复用 |
| `/data/conf/user_db.csv` | 订户库；缺失时从 `configs/user_db.csv.example` 播种；含认证密钥 |
| `/data/conf/epc_run.conf`、`enb_run.conf`、`rr.conf` | 启动小区时渲染 |
| `/data/conf/sib.conf`、`rb.conf` | 缺失时从内置配置复制（静态，启动时不覆盖） |
| `/data/log/srsLTE_epc.log`、`srsLTE_enb.log` | 原生日志 |
| `/data/log/lte_data.pcap`、`srsLTE_enb.pcap`、`srsLTE_enb_s1ap.pcap`、`srsLTE_epc.pcap` | 可选抓包（tcpdump/tshark） |
| `/data/log/ue-sessions.json` | `/ues` 使用的 EPC 原子快照（不作为源码归档或提交） |
| `/data/wordlist.list` | 审计字典，从词典示例播种 |
| `/data/app.yaml` | 可选私有 YAML，仅在前述查找路径都不存在时选用 |

实际 Docker 卷名取决于 Compose 项目（逻辑名 `lte-data`）。备份/升级前，用
`docker inspect` 从运行中的容器解析真实卷名；绝不要使用 `down -v`。

## 7. 鉴权与网络保护

- 非空令牌要求所有路由携带 `Authorization: Bearer TOKEN`；只接受单个请求头；忽略查询
  参数/cookie/请求体中的令牌；scheme 不区分大小写，令牌值区分大小写。缺失/错误/重复
  Authorization 返回 `401/40101` 与 `WWW-Authenticate: Bearer`。
- 浏览器仅在内存中保存令牌，刷新即清除。
- `ui_allowed_hosts` 限制控制台 Host 名（默认接受字面 IP/localhost）。Origin 校验要求
  scheme 与 Host 匹配，且不信任 `X-Forwarded-Proto`；普通 TLS 终止代理可能需要额外验证。
  匿名模式下，对每个可达客户端均为匿名。

## 8. 相关参考

- [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) —— 构建、卷备份、升级、回滚与硬件探测。
- [WEB_UI.zh-CN.md](WEB_UI.zh-CN.md) —— 控制台网关、端口、令牌、Host/Origin/TLS。
- [API.zh-CN.md](API.zh-CN.md) —— 静态令牌细节、请求与错误码。
- [USAGE.zh-CN.md](USAGE.zh-CN.md) —— 操作流程。
- [TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md) —— 常见故障。
