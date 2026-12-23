[English](ARCHITECTURE.md) | [简体中文](ARCHITECTURE.zh-CN.md)

# 架构 — lte-system 2.1

本页说明运行拓扑、Go 包职责、小区生命周期、数据归属与信任边界。接口字段见
[API.zh-CN.md](API.zh-CN.md)，部署细节见 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 与
[deploy/docker/README.zh-CN.md](../deploy/docker/README.zh-CN.md)。

## 1. 容器拓扑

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

项目自有的管理面、控制台与工具编排均为 Go；`srsepc`/`srsenb`（srsRAN_4G）、UHD、
固件、pySim 与系统包保留各自上游实现与许可。

## 2. Go 包职责

| 包 | 职责 |
|---|---|
| `cmd/server` | 入口、配置加载、监听绑定与信号处理 |
| `internal/config` | YAML + 环境变量加载、监听校验、数据路径与 SIM 默认值 |
| `internal/api` | `/api/v1` 路由、鉴权、审计、请求 ID、处理器、订户、诊断与 UE 接口 |
| `internal/webui` | 内嵌控制台、`/ui-config.json`、同源管理网关与 Host/Origin 校验 |
| `internal/lte` | 管理器生命周期、配置渲染、频段/EARFCN 映射、APN 策略、UE 网络规划与诊断 |
| `internal/subscriber` | `user_db.csv` 解析/校验、原子写入与共享变更锁 |
| `internal/sim` | 读卡器检测（USB/PCSC/pySim）与灵活写卡 |
| `internal/crack` | CHAP/PAP 审计任务、抓包快照与完整性元数据 |
| `internal/parser` | EPC/UE/会话/用户面日志与抓包解析 |
| `internal/sdr` | UHD/bladeRF/ZMQ 探测与设备选择 |
| `internal/sysop` | 无 shell 注入的进程组管理 |
| `internal/deploy` | Compose/部署契约检查 |

## 3. 监听与同源网关

- `ui_listen_addr`（默认 `:18081`）始终启动控制台。静态资源内嵌在二进制中；不存在
  Node/npm/nginx 运行时。
- `listen_addr`（默认 `:8081`）仅在 `expose_api: true`（`LTE_EXPOSE_API=true`）时绑定。
  只有该模式下才会拒绝相同的 UI/API 端口。
- 控制台同源 `/api/v1` 是**受限网关**：只转发管理只读接口（`cell`、`network`、`ues`、
  `ues/{imsi}`、`subscribers`、`subscribers/{imsi}`、`profile`、`health`、
  `diagnostics/connectivity`）以及 `GET/POST/DELETE /api/v1/cell`。网关变更操作要求
  同源与 `X-LTE-UI: 1`；转发请求仍会经过原 Bearer 鉴权、审计与请求 ID 中间件。网关绝不
  注入令牌，也不代理写卡、抓包、上传、破解或订户写操作。
- `GET /ui-config.json` 是公开接口，仅包含 `version`、`api_exposed`、`api_port`、
  `ui_port`、`auth_required`，并带 `no-store`。
- 所有标准响应共享 `{"code","message","data","request_id"}` 与 `X-Request-ID` 头。不启用
  CORS；跨源浏览器请求会被拒绝。

## 4. 小区生命周期

1. 启动/入口：容器入口选择 UHD FPGA（`stock` / `compat`）、播种或刷新 `/data`、启动
   `pcscd`、探测 UHD/bladeRF，然后执行 Go 二进制。创建容器不会启动小区。
2. 管理器启动：`POST /api/v1/cell` 校验参数、解析 profile 继承关系
   （`request > saved profile > defaults`）、要求小区已停止、构建 UE 网络规划、渲染
   `/data/conf/epc_run.conf`、`enb_run.conf` 与 `rr.conf`，随后在管理器进程跟踪下拉起原生
   进程与 `tcpdump` SGi 抓包。
3. 运行中：`srsenb`/`srsepc` 每秒原子发布 `/data/log/ue-sessions.json`（run ID、PID、
   schema、时间戳与唯一会话）。Go 消费端在提供 `GET /ues` 前校验元数据与新鲜度。
4. 停止：`DELETE /api/v1/cell` 幂等，只停止本管理器创建的子进程与规则，并以有界宽限期
   等待。外部的同名进程会阻止新启动，但绝不会被接管或杀死。容器停止允许 210 秒
   （`stop_grace_period: 210s`）。
5. 持久化：订户变更、批量 CSV 替换与写卡要求小区停止，并与启动串行化；写入时保留既有
   SQN。

## 5. 网络与数据路径

