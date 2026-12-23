[English](TROUBLESHOOTING.md) | [简体中文](TROUBLESHOOTING.zh-CN.md)

# 故障排查与常见问题 — lte-system 2.1

先做只读检查；不要用删卷、清空宿主机 iptables 或反复重启射频来“解决”问题。宿主命令
仅在 SDR 服务器执行。

## 1. 第一步检查

```bash
# 宿主机
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker inspect ltesystem --format '{{.Name}} {{.Config.Image}} {{.State.Status}} {{.State.Health.Status}}'
docker logs --tail 150 ltesystem
ss -ltnp '( sport = :18081 or sport = :8081 )'

# 容器内
sudo docker exec ltesystem /usr/local/bin/lte-system --version
sudo docker exec ltesystem date -Is
sudo docker exec ltesystem ls -la /data /data/conf /data/log
sudo docker exec ltesystem tail -n 100 /data/log/srsLTE_epc.log
sudo docker exec ltesystem tail -n 100 /data/log/srsLTE_enb.log

# 接口检查（已开放直接 API 时）
BASE=http://127.0.0.1:8081
curl -i -sS "$BASE/api/v1/cell"
curl -i -sS "$BASE/api/v1/health"
curl -sS http://127.0.0.1:18081/ui-config.json
```

`GET /api/v1/health` 可能探测 SDR 硬件；另一射频任务占用 USB 设备时请避免调用。
`/ui-config.json` 是公开、不含密钥且始终在控制台端口可用的接口。

## 2. 现象 → 检查 → 处理

### 端口、控制台与访问

| 现象 | 原因 | 处理 |
|---|---|---|
| `8081` 连接被拒绝 | 直接 API 默认关闭 | 设置 `LTE_EXPOSE_API=true`（严格布尔值）并发布 8081 端口。bridge 模式还需 `-f deploy/docker/docker-compose.test.yml`；host 模式使用 `LTE_LISTEN`，无 `ports`。 |
| 控制台 `8080` 无法访问 | 当前源码默认 `18081`；旧版 Hub `2.1` 镜像保留内置 `8080` | 使用 `http://HOST:18081`；旧镜像请设置 `LTE_UI_LISTEN=0.0.0.0:18081` 并映射 `18081:18081` |
| `LTE_UI_PORT` == `LTE_API_PORT` | Docker 无法将两个宿主端口发布到同一端口号 | 测试部署使用不同的宿主端口 |
| 修改环境变量后启动失败 | `LTE_EXPOSE_API` 只接受 `true`/`false`；列表/过滤类错误会显示字段 | 修正该值；YAML 解析错误会刻意隐藏标量密钥；检查生效配置时不要打印密钥 |
| 控制台提示 `401` / 网关拒绝 | 已配置令牌但未提供或提供错误 | 在控制台会话对话框输入有效令牌；API 调用需 `Authorization: Bearer TOKEN`。同时清空 YAML `api_token` 与环境变量 `LTE_API_TOKEN` 以关闭鉴权，然后重启 |
| 浏览器在控制台变更操作收到 `403` | 跨源请求、Host 错误，或 TLS 终止代理改变了 scheme | 通过字面 IP/`localhost` 的 `http://HOST:18081`（或直接 `https`）访问；将自定义主机名加入 YAML `ui_allowed_hosts`；不要信任伪造的转发头。端到端验证 TLS 代理行为 |
| 控制台网关对写卡/crack/抓包/上传返回 `404` | 设计如此：同源网关受限 | 使用显式启用的 `8081` 直接 API，并携带同一令牌 |
| 重启后服务未启动 | Compose 策略为 `restart: "no"` | 手动启动已验证的容器（`docker start ltesystem`）；小区仍需显式启动 |

### 小区与射频

| 现象 | 原因 | 处理 |
|---|---|---|
| `POST /cell` 返回 `409` | 小区运行中或切换中 | 检查 `/api/v1/cell`；等待或先 `DELETE /cell` |
| `POST /cell` 返回 `422` | 字段非法；`data.errors` 列出原因 | 校验 `band`、`apn`、`mcc`/`mnc`、`dns`、`ue_subnet`（`/24` RFC1918）、`ue_access`、`apn_mismatch_policy`；请求字段覆盖保存的 profile |
| `POST /cell` 返回 `503` | SDR 缺失/忙碌或依赖不可用 | 仅在**小区已停止**时检查 `lsusb`、`uhd_find_devices`，查看容器日志与硬件权限缺失 |
| 小区已启动但手机找不到网络 | 频段、天线、增益、PRB、SIM 凭据或 APN 错误 | 确认手机支持该频段；检查 `tx_gain=80`、`rx_gain=40`、VM USB 上 `n_prb=25`；确认天线接在 TX/RX 与 RX2、距离 1–3 m；见 [SDR.zh-CN.md](SDR.zh-CN.md) |
| `No UHD Devices Found` / FPGA 不匹配 | USB2、供电不足、FPGA 镜像错误 | 使用 USB3 并保证充足供电；BlackSDR 兼容板选择 `UHD_FPGA=compat`，正版 B210 选择 `stock`；不要混用镜像 |
| `Tx while waiting for EOB, timed out` | VM USB 吞吐限制 | 将 `n_prb` 降至 25；检查宿主机负载与 USB 直通；裸机经验证后可用 50/100 |
| 手机搜网缓慢 / 间歇性掉线 | 射频/寻呼/USB 时序问题；不要假设单一根因 | 检查 eNB/EPC 日志（`UE Authentication Rejected`、寻呼、TCH）、信号支持与 HS/USB 行为；见 CHANGELOG 中 `AUDIT`、`RADIO_STABILITY` 的合并历史 |
| 小区启动失败 | 原生 eNB/EPC 初始化失败 | 读取 `/data/log/srsLTE_enb.log` 与 `srsLTE_epc.log`；渲染配置位于 `/data/conf` |

