[English](USAGE.md) | [简体中文](USAGE.zh-CN.md)

# 使用说明 — lte-system 2.1

本手册说明控制台与 `/api/v1` 的日常使用：访问、启停、终端入网、多终端检查、写卡与
订户、连通性诊断、抓包/审计边界及安全停止。完整字段以 [API.zh-CN.md](API.zh-CN.md) 为准；宿主机
规则见 [RULES.zh-CN.md](RULES.zh-CN.md)。

> **安全：** 仅限自有测试 SIM/终端、已授权频点，必要时采取有效物理屏蔽。实验网络不提供
> PSTN、IMS 或真实紧急呼叫服务。

## 1. 访问方式

| 入口 | 默认 | 可用能力 |
|---|---|---|
| 控制台 | `http://HOST:18081` | 内嵌页面、公开 `/ui-config.json`、受限同源 `/api/v1` 网关（管理只读 + `GET/POST/DELETE /cell`） |
| 直接完整 API | 关闭；仅 `LTE_EXPOSE_API=true` 时开放 `http://HOST:8081/api/v1` | 全部 20 个标准操作、Postman、上传、抓包、写卡与审计 |
| 公开元数据 | `/ui-config.json` | 仅 `version`、`api_exposed`、`api_port`、`ui_port`、`auth_required` 五个字段 |

- 控制台网关对 crack、写卡、上传、订户写操作与抓包路由返回 `404`。这些操作需使用显式
  启用的直接 API。网关变更操作要求同源及 `X-LTE-UI: 1`；服务端绝不注入鉴权令牌。
- 令牌优先级：非空 `LTE_API_TOKEN` → YAML `api_token` → 空（匿名）。空环境变量不会
  清除 YAML 令牌。要关闭鉴权，必须清空两个来源后重启服务。
- 非空令牌保护所有路由与方法，包括健康检查、上传、下载与未知路径，失败返回
  `401/40101` 与 `WWW-Authenticate: Bearer`。控制台在会话对话框中询问令牌，且仅保存在
  当前页面内存中；刷新后需重新输入。
- 配置只在 API 启动时读取，不会热加载。修改私有 YAML 或环境变量后，需重启容器/服务。

## 2. Web 控制台导览

打开 `http://HOST:18081`。页头控件包括：语言切换（中/EN）、主题、刷新、连接状态与
**访问会话**令牌对话框。匿名模式下控制台无需令牌自动连接。

| 页面 | 主要功能 |
|---|---|
| 概览 | 小区状态、当前 UE 会话数量/分布、UE 网络规划与拓扑、服务就绪度、快捷链接；分别说明已配置状态与实际观测状态 |
| 小区控制 | 实时进程视图；通过复用保存配置（`{}`）、加载/编辑保存配置或显式完整参数启动；输入 `确认` 后启动；带确认对话框停止小区；查看最近一次操作 |
| UE 设备 | 当前会话快照：EMM/ECM、IP、请求/选中 APN、访问策略及原因、承载；按 IMSI 查看详情；快照缺失/过期/禁用时显示对应状态 |
| 授权订户 | 可搜索的只读已配置 HSS 行与当前注册状态；不提供新建/编辑/删除/上传操作 |
| 网络诊断 | 手动运行一次有界只读连通性诊断；结果包含注册、PDN、CHAP、用户面、DNS 与网络各节 |
| 设置与帮助 | 版本/revision、鉴权/会话状态、主题/语言与字段说明 |

控制台绝不会自动启动小区；小区启停始终显示明确确认，并返回 `request_id` 用于关联。

## 3. 启动前检查

```bash
BASE=http://127.0.0.1:8081/api/v1     # 已开放的完整 API
AUTH=()                               # 启用鉴权时：AUTH=(-H "Authorization: Bearer TOKEN")
curl -fsS "${AUTH[@]}" "$BASE/cell" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/profile" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/subscribers?limit=50&offset=0" | jq .data
```

- `GET /cell` 返回管理器状态（`epc`、`enb`、`pcap`、`running`）、保存的配置/启动配置
  以及 `network`/`resolved_network`。它不探测也不启动任何东西。