- EPC 与 eNB 运行在同一容器中。SGi 位于容器网络命名空间；管理器在小区生命周期内拥有
  作用域 IPv4 转发、NAT、回程与 MSS 规则，停止时只移除自己的规则。
- `network: "auto"` 解析当前命名空间主路由表的默认 IPv4 路由，并单独记录
  `resolved_network`；仍支持显式接口名，但它与命名空间相关。默认 bridge Compose 将容器
  上行固定为 `eth0`（Compose >= 2.36.0）。
- `ue_subnet` 是规范的 RFC1918 `/24`（默认 `172.16.0.0/24`）；`.1` 为 SGi，`.2`–`.254`
  为 UE 地址。`ue_access=isolated` 阻止 UE 间转发；`allow` 允许转发。两者都保留上行
  NAT/回程/MSS 规则。它不是针对宿主机/EPC 本地服务的完整防火墙。
- 容器 DNS 与 UE PCO DNS 分开；`dns` 必须从 UE 链路可达。启动时省略则回退到
  `default_dns`。

## 6. 订户、写卡与遥测

- 权威持久订户状态位于 `/data/conf/user_db.csv`
  （`Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc`），由进程内互斥锁协调首次
  播种、API 替换、订户 CRUD 与写卡追加。外部 EPC 的 SQN 回写不受该互斥锁协调，因此变更
  时必须停止小区。
- `POST /simcards` 通过 `pcscd` 与固定版本 pySim（2023-07-09 加项目 `cards.py`）使用
  ACR1281U 读卡器；缺少读卡器返回 `503`，缺少卡返回 `412`。
- EPC schema 1/2 携带注册、承载与 APN 访问策略。Go 消费端拒绝缺失/非法/空字段以及相互
  矛盾的策略值，并且绝不在订户响应中暴露凭据材料。
- 只读诊断（`internal/lte/diagnostic.go`、`internal/parser`）读取现有抓包的有界前缀；
  绝不停止小区或启动抓包。同一时间只运行一个诊断（忙碌时返回 `429`）。

## 7. 审计与抓包完整性

- 抓包（`lte_data.pcap`、`srsLTE_enb.pcap`、`srsLTE_enb_s1ap.pcap`、
  `srsLTE_epc.pcap`）位于 `/data/log/`；活跃文件末尾可能是不完整记录。诊断检查有界的
  私有不可变前缀，并报告 `incomplete`、格式/DLT 错误或空抓包，而不是暗示不存在。
- `/api/v1/crack/jobs` 支持既有整包审计（空 body、`ownership_verified=false`）与 fail-closed
  的显式 IMSI 形式；后者因缺少可靠的逐 UE 凭据绑定而返回 `412`。没有任何路由声称支持
  按 IMSI 归属。
- CHAP/PAP 证据独立于 LTE 附着/AKA，也不决定受限 APN 的用户面授权。

## 8. 部署与信任边界

| 边界 | 说明 |
|---|---|
| 宿主端口 | 默认仅控制台 `18081`；直接 API `8081` 仅在显式启用并发布时开放 |
| 鉴权 | 可选共享 Bearer 令牌；空令牌意味着所有路由匿名访问 |
| 传输 | HTTP；令牌与数据在链路上未加密。使用可信 LAN 或 SSH 隧道/TLS 代理 |
| 浏览器 Origin | Host/Origin 校验降低 CSRF/DNS 重绑定风险，但不是鉴权；不信任转发的协议头 |
| 容器 | 现有 UHD/TUN/NAT/读卡器行为需要 `privileged: true` 与 `/dev/bus/usb`；不要与不可信工作负载共享 |
| 射频 | 在开发机构建/测试；射频操作仅在授权 SDR 主机上使用自有测试设备与屏蔽进行 |
| 数据 | `user_db.csv`、抓包与日志含敏感材料；限制权限且绝不发布 |

见 [../SECURITY.zh-CN.md](../SECURITY.zh-CN.md)、[WEB_UI.zh-CN.md](WEB_UI.zh-CN.md) 与
[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)。

## 9. 构建与供应链

- `deploy/docker/Dockerfile` 是规范的三阶段构建：带本地补丁（`third_party/srsran`）与
  CPU CTests 的固定版本 srsRAN core、Go + 内嵌控制台、运行时镜像。
  `Dockerfile.web-upgrade` 仅用于已确认完全相同的 2.1 core。`deploy/docker/entrypoint.sh`、
  `select-uhd-fpga.sh` 与固件目录共同构成运行时链路。
- 项目不新增管理数据库；唯一的持久产物是 `/data` 下的文件。发布自动化、digest 与证据
  规则见 [RELEASING.zh-CN.md](RELEASING.zh-CN.md)；第三方义务见 [../NOTICE.md](../NOTICE.md) 与
  [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。
