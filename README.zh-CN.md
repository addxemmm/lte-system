[English](README.md) | [简体中文](README.zh-CN.md)

# lte-system 2.1（Go + srsRAN_4G）

![CI](https://github.com/addxemmm/lte-system/actions/workflows/ci.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-green)
![Go](https://img.shields.io/badge/go-1.22-blue)
![srsRAN](https://img.shields.io/badge/srsRAN_4G-release_23_11-orange)

无状态、无数据库的 LTE 自建基站实验工具：一个 Go 二进制内嵌中英双语 Web 控制台与
版本化 `/api/v1` HTTP API，并编排容器内的 `srsepc` / `srsenb`（srsRAN_4G）、
`tcpdump`、`tshark`、`hashcat` 以及可选的 ACR1281U 写卡，无需 Node 或 nginx 运行时。

> **使用限制：** 仅限自有测试 SIM 与终端、已获许可或授权的频点；按要求确认物理屏蔽，不得接入或
> 测试公众或第三方网络。

> **版本与默认端口：** 当前源码为 **2.1**：Web 控制台与同源管理网关监听 **18081**；独立完整
> API 的 **8081** 默认关闭且不发布，需显式启用（`LTE_EXPOSE_API=true`，bridge 模式下还需
> `docker-compose.test.yml`）。已发布到 Docker Hub 的 `2.1` 镜像保留旧的内置 UI 默认值
> `8080`，使用时按[部署文档](docs/DEPLOY.zh-CN.md)显式设置 `LTE_UI_LISTEN=0.0.0.0:18081` 并映射
> `18081:18081`。构建或重建容器不会自动启动 LTE 小区。

**语言：** 现行文档提供中英文两个版本；带日期的历史记录、归档旧文档与法律声明/许可文件保留
原有形式。完整入口见 [docs/README.zh-CN.md](docs/README.zh-CN.md)；首次使用见
[docs/QUICKSTART.zh-CN.md](docs/QUICKSTART.zh-CN.md)、[快速开始](#快速开始) 与
[docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)。

## 目录

- [功能](#功能)
- [架构](#架构)
- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [配置](#配置)
- [Web 控制台](#web-控制台)
- [API 概览](#api-概览)
- [SIM 与订户](#sim-与订户)
- [数据与持久化](#数据与持久化)
- [射频硬件](#射频硬件)
- [诊断、抓包与审计](#诊断抓包与审计)
- [运维与验收](#运维与验收)
- [故障排查](#故障排查)
- [文档索引](#文档索引)
- [参与与许可](#参与与许可)

## 功能

- **内嵌控制台与 API 合一。** 六个中英双语控制台页面（概览、小区控制、UE 设备、授权订户、
  网络诊断、设置与帮助）通过 `go:embed` 内嵌在同一个 `/usr/local/bin/lte-system` 二进制中，
  无需 Node/npm/nginx 阶段。
- **仅保留标准 `/api/v1`。** 正确的 HTTP 状态码、统一的
  `{"code","message","data","request_id"}` 响应信封、OpenAPI 3.0 与 Postman 集合；旧根路径与单条
  `/api/v1/ue` 已移除。
- **可选静态 Bearer 令牌。** 非空 YAML `api_token`（或 `LTE_API_TOKEN` 覆盖）要求所有路由携带
  `Authorization: Bearer TOKEN`；留空则允许匿名访问。控制台网关只在页面内存中保存令牌，并且仅允许
  管理只读与小区启停。
- **多 UE 会话快照。** `GET /api/v1/ues` 暴露原子发布的 EPC 快照，兼容 schema 1/2，支持按 IMSI
  查询、APN 策略，以及缺失/过期/非法状态区分——绝不通过拼接日志生成。
- **订户管理与灵活的写卡能力。** 订户增删改与 CSV 批量替换仅在停站时可用，并保留原生 SQN；连接
  ACR1281U 写卡器时，`/simcards` 按 `sim_profiles.yaml` 写入
  IMSI/Ki/OPc/auth/AMF/ACC/ADM/SPN/QCI/ICCID；无读卡器时该接口返回 `503`，不影响入网。
- **APN 策略与网络规划。** 可配置 APN 不匹配策略（默认 `strict`，可选 `restricted`）、UE 网段
  `/24`、UE 间 `isolated`/`allow`、上行 `network: "auto"` 或显式容器接口，以及按生命周期管理的
  作用域转发/NAT/MSS 规则。
- **只读连通性诊断。** `diagnostics/connectivity` 汇总注册、PDN、CHAP、用户面与 DNS 证据，不
  停止小区、不发送探测、不暴露凭据；诊断槽忙碌时返回 `429/42901`。
- **有界抓包与审计工具。** 可选抓包、抓包下载接口、字典上传与 PAP/CHAP 审计任务，均具有明确前置
  条件与封闭的失败语义；不声明支持按 IMSI 归属凭据。

## 架构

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

项目自有代码为 Go（MIT）；镜像携带 srsRAN_4G `release_23_11` 及其他原生组件，各自遵循其
自身条款。详见[架构文档](docs/ARCHITECTURE.zh-CN.md)、
[Docker 详解](deploy/docker/README.zh-CN.md) 与
[NOTICE.md](NOTICE.md) / [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 环境要求

| 组件 | 要求 |
|---|---|
| 服务器 | Ubuntu 22.04 x86_64 SDR 主机；开发机只编辑、测试与同步 |
| Docker | Docker Engine + Compose v2；bridge 固定 `interface_name` 需 **Compose >= 2.36.0** |
| 射频 | USRP B210（正版 `stock` 或兼容 BlackSDR 的 `compat` FPGA）或受支持的 bladeRF；USB3 与充足供电 |
| 天线 | 接 TX/RX 与 RX2 的 700–2700 MHz 宽频天线；见 [docs/SDR.zh-CN.md](docs/SDR.zh-CN.md) |
| SIM | Ki/OPc/IMSI 与 `user_db.csv` 匹配的自有测试卡；`/simcards` 可选 ACR1281U PC/SC 读卡器 |
| 数据卷 | 持久卷挂载到 `/data`（逻辑名 `lte-data`；备份前需解析真实卷名） |
| 端口 | 宿主 `LTE_UI_PORT`（默认 `18081`）空闲；双端口测试还要求 `LTE_API_PORT`（默认 `8081`）空闲且与前者不同 |
| 开发 | Go 1.22+（`go.mod`）、脚本测试用 Python 3、仅 JS 测试用 Node |

## 快速开始

所有 Docker、SDR 与射频命令均在 SDR 服务器上执行。开发机负责编辑、运行 Go/Python 测试与
管理 Git。`HOST` 表示服务器地址；切勿提交真实令牌、IMSI、密钥或主机专属数据。

### 1. 部署默认 bridge（仅 Web）

```bash
cd ~/lte-system
sudo docker compose -f deploy/docker/docker-compose.bridge.yml up -d --build
curl --fail http://127.0.0.1:18081/ui-config.json; echo
```

bridge Compose 固定容器上行接口为 `eth0`，仅发布 Web `18081`，使用 `restart: "no"`、
`/dev/bus/usb`、`privileged`、持久 `/data` 卷与 `UHD_FPGA=compat`（兼容 BlackSDR 主板；正版
B210 改为 `stock`）。它只播种静态配置并启动管理服务，不会启动小区或发射射频。

需要令牌保护的部署，请以 [`configs/app.yaml.example`](configs/app.yaml.example) 为模板创建私有
`configs/app.yaml` 并设置 `api_token`，或在环境中传入非空 `LTE_API_TOKEN`。非空环境变量覆盖
YAML；空环境变量**不会**清除文件令牌。任何变更后都需重启服务。要关闭鉴权，请同时清空两个来源。
完整说明见 [docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md)。

### 2. 打开控制台并检查

打开 `http://HOST:18081`（匿名模式自动连接；需要时输入令牌）。控制台同源 `/api/v1` 网关只允许
管理只读与小区启停；写卡、订户写操作、抓包与审计需使用可选的直接 API `8081`。

直接使用完整 API 或测试 Postman 时，加上测试 override；UI 与 API 的宿主端口必须不同：

```bash
sudo docker compose \
  -f deploy/docker/docker-compose.bridge.yml \
  -f deploy/docker/docker-compose.test.yml up -d --build
BASE=http://127.0.0.1:8081 bash scripts/smoke.sh
```

`docker-compose.test.yml` 设置 `LTE_EXPOSE_API=true` 并发布
`${LTE_API_PORT:-8081}:8081`。切勿叠加 bridge 基础文件与 host 基础文件
（`docker-compose.yml`）。双端口测试必须同时列出 bridge 基础文件与 test override，且
`LTE_UI_PORT` 与 `LTE_API_PORT` 不得相同。

### 3. 启动小区

保存配置请求体（`{}`）复用上次验证过的 profile。全新数据卷上，请发送完整初始配置（先替换占位
符，校验频段、APN、MCC/MNC 与 DNS 可达性）：

```bash
BASE=http://127.0.0.1:8081
# 复用存档：
curl -fsS -X POST "$BASE/api/v1/cell" -H 'Content-Type: application/json' -d '{}'
# 仅首次安装示例：
curl -fsS -X POST "$BASE/api/v1/cell" -H 'Content-Type: application/json' \
  -d '{"band":"7","apn":"srsapn","mcc":"001","mnc":"01","network":"auto",
       "dns":"192.168.100.1","full_net_name":"MyLTE","short_net_name":"MyLTE"}'
```

- `network: "auto"` 解析容器命名空间的默认 IPv4 上行接口；`resolved_network` 报告实际使用的
  接口。bridge 下为 `eth0`。
- `dns` 必须从 UE 链路可达；不要把 Docker 的 loopback 解析器交给手机。
- 启动约需 6–10 秒，且要求小区处于停止态。`409` 表示运行中/切换中，`422` 表示字段非法，
  `503` 表示缺少 SDR/依赖。
- 创建容器不会启动小区。

### 4. 手机设置与验证

1. 每张 SIM 使用一个独立的 IMSI，并与 `user_db.csv` 中的凭据行匹配。
2. 选择配置的测试网络。在 Android 上，APN **Name** 只是本地标签；**APN** 字段必须匹配服务端
   APN。显式错误的 APN 会被拒绝（仅显式启用 `restricted` 模式时获得受限承载）；未填写 APN 则
   使用默认值。
3. 关闭 Wi-Fi，启用移动数据，切换飞行模式以建立新的默认承载。
4. 检查 `GET /api/v1/ues` 与 `GET /api/v1/diagnostics/connectivity`；在两台已入网手机上按域名
   打开网站以验证多 UE。

完整流程见 [docs/QUICKSTART.zh-CN.md](docs/QUICKSTART.zh-CN.md) 与
[docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)。

### 5. 停止

```bash
curl --fail -X DELETE http://127.0.0.1:8081/api/v1/cell
```

停止小区会停止其进程与管理面拥有的网络规则，而控制台/API 保持可用。停止整个系统是单独的容器
操作（核对容器身份后执行 `docker stop --timeout 210 ltesystem`）；见 [docs/WEB_UI.zh-CN.md](docs/WEB_UI.zh-CN.md)。

## 配置

| 配置 | 默认 | 含义 |
|---|---|---|
| `LTE_UI_PORT` | `18081` | 控制台宿主端口（bridge Compose） |
| `LTE_API_PORT` | `8081` | 仅在使用 test override 时的独立 API 宿主端口 |
| `LTE_EXPOSE_API` | `false` | 严格布尔开关；启用并绑定独立完整 API 监听 |
| `LTE_API_TOKEN` | 空 | 非空时覆盖 YAML `api_token`；留空不会清除它 |
| `LTE_IMAGE` | `ltesystem-dep:2.1` | Compose/构建使用的镜像引用 |
| `LTE_UI_LISTEN` / `LTE_LISTEN` | `0.0.0.0:18081` / `0.0.0.0:8081` | 容器内监听地址（host 模式可覆盖） |
| `LTE_UI_PORT` = `LTE_API_PORT` | 测试中被拒绝 | 两个宿主端口必须不同 |
| `LTE_BRIDGE_SUBNET` | `172.30.8.0/24` | bridge 网段；不得与 UE 地址池 `172.16.0.0/24`、LAN 或 VPN 重叠 |
| `UHD_FPGA` | `compat` | FPGA 镜像选择（`compat` 兼容 BlackSDR，`stock` 正版 B210） |
| `LTE_CONFIG` | `/app/configs/app.yaml` | 私有 YAML 路径，通过只读 bind mount 选择 |

YAML 配置项（`configs/app.yaml.example`）包括监听地址、`ui_allowed_hosts`、`expose_api`、
`api_token`、`data_dir`/`conf_dir`/`log_dir`、原生工具路径、`default_sdr`、
`default_device_args`、`default_tx_gain`（80）、`default_rx_gain`（40）、`default_n_prb`
（25）、`default_dns`、网络显示名、`sim_defaults`、pcap/日志文件名与 `max_upload_bytes`
（8 MiB）。完整对照表、优先级与示例见
[docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md)。

## Web 控制台

`http://HOST:18081` 的控制台包含六页：

| 页面 | 用途 |
|---|---|
| 概览 | 小区状态、当前 UE 会话、网络规划、拓扑与服务就绪度 |
| 小区控制 | 以保存的 `{}`、保存的配置表单或显式参数启动；停止小区；查看就绪状态 |
| UE 设备 | 当前会话表，按 IMSI 显示地址/APN/策略（校验快照新鲜度） |
| 授权订户 | 只读的已配置订户列表与当前注册状态 |
| 网络诊断 | 手动触发有界只读连通性诊断 |
| 设置与帮助 | 版本、鉴权/会话对话框、主题、语言与帮助 |

前端不会自动启动小区；操作需要明确确认。控制台令牌仅保存在页面内存中，刷新后消失。同源网关
只允许 `GET` 管理只读接口与 `POST/DELETE /api/v1/cell`；crack、写卡、上传、订户写操作与抓包
路由在该网关返回 `404`。控制台变更还要求 `X-LTE-UI: 1` 与同源校验。

## API 概览

直接 API 的基地址：`http://HOST:8081/api/v1`（仅显式启用时）。`GET /ui-config.json` 是控制台的
公开五字段元数据（`version`、`api_exposed`、`api_port`、`ui_port`、`auth_required`）。

| 分组 | 接口 |
|---|---|
| 小区与网络 | `GET /cell`、`POST /cell`、`DELETE /cell`、`GET /network` |
| UE 会话 | `GET /ues`、`GET /ues/{imsi}` |
| 订户 | `GET /subscribers`、`GET /subscribers/{imsi}`、`POST /subscribers`、`PATCH /subscribers/{imsi}`、`DELETE /subscribers/{imsi}`、`POST /config/subscribers` |
| 诊断 | `GET /diagnostics/connectivity` |
| SIM 与工具 | `POST /simcards`、`POST /config/wordlist`、`GET /captures/{id}` |
| 审计 | `POST /crack/jobs`、`GET /crack/result` |
| 元数据 | `GET /profile`、`GET /health` |

所有路由都受可选 Bearer 令牌保护。变更操作通常要求小区停止，运行中返回 `409`；JSON 请求体必须
是单个对象；上传有大小上限（默认 8 MiB）。错误码：`40001` JSON 非法、`40101` 鉴权失败、
`40401` 不存在、`40501` 方法不允许、`40901` 生命周期冲突、`41201` 前置条件/字典/抓包/硬件、
`41301` 超出上限、`42201` 校验失败、`42202` 抓包无法解码、`42901` 诊断忙、`50001` 内部错误、
`50301` SDR/读卡器不可用、`50302` tshark/依赖不可用。完整字段、状态码与示例见
[docs/API.zh-CN.md](docs/API.zh-CN.md)、[OpenAPI](docs/api/openapi.yaml) 与
[postman/README.zh-CN.md](postman/README.zh-CN.md)。

## SIM 与订户

- **无写卡器：** 完全跳过 `/api/v1/simcards`。直接播种或上传与已写好测试卡匹配的
  `user_db.csv`；`/simcards` 返回 `503` 属正常现象，不是故障。
- **订户记录格式：**
  `Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc`，末尾保留空行。`Auth` 为
  `mil`/`xor`；`IP_alloc` 使用 `dynamic`。不得提交真实密钥。行格式见
  `configs/user_db.csv.example`。
- **有写卡器：** 先停止小区，再调用 `POST /api/v1/simcards`，`imsi` 必填，其余可选：
  `ki/op/opc/op_type/auth/amf/acc/adm/spn/sqn/qci/card/mcc/mnc/iccid/mnc3`。新行会追加到
  `user_db.csv`；既有 SQN 值会被保留。卡型与 ICCID 约束见 `configs/sim_profiles.yaml`；
  `testsim` 的 Ki 由出厂决定，必须与 CSV 一致。
- **订户变更：** 使用 `/api/v1/subscribers`（仅停站时可用）。通过 `/config/subscribers` 批量替换
  CSV 会校验每一行，并为既有 IMSI 保留最新 SQN；该接口用于轮换凭据，绝不用于回滚 EPC 状态。

详见 [docs/SIM.zh-CN.md](docs/SIM.zh-CN.md) 与 [configs/README.zh-CN.md](configs/README.zh-CN.md)。

## 数据与持久化

| `/data` 下的路径 | 内容 |
|---|---|
| `last_start.json` | 上次成功启动的配置（`{}` 复用） |
| `conf/user_db.csv` | 订户库，缺失时从示例播种；含密钥 |
| `conf/epc_run.conf`、`conf/enb_run.conf`、`conf/rr.conf` | 每次启动时渲染；`sib.conf`/`rb.conf` 缺失时从镜像播种 |
| `conf/sib.conf`、`conf/rb.conf`、`conf/sim_profiles.yaml` | 静态射频配置与卡型配置 |
| `log/srsLTE_epc.log`、`log/srsLTE_enb.log` | 原生 EPC/eNB 日志 |
| `log/lte_data.pcap`、`log/srsLTE_enb.pcap`、`log/srsLTE_enb_s1ap.pcap`、`log/srsLTE_epc.pcap` | 可选抓包（可配置） |
| `log/ue-sessions.json` | 当前 UE 原子快照（不是数据库） |
| `wordlist.list` | 审计任务的可选字典 |

项目没有管理数据库；所有持久状态都是持久 `/data` 卷下的文件。备份或升级前，必须从现有容器解析
真实的 Docker 卷名；不要假设逻辑名，也绝不要使用 `docker compose down -v`。见
[docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)。

## 射频硬件

| 硬件 | 说明 |
|---|---|
| 正版 USRP B210 | 使用 `UHD_FPGA=stock`；UHD 4.x 固件/FPGA 位于 `firmware/uhd/ettus-B210-stock/` |
| BlackSDR B210mini 兼容板 | 默认 `UHD_FPGA=compat`；厂商固件位于 `firmware/uhd/blacksdr-B210mini-clone/` |
| bladeRF | `sdr: "bladerf"` 或 `auto` 探测；将型号匹配的 `hosted*.rbf` 放入 `firmware/bladerf/` |
| 天线 | TX/RX 与 RX2 使用 700–2700 MHz 宽频天线；测试距离 1–3 m |
| 默认值 | VM USB 上 `n_prb=25`（5 MHz）；`tx_gain=80`、`rx_gain=40` |

`POST /api/v1/cell` 接受 `sdr`（`uhd|bladerf|zmq|auto`）、`device_args`（`auto` 且检测到
B210 时注入 VM-USB 稳定参数）、`tx_gain`、`rx_gain`、`n_prb` 与 `network`。细节与常见
HF/USB 错误见 [docs/SDR.zh-CN.md](docs/SDR.zh-CN.md)、[firmware/README.md](firmware/README.md)。

## 诊断、抓包与审计

- **连通性诊断**（`GET /api/v1/diagnostics/connectivity`）：针对注册、PDN、CHAP 可观测性、用户面/
  DNS 采样与网络配置的只读聚合证据。它不停止小区、不启动抓包、不发送探测；缺少 CHAP 观测不代表
  LTE 附着失败。同一时间只运行一个诊断；并发请求返回 `429/42901`。
- **抓包完整性：** 活跃 S1AP/SGi 抓包末尾可能是不完整记录；诊断只读取有界的私有完整记录前缀，
  并显式报告 `incomplete`、格式/DLT 错误或空抓包，而不是断言“没有 CHAP”。
- **抓包下载：** `GET /api/v1/captures/{id}`，`id` 为 `lte-data`、`s1ap`、`enb`、`epc`（仅当
  文件存在；仅通过直接 API）。
- **审计工具：** 空请求体调用 `POST /api/v1/crack/jobs` 执行既有整包审计
  （`ownership_verified=false`）；显式
  `{"imsi":"...","confirm_ownership":true}` 因缺少可靠的逐 UE 凭据绑定而返回 `412`。
  `GET /api/v1/crack/result` 遵循相同边界。`POST /api/v1/config/wordlist` 原子替换字典，供下次
  任务使用。
- **受限 APN 策略：** `apn_mismatch_policy=restricted` 在通过 SIM/AKA 校验后，为有效的显式错误
  APN 提供受限默认承载，并在两个方向上丢弃用户面流量；`strict` 仍为默认值。在宣称可上网前，需
  单独验证真实手机行为。

详情：[docs/API.zh-CN.md](docs/API.zh-CN.md)、[NETWORK_DIAGNOSTICS](docs/NETWORK_DIAGNOSTICS_2026-09-07.md)、
[CAPTURE_INTEGRITY](docs/CAPTURE_INTEGRITY_2026-09-07.md)、
[APN_RESTRICTED_ACCESS](docs/APN_RESTRICTED_ACCESS_2026-09-07.md)、
[MULTI_UE](docs/MULTI_UE_2026-09-07.md)。

## 运维与验收

开发机检查：

```bash
go test ./...
go vet ./...
python -m unittest discover -s scripts/tests -v
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/lte-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

服务器只读冒烟（绝不启动小区）：

```bash
BASE=http://127.0.0.1:8081 bash scripts/smoke.sh
```

运维规则：每个容器只能运行一个小区；订户/SIM 变更或诊断变更前先停止小区；保留真实数据卷，避免全局
`iptables`/Docker 清理；`restart: "no"` 意味着重启后需手动启动。部署、备份、升级与回滚步骤见
[docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)；验收证据见
[docs/releases/2.1-automation-acceptance.md](docs/releases/2.1-automation-acceptance.md) 与
[docs/WEB_UI_RELEASE_2026-09-09.md](docs/WEB_UI_RELEASE_2026-09-09.md)。

## 故障排查

| 现象 | 先检查 |
|---|---|
| `8081` 连接被拒绝 | 直接 API 需显式启用；设置 `LTE_EXPOSE_API=true` 并发布 8081（bridge：添加 `docker-compose.test.yml`） |
| 控制台 `8080` 不匹配 | 当前源码使用 18081；旧发布镜像保留内置 8080 元数据；对齐 `LTE_UI_LISTEN` 与宿主映射 |
| `401` | 提供有效令牌（`api_token` 或非空 `LTE_API_TOKEN`） |
| 变更操作返回 `409` | 订户/SIM/启动变更前先停止小区 |
| 手机找不到网络 | 检查 `GET /cell`、频段/信道支持、`n_prb` 25、USB3/供电与天线位置 |
| 手机已附着但只有 IP / 打不开域名 | 检查 APN、PCO DNS 可达性、`/ues`、`/diagnostics/connectivity`；见 DEPLOY 中的 DNS 说明 |
| 多台设备 IMSI 冲突 | 每台设备使用独立 IMSI；重复 IMSI 会替换会话 |
| `/simcards` 返回 `503` | 未检测到读卡器；使用已写好卡时跳过写卡 |
| 诊断返回 `429` | 另一个诊断正在运行；等待后重试 |
| 容器不会自动启动 | 设计如此（`restart: "no"`）；核对身份后手动启动 |

完整指南：[docs/TROUBLESHOOTING.zh-CN.md](docs/TROUBLESHOOTING.zh-CN.md)。

## 文档索引

| 文档 | 内容 |
|---|---|
| [docs/QUICKSTART.zh-CN.md](docs/QUICKSTART.zh-CN.md) | 最短入网流程 |
| [docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md) | 完整控制台/API 操作手册 |
| [docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md) | 环境变量、YAML、Compose overlay 与路径 |
| [docs/ARCHITECTURE.zh-CN.md](docs/ARCHITECTURE.zh-CN.md) | 组件、生命周期、数据流与边界 |
| [docs/TROUBLESHOOTING.zh-CN.md](docs/TROUBLESHOOTING.zh-CN.md) | 现象矩阵、错误码与常见问题 |
| [docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md) | 构建/部署、卷备份、升级与回滚 |
| [docs/WEB_UI.zh-CN.md](docs/WEB_UI.zh-CN.md) | 控制台网关、端口、令牌、Host/Origin/TLS |
| [docs/RULES.zh-CN.md](docs/RULES.zh-CN.md) | 生命周期、持久化与多 UE 规则 |
| [docs/API.zh-CN.md](docs/API.zh-CN.md) · [OpenAPI](docs/api/openapi.yaml) · [Postman](postman/README.zh-CN.md) | 接口契约与客户端用法 |
| [docs/SIM.zh-CN.md](docs/SIM.zh-CN.md) · [configs/README.zh-CN.md](configs/README.zh-CN.md) | 写卡、卡型与 CSV |
| [docs/SDR.zh-CN.md](docs/SDR.zh-CN.md) | B210/BlackSDR/bladeRF、天线与射频错误 |
| [docs/MIGRATION.zh-CN.md](docs/MIGRATION.zh-CN.md) | 历史架构映射与迁移 |
| [docs/RELEASING.zh-CN.md](docs/RELEASING.zh-CN.md) · [CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md) | 自动发布与变更历史 |
| [deploy/docker/README.zh-CN.md](deploy/docker/README.zh-CN.md) · [scripts/README.zh-CN.md](scripts/README.zh-CN.md) | Docker 内部与脚本说明 |
| [AGENTS.zh-CN.md](AGENTS.zh-CN.md) · [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md) · [SECURITY.zh-CN.md](SECURITY.zh-CN.md) | 开发、贡献与安全政策 |
| [NOTICE.md](NOTICE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · [LICENSE](LICENSE) | 第三方条款与项目许可 |

## 参与与许可

检查项、API 契约规则与 PR 要求见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)；威胁模型与私密
报告渠道见 [SECURITY.zh-CN.md](SECURITY.zh-CN.md)。发布任何镜像前，请核对
[NOTICE.md](NOTICE.md)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与
[deploy/docker/README.zh-CN.md](deploy/docker/README.zh-CN.md) 中的第三方/固件条款。

项目自有代码为 MIT（[LICENSE](LICENSE)）；镜像包含采用 AGPL/GPL 及其他许可的原生组件——不得将
整个镜像标为“MIT”。