- `GET /profile` 返回 `has_profile` 以及 `{}` 使用的已保存启动配置。其中不嵌入订户
  数据或密钥。
- `GET /subscribers` 列出已配置的 HSS 行；它是配置而非在线列表。绝不打印或发布完整
  `user_db.csv`。

## 4. 启停小区

仅在小区停止时启动。一次请求约需 6–10 秒。

### 4.1 复用已验证存档

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

`{}` 从 `/data/last_start.json` 继承频段、APN、DNS、增益、上行与隔离策略；适合日常
启动，可避免用示例值覆盖现场 DNS 或网络策略。若不存在完整有效的存档，返回 `422`。

### 4.2 首次安装或主动修改配置

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' \
  -d '{
    "band":"7","apn":"srsapn","mcc":"001","mnc":"01",
    "network":"auto","dns":"192.168.100.1",
    "ue_subnet":"172.16.0.0/24","ue_access":"isolated",
    "apn_mismatch_policy":"strict",
    "full_net_name":"MyLTE","short_net_name":"MyLTE"
  }'
```

| 字段 | 说明 |
|---|---|
| `band` | 射频支持的 LTE 频段号；渲染进 EARFCN/配置 |
| `apn` | 单一配置 APN；UE 必须与其匹配（不区分大小写） |
| `mcc`、`mnc` | PLMN 标识；使用与 SIM 策略匹配的测试值 |
| `network` | 省略/空/`auto` 解析当前命名空间默认 IPv4 上行接口；或显式容器接口（bridge 中为 `eth0`） |
| `dns` | 必须为手机可达的 IPv4 解析器；不要通告 Docker loopback |
| `ue_subnet` | RFC1918 `/24`，默认 `172.16.0.0/24`；`.1` 为 SGi，`.2`–`.254` 给 UE |
| `ue_access` | `isolated`（默认，阻止 UE 互访）或 `allow` |
| `apn_mismatch_policy` | 默认 `strict`；`restricted` 为显式启用的受限承载，SPGW 双向丢弃 |
| `full_net_name`、`short_net_name` | 通过 NITZ 下发的网络显示名 |
| `sdr` | `uhd`、`bladerf`、`zmq` 或 `auto` |
| `device_args` | 传给 `enb.conf`；`auto` 且检测到 B210 时注入 VM-USB 稳定参数；显式值优先 |
| `tx_gain`、`rx_gain` | 默认 80 / 40；逐步提高，不要直接拉满 |
| `n_prb` | 资源块；VM USB 默认 25（5 MHz），裸机经充分验证后才可用 50/100 |

响应码：`200` 已启动；`409` 已运行/切换中；`422` 字段非法（见 `data.errors`）；`503`
SDR 不可用或网络配置失败。若启动失败，先检查容器日志再重试；不要循环重启。

### 4.3 停止

```bash
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/cell"
```

幂等：停止运行中的栈时返回 `stopped:true`，已停止时返回 `stopped:false`。停止操作只
回收本管理器拥有的进程与规则，不会停止容器本身。

## 5. 手机入网与多终端验证

1. 每张 SIM 使用**独立 IMSI**，且其 `Key`/`OPc` 与 `user_db.csv` 和卡一致。两台设备
   复用同一 IMSI 会替换上下文，而不是两个独立用户。
2. 手动或自动选择配置的测试网络。Android 的 APN **Name** 只是本地标签；**APN** 必须
   等于服务端 APN。`strict` 模式下显式错误 APN 会被拒绝；未填写 APN 使用默认值；匹配
   不区分大小写。
3. 修改 APN 后保存/选中它，关闭 Wi-Fi，启用移动数据并切换飞行模式，以建立新的默认
   承载。
4. 用以下命令验证：

```bash
curl -fsS "${AUTH[@]}" "$BASE/ues" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/ues/001010123456789" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/diagnostics/connectivity" | jq .data
```

- `ues` 返回原子发布的快照。`state=current` 且 `cell_state=running` 表示快照新鲜、
  生产者一致；`registered + idle` 表示已附着但没有活跃无线连接，并非断开连接。
  `missing`、`stale`、`invalid` 或 `cell_stopped` 都不是权威的空 UE 列表。
- `ues` 绝不暴露 RSRP/RSSI；不要从 API 字段推断信号强度。
- 一组 EPC/eNB 支持多个 UE 上下文；编译上限不代表吞吐保证。已配置订户数、核心会话数、
  无线连接数与实际可用互联网连接数是不同概念。端到端测试时，在两台手机上同时按域名
  打开页面。

## 6. 订户与写卡

所有订户与写卡变更都要求小区处于**停止**状态（运行中返回 `409`）；管理器会将其与启动
串行化。修改前先备份卷。

### 6.1 订户接口

```bash
# 新增（HTTP 201）
curl -fsS -X POST "${AUTH[@]}" "$BASE/subscribers" \
  -H 'Content-Type: application/json' \
  -d '{"name":"ue9","auth":"mil","imsi":"001010123456789",
       "key":"00112233445566778899aabbccddeeff","op_type":"opc",
       "opc":"63bfa50ee6523365ff14c1f45f88737d","amf":"8001",
       "sqn":"000000000001","qci":7,"ip_alloc":"dynamic"}'