### 入网、APN 与上网

| 现象 | 原因 | 处理 |
|---|---|---|
| 附着失败 / `UE Authentication Rejected` | SIM 的 `Key`/`OPc`/IMSI 与 `user_db.csv` 不匹配，或 PLMN 错误 | 用 `pySim-read.py` 校验；不要打印密钥；修改订户库前先停止小区；保留最新 SQN |
| 两台手机相互干扰 / 其中一台掉线 | 两台设备使用同一 IMSI | 每张 SIM 使用独立 IMSI；重复附着会替换订户上下文 |
| 显式错误 APN 被拒绝 | 默认 `strict` 策略 | 预期行为。使用匹配的 APN；仅在显式启用并验证后使用 `restricted` |
| 受限 APN 仍无法浏览 | 受限承载按设计在双向丢弃用户面 | 该模式只允许注册，不是互联网访问。`ue_access=allow` 不会解除限制 |
| 已附着、有 IP，但域名失败 | PCO DNS 不可达或上行 DNS 过滤 | 校验 UE 链路上的 `dns`；容器 DNS 与手机 PCO DNS 不同；分别测试 IP 与域名；使用 `/diagnostics/connectivity` |
| IP 可达但无法上网 | 上游路由/NAT/DNS 或 fake-IP 代理行为 | 检查 `GET /api/v1/network`、`/diagnostics/connectivity` 的 DNS/用户面证据与上游策略；单个目标成功不能证明所有站点 |
| 手机无信号但可用 IP 访问？ | 这不是 LTE 现象描述——需区分射频、DNS 与数据 | 按层排查；绝不要依据 DNS 证据调整射频 |

### 订户、写卡与工具

| 现象 | 原因 | 处理 |
|---|---|---|
| 订户/SIM 变更返回 `409` | 小区运行中/切换中 | 先 `DELETE /api/v1/cell`；变更与启动串行化 |
| `POST /simcards` 返回 `503/50301` | 未检测到读卡器 | 使用已写好卡时属正常；跳过写卡 |
| `POST /simcards` 返回 `412` | 有读卡器但无卡 / 前置条件不足 | 插入卡，检查 PC/SC，重试 |
| 找不到读卡器 | USB/pcscd/服务问题 | `docker exec ltesystem service pcscd restart`；`lsusb \| grep -iE "acr128|072f"`；`timeout 6 pcsc_scan -n` |
| ICCID 写入失败 | 卡型锁定 ICCID（如 `sysmoISIM-SJA2`、`testsim`） | 按 `configs/sim_profiles.yaml` 使用 `iccid:"auto"` 保留出厂值；绝不强制重写 |
| CSV 替换 `422` | 行格式错误 / name 或 IMSI 重复 / 字段非法 | 校验 10 列、值唯一、15 位 IMSI、末尾空行；保留备份；既有 SQN 会被保留而不会回滚 |
| `captures/{id}` `404` | 文件尚未生成或 id 错误 | 有效 id：`lte-data`、`s1ap`、`enb`、`epc`；先以启用抓包的方式启动小区 |
| `diagnostics/connectivity` 返回 `429` | 另一个诊断正在运行 | 等待后重试；只有一个诊断槽 |
| 诊断显示抓包不完整 | 活跃 pcap 末尾可能有部分记录，或扫描期间文件变化 | 不完整扫描不能推断不存在；停止小区或有意重跑；见 [CAPTURE_INTEGRITY](CAPTURE_INTEGRITY_2026-09-07.md) |
| 显式 IMSI 审计 `412` | 缺少可靠的逐 UE 凭据绑定 | 预期中的 fail-closed 边界；不返回凭据，也不产生任务副作用。空 body 旧流程保持 `ownership_verified=false` |

### 时区、数据与运维