# 仅修改 name/qci/ip_alloc
curl -fsS -X PATCH "${AUTH[@]}" "$BASE/subscribers/001010123456789" \
  -H 'Content-Type: application/json' -d '{"name":"ue9b","qci":9}'
# 删除授权行
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/subscribers/001010123456789"
# 从 CSV 上传批量替换
curl -fsS -X POST "${AUTH[@]}" "$BASE/config/subscribers" \
  -F 'userdb=@user_db.csv'
```

- 响应绝不返回 Key、OP/OPc、AMF、SQN 或哈希。订户响应中的 `active` 表示在当前完整
  快照中已注册，不代表可上网；`null` 表示没有安全的当前快照。
- `PATCH` 不能修改 `key/op/opc/op_type/auth/amf/sqn`（`422`），也不会回滚 EPC SQN。
  批量替换会校验每一行 10 列数据，并始终保留既有 IMSI 的最新 SQN。
- `DELETE` 删除授权行并返回 `disconnected:false`；它不会断开已在线 UE。
- CSV 格式：`Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc`，末尾保留空行；
  `Auth` 为 `mil`/`xor`；`IP_alloc` 使用 `dynamic`（已有静态值仍可读取，但不能通过
  API 新建或修改）。

### 6.2 有写卡器时

确认是否检测到读卡器。无读卡器时 `/simcards` 返回 `503/50301`——这属正常现象，且不影响
入网；跳过本节。

```bash
# 最小请求；imsi 必填，其余字段使用服务端默认值
curl -fsS -X POST "${AUTH[@]}" "$BASE/simcards" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456780"}'
# 自定义 Ki/OPc/卡型
curl -fsS -X POST "${AUTH[@]}" "$BASE/simcards" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456781","ki":"00112233445566778899aabbccddeeff",
       "opc":"63bfa50ee6523365ff14c1f45f88737d","op_type":"opc",
       "auth":"mil","amf":"8000","qci":7,"iccid":"auto"}'
```

- 必填：`imsi`（15 位）。可选：`ki`、`op` 或 `opc`（互斥）、`op_type`、`auth`、`amf`、
  `acc`、`adm`、`spn`、`sqn`、`qci`、`card`、`mcc`、`mnc`、`mnc3`、`iccid`
  （`"auto"` 保留出厂 ICCID）。
- 卡型定义在 `configs/sim_profiles.yaml`。`testsim` 的 Ki 由出厂预设、不可修改，且必须
  与 `user_db.csv` 一致；`sysmoUSIM-SJS1` 支持写入 Ki/OPc 与 ICCID；
  `sysmoISIM-SJA2` 禁止重写 ICCID（`iccid_writable:false`），因此请使用
  `iccid:"auto"`。
- 成功后订户会追加到 `user_db.csv`；不会覆盖既有行/SQN。操作最长约 180 秒。
- 私下验证回读与 CSV：

```bash
sudo docker exec ltesystem bash -c "cd /opt/pysim && python3 pySim-read.py -p 0" | grep IMSI
sudo docker exec ltesystem tail -n 2 /data/conf/user_db.csv
```

卡型对照表与读卡器排障（`pcscd`、`lsusb`、`pcsc_scan -n`）见 [SIM.zh-CN.md](SIM.zh-CN.md) 与
[configs/README.zh-CN.md](../configs/README.zh-CN.md)。

## 7. 连通性诊断

控制台**网络诊断**页触发同一请求：

```bash
curl -fsS "${AUTH[@]}" "$BASE/diagnostics/connectivity" | jq .data
```

- 该操作只读：不停止/重启小区、不启动抓包、不发送探测、不修改规则，也不返回 IMSI/CHAP
  凭据。它汇总 `registration`、`pdn`、`chap`、`user_plane`、`dns` 与 `network` 的有界
  证据。
- 区分 `not_collected`、缺少 `tshark`、超时、不可解码数据与未观察到握手；`chap`/PAP
  与 LTE 附着/AKA 分离，iPhone 不一定使用 CHAP。缺少 CHAP 观测不代表附着失败。
- 同一时间只运行一个诊断；并发调用返回 `429/42901` 与 `diagnostic_busy`。
  `scan_complete=false` 或抓包不完整意味着不得依据不完整扫描推断证据不存在。
- `network.rule_present` 只表示配置状态；基于有界 SGi 采样的 `user_plane`/`dns` 计数
  不是完整会话统计。要验证实际可上网，请在手机按域名打开网页。

“已附着但无法上网”的推荐分层排查顺序：射频/附着 → `/ues` APN 策略与 IP →
`/diagnostics/connectivity` 注册/PDN/DNS → APN PCO DNS 可达性 → 手机浏览器。

## 8. 抓包与审计边界

仅使用直接 API；控制台网关不暴露这些路由。

```bash
# 存在时下载抓包
curl -fsS "${AUTH[@]}" -o lte_data.pcap "$BASE/captures/lte-data"
curl -fsS "${AUTH[@]}" -o enb.pcap "$BASE/captures/enb"
curl -fsS "${AUTH[@]}" -o s1ap.pcap "$BASE/captures/s1ap"
curl -fsS "${AUTH[@]}" -o epc.pcap "$BASE/captures/epc"

# 替换下次审计任务使用的字典
curl -fsS -X POST "${AUTH[@]}" "$BASE/config/wordlist" -F 'wordlist=@wordlist.list'

# 既有整包审计
curl -fsS -X POST "${AUTH[@]}" "$BASE/crack/jobs" \
  -H 'Content-Type: application/json' -d '{}'