| 现象 | 原因 | 处理 |
|---|---|---|
| Compose down 后配置/用户数据丢失 | 使用 `down -v` 删除卷，或项目名错误 | 从容器解析真实卷名；绝不使用 `down -v`；用已验证的备份恢复 |
| 恢复旧 CSV 导致当前用户异常 | SQN 或密钥被旧数据覆盖 | 停止小区；校验后原子恢复；绝不用备份覆盖更新的 SQN |
| 需要备份/恢复 | 升级或高风险变更前 | 解析 `PROJECT` 与实际 `/data` 卷，停止小区，用 `tar` 归档 `/data`，记录 SHA-256；完整命令见 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md#4-识别并备份实际数据卷) |
| Web UI 精确 origin 不匹配 | TLS 代理或主机名未列出 | 使用字面 IP/localhost 或 HTTPS；将主机名加入 `ui_allowed_hosts`；端到端验证 Origin |

## 3. 错误码

| code | HTTP | 含义 |
|---:|---:|---|
| 0 | 200/201/202 | 成功 |
| 40001 | 400 | JSON/表单非法 |
| 40101 | 401 | Bearer 令牌缺失或错误 |
| 40401 | 404 | 路径或已确认资源不存在 |
| 40501 | 405 | 方法不允许 |
| 40901 | 409 | 生命周期/资源/任务冲突（如小区运行中） |
| 41201 | 412 | 前置条件不足（硬件、字典、CHAP/抓包、归属） |
| 41301 | 413 | 请求体/上传过大（默认 8 MiB） |
| 42901 | 429 | 诊断槽忙（`diagnostic_busy`） |
| 42201 | 422 | 字段或订户 CSV 校验失败 |
| 42202 | 422 | 抓包无法可靠解码 |
| 50001 | 500 | 内部/原生失败或现有订户库非法 |
| 50301 | 503 | SDR/读卡器不可用 |
| 50302 | 503 | tshark 或依赖不可用 |

## 4. 日志与数据证据

| 证据 | 位置 |
|---|---|
| 渲染后的启动配置 | `/data/conf/epc_run.conf`、`enb_run.conf`、`rr.conf` |
| 静态射频配置 | `/data/conf/sib.conf`、`rb.conf` |
| EPC/eNB 日志 | `/data/log/srsLTE_epc.log`、`/data/log/srsLTE_enb.log` |
| 抓包 | `/data/log/lte_data.pcap`、`srsLTE_enb.pcap`、`srsLTE_enb_s1ap.pcap`、`srsLTE_epc.pcap` |
| UE 快照 | `/data/log/ue-sessions.json`、`GET /api/v1/ues` |
| 订户库（密钥） | `/data/conf/user_db.csv`——绝不打印/发布 |
| 配置 | `/data/last_start.json` |
| 内核 / USB | `journalctl -k --since '-15 min'` |

绝不发布原始抓包、订户 CSV 或密钥。报告时请对日志脱敏，并附镜像 digest/revision、精确的
Compose 文件、请求 ID、频段/APN 参数（非密钥）与时间戳。

## 5. 安全恢复

1. 在触碰订户/SIM/网络状态或部署前，先停止小区。
2. 先保存证据；在服务器之外保留一份私有副本。
3. 从运行中的容器解析真实数据卷，并在替换期间保持其挂载；绝不运行
   `docker compose down -v` 或卷清理。
4. 备份失败时，重启现有容器；不要替换它。
5. 仅在服务停止且完成 SHA-256 校验后恢复 `data.tgz`，绝不降级更新的 SQN。
6. 报告未解决的问题时，附脱敏证据与已尝试过的步骤。

## 6. 常见问题

**不开放 8081 能用控制台吗？**
能。控制台通过同源网关覆盖管理只读与小区启停。写卡、订户写操作、诊断触发、抓包与审计
需要直接 API。

**如何关闭鉴权？**
设置 YAML `api_token: ""` **并**确保 `LTE_API_TOKEN` 为空/未设置，因为非空环境令牌会
覆盖 YAML，而空值不会清除它。随后重启服务。

**重建容器后小区为何停止？**
设计如此：禁止自动启动小区。配置会持久化，`{}` 可用已验证配置重新启动。

**为什么 `{}` 返回 422？**
不存在完整有效的保存配置（全新数据卷或文件损坏）。先用显式参数启动一次，或检查
`/data/last_start.json`。

**手机显示有 IP 但打不开网页？**
检查 PCO DNS 可达性、APN 策略（`strict` 与 `restricted`）、上行路由/NAT 与
`/diagnostics/connectivity`；有 IP 不等于能上网。

**旧 `8081` 客户端为何失效？**
2.1 默认关闭且不发布独立 API。需显式启用并发布 8081；重新导入更新后的 Postman 集合。

**`/ues` 为何显示 `state=stale`？**
EPC 快照超过新鲜度上限，或 run/PID/schema 不匹配。检查 `srsLTE_epc.log`；不要从过期
快照推断“没有 UE”。

**能与其他项目共用 SDR 硬件吗？**
同一时间只能有一个进程拥有 SDR。先停止其他小区/任务；绝不要探测忙碌的射频设备。