curl -fsS "${AUTH[@]}" "$BASE/crack/result"
```

- 抓包文件位于 `/data/log/`；活跃 S1AP/SGi 文件末尾可能是不完整记录。诊断会显式报告
  `capture_incomplete`、格式/DLT 错误或空抓包；绝不要从不完整扫描推断“没有 CHAP”。
- 空请求体的 `POST /crack/jobs` 是既有整包流程：先在不停止小区的情况下检查 PAP；否则
  需要字典，并可能为 CHAP 任务停止小区（`202`），且始终带有
  `ownership_verified=false`。
- 显式 `{"imsi":"<15 digits>","confirm_ownership":true}` 会校验订户：未知 IMSI 返回
  `404`，数据库错误返回 `500`，而已知订户仍返回 `412`，因为缺少可靠的逐 UE 凭据绑定；
  不会返回凭据，也不会产生小区/任务副作用。`/crack/result` 的显式 `?imsi=` 形式遵循
  相同边界。
- 字典未命中（`no_password`）不能证明口令强度足够。

## 9. 受限 APN 策略

- `strict`（默认，包括没有该字段的旧配置）：显式错误 APN 被拒绝，同时保留正常的
  AKA/鉴权校验。
- `restricted` 必须在配套部署后显式选择，且要求小区停止并存在有效配置。请求字段会覆盖
  保存的配置，因此只发送预期的覆盖字段，例如
  `POST /cell {"apn_mismatch_policy":"restricted"}`（或在完整首次安装请求中包含该字段）。
  空 `{}` 继承保存的策略，绝不会静默启用；显式 `strict` 可切回。
- 受限模式下，通过 SIM/AKA 校验的有效显式 APN 不匹配会获得受限默认承载；SPGW 在双向
  丢弃其用户面流量（包括 DNS、LAN、本地服务与对端）。`ue_access=allow` 不会解除该限制。
- 注册、获得 IP、承载活跃或 `apn_validated=false` 策略字段都不是可上网的证明。需在
  真机上分别验证错误 APN 手机行为与互联网访问。

## 10. 网络、DNS 与多终端资源

- `network: "auto"` 解析容器命名空间的默认 IPv4 路由，并在 `GET /cell`
  （`resolved_network`）中记录解析出的接口。不覆盖复杂策略路由/ECMP。
- 容器 DNS 与 UE PCO DNS（启动配置中的 `dns`）是分开的设置。请配置从 UE 链路实际可达
  的解析器；IP 可达但域名失败通常表示 PCO DNS/解析器问题。
- 生命周期管理 UE 地址池的作用域 IPv4 转发、NAT 与 MSS 规则。`ue_access=isolated`
  只阻止 UE 之间的转发；它不是完整的仅互联网防火墙，也不会将 UE 与宿主机/EPC 本地服务
  隔离。
- 生命周期排障：`docker logs`、`journalctl -k` 与渲染后的 `/data/conf` 文件可显示实际
  配置；停止时只清理管理器自己的规则。不要全局清空宿主机 iptables。

## 11. 数据、停止与重启

- 持久文件位于 `/data`（配置、订户 CSV、渲染配置、日志、可选抓包）。项目没有管理
  数据库。
- 在控制台或通过 `DELETE /api/v1/cell` 停止小区，可在保持 UI/API 在线的同时停止无线
  进程。要停止整个系统，先核对容器名/ID，再执行
  `docker stop --timeout 210 ltesystem`；Web/API 会离线，但容器/镜像/卷保留。
- `restart: "no"`：宿主机重启后，确认配置与卷挂载后手动启动容器；小区仍不会自动启动。
- 绝不使用 `docker compose down -v`、共享项目上的 `--remove-orphans` 或大范围 Docker
  清理。备份前从现有容器解析真实数据卷；见 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 与
  [WEB_UI.zh-CN.md](WEB_UI.zh-CN.md)。

## 12. 验收核对

1. 访问：控制台 18081 可加载；`/ui-config.json` 含五个字段；可选直接 API 8081 仅在
   启用时开放；令牌规则已验证。
2. 安全：控制台网关拒绝未许可路由；浏览器令牌仅驻留内存；匿名模式仅限可信 LAN。
3. 启停：完整配置后可复用 `{}`；显式修改会持久化；运行中返回 `409`；停止幂等；重建
   后不自动启动。
4. UE：独立 IMSI、APN 处理（正确/省略/错误/受限）、`/ues` 快照新鲜度与策略字段；两台
   手机可按域名打开页面。
5. 诊断：同一时间仅一个、忙碌返回 `429`、缺失抓包与不完整扫描区别于失败；DNS/ICMP/DNS
   计数解读正确。
6. SIM/订户：仅停站变更、SQN 保留、响应不含密钥、有/无读卡器行为正确。
7. 审计边界：显式 IMSI 返回 `412`；空 body 既有流程带有 `ownership_verified=false`。

完整运维证据：[RULES.zh-CN.md](RULES.zh-CN.md)、[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)、[WEB_UI.zh-CN.md](WEB_UI.zh-CN.md)、
[SIM.zh-CN.md](SIM.zh-CN.md)、[SDR.zh-CN.md](SDR.zh-CN.md) 与 [TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md)。
