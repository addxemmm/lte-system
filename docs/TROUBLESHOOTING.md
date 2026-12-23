# Troubleshooting and FAQ / 故障排查与常见问题 — lte-system 2.1

Use read-only checks first. Never "fix" a fault by deleting volumes, flushing
host iptables or repeatedly restarting RF. Host commands run on the SDR server
only. 先做只读检查；不要用删卷、清空宿主防火墙或反复重启射频掩盖问题。

## 1. First-response checks / 第一步检查

```bash
# Host / 宿主机
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker inspect ltesystem --format '{{.Name}} {{.Config.Image}} {{.State.Status}} {{.State.Health.Status}}'
docker logs --tail 150 ltesystem
ss -ltnp '( sport = :18081 or sport = :8081 )'

# Container / 容器内
sudo docker exec ltesystem /usr/local/bin/lte-system --version
sudo docker exec ltesystem date -Is
sudo docker exec ltesystem ls -la /data /data/conf /data/log
sudo docker exec ltesystem tail -n 100 /data/log/srsLTE_epc.log
sudo docker exec ltesystem tail -n 100 /data/log/srsLTE_enb.log

# API (when direct API is exposed) / 接口检查（已开放时）
BASE=http://127.0.0.1:8081
curl -i -sS "$BASE/api/v1/cell"
curl -i -sS "$BASE/api/v1/health"
curl -sS http://127.0.0.1:18081/ui-config.json
```

`GET /api/v1/health` may probe SDR hardware; avoid it while another radio task
owns the USB device. `/ui-config.json` is public, secret-free and always
available on the console port. 另一任务占用 SDR 时避免硬件探测。

## 2. Symptom → check → action / 现象、检查与处理

### Ports, console and access / 端口、控制台与访问

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| `8081` connection refused | Direct API is disabled by default | Set `LTE_EXPOSE_API=true` (strict boolean) and expose port 8081. Bridge mode also requires `-f deploy/docker/docker-compose.test.yml`; host mode uses `LTE_LISTEN` without `ports`. / 独立 API 需显式启用并发布 |
| Console at `8080` fails | Current source default is `18081`; old Hub `2.1` image retains baked `8080` | Use `http://HOST:18081`; for the old image set `LTE_UI_LISTEN=0.0.0.0:18081` and mapping `18081:18081` / 对齐当前默认或旧镜像监听 |
| `LTE_UI_PORT` == `LTE_API_PORT` | Docker cannot publish two host ports on the same number | Use distinct host ports in test deployments / 测试双端口须不同 |
| Startup fails after env change | `LTE_EXPOSE_API` accepts only `true`/`false`; list/filter errors show fields | Fix the value; YAML parse errors intentionally hide scalar secrets; inspect effective config without printing secrets / 修正布尔值或 YAML |
| Console says `401` / gateway rejects | Token configured and not supplied/wrong | Enter the effective token in the console session dialog; API calls need `Authorization: Bearer TOKEN`. Clear both YAML `api_token` and environment `LTE_API_TOKEN` to disable authentication, then restart / 核对令牌来源 |
| Browser gets `403` on console mutations | Cross-origin request, wrong Host, or TLS-terminating proxy changes scheme | Access through `http://HOST:18081` on a literal IP/`localhost` (or `https` directly); add custom hostnames to YAML `ui_allowed_hosts`; do not trust spoofed forwarded headers. Validate TLS proxy behavior end to end / 核对同源、Host 与 TLS 代理 |
| Console gateway returns `404` for SIM/crack/capture/upload | By design: the same-origin gateway is restricted | Use the explicitly enabled direct API on `8081` with the same token / 受限路由需走完整 API |
| Service does not start after reboot | Compose policy is `restart: "no"` | Start the verified container manually (`docker start ltesystem`); the cell still needs an explicit start / 手动启动容器与小区 |

### Cell and radio / 小区与射频

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| `POST /cell` returns `409` | Cell running or transitioning | Inspect `/api/v1/cell`; wait or `DELETE /cell` first / 等待或停止 |
| `POST /cell` returns `422` | Invalid field; `data.errors` lists causes | Verify `band`, `apn`, `mcc`/`mnc`, `dns`, `ue_subnet` (`/24` RFC1918), `ue_access`, `apn_mismatch_policy`; request overrides saved profile / 查看字段错误 |
| `POST /cell` returns `503` | SDR missing/busy or dependency unavailable | Check `lsusb`, `uhd_find_devices` **only with cell stopped**, container logs, missing hardware permissions / 检查设备与占用 |
| Cell started but no network on phone | Wrong band, antenna, gain, PRB, SIM credentials or APN | Confirm phone supports band; check `tx_gain=80`, `rx_gain=40`, `n_prb=25` on VM USB; verify antennas on TX/RX and RX2, 1–3 m distance; check [SDR.md](SDR.md) / 检查频段、增益、PRB、天线与距离 |
| `No UHD Devices Found` / FPGA mismatch | USB2, weak power, wrong FPGA image | Use USB3 with adequate power; select `UHD_FPGA=compat` for BlackSDR clone, `stock` for genuine B210; do not mix images / 核对供电、USB3 与 FPGA |
| `Tx while waiting for EOB, timed out` | VM USB throughput limit | Lower `n_prb` to 25; check host load and USB passthrough; bare metal may use 50/100 after validation / 降低 PRB 并检查 USB |
| Phone discovers network slowly / intermittent loss | RF/paging/USB timing; do not assume one root cause | Inspect eNB/EPC logs (`UE Authentication Rejected`, paging, TCH), signal support and HS/USB behavior; see `AUDIT`, `RADIO_STABILITY` merged history in CHANGELOG / 按日志定位 |
| Cell fails at startup | Native eNB/EPC init failure | Read `/data/log/srsLTE_enb.log` and `srsLTE_epc.log`; rendered configs in `/data/conf` / 查看原生日志与渲染配置 |

### Handset attach, APN and Internet / 入网、APN 与上网

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| Attach fails / `UE Authentication Rejected` | SIM `Key`/`OPc`/IMSI mismatch with `user_db.csv`, or wrong PLMN | Verify with `pySim-read.py`; do not print keys; stop cell before editing subscriber DB; keep latest SQN / 核对卡与订户库，停站后再改 |
| Two phones interfere / one loses connection | Same IMSI used on two devices | Use a distinct IMSI per SIM; repeated attach replaces the subscriber context / 每台设备独立 IMSI |
| Explicit wrong APN rejected | Default `strict` policy | Expected. Use matching APN; `restricted` only after explicit opt-in and validation / 默认拒绝错误 APN |
| Restricted APN still cannot browse | Restricted bearer drops user-plane in both directions by design | This mode admits registration only; it is not Internet access. `ue_access=allow` does not lift it / 受限模式仅允许注册并丢弃用户面 |
| Attached, IP shown, domains fail | PCO DNS unreachable or uplink DNS filtering | Validate `dns` on the UE path; container DNS and handset PCO DNS differ; test IP vs domain separately; use `/diagnostics/connectivity` / 检查 PCO DNS 可达性 |
| IP reachable but no Internet | Upstream routing/NAT/DNS or fake-IP proxy behavior | Check `GET /api/v1/network`, `/diagnostics/connectivity` DNS/user-plane evidence, and upstream policy; one successful target does not prove every site / 分层验证，不用单点推断全部 |
| Phone shows no signal but could access by IP? | Not an LTE symptom description — separate radio vs DNS vs data | Follow layered checks; never tune RF from DNS evidence / 区分射频、DNS 与数据 |

### Subscribers, SIM and tools / 订户、写卡与工具

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| Subscriber/SIM mutation returns `409` | Cell is running/transitioning | `DELETE /api/v1/cell` first; changes are serialized with start / 先停站 |
| `POST /simcards` returns `503/50301` | No card reader detected | Normal if using pre-written cards; skip SIM programming / 无写卡器时正常 |
| `POST /simcards` returns `412` | Reader present but no card / precondition | Insert card, check PC/SC, retry / 检查卡与读卡器 |
| Reader not found | USB/pcscd/service issue | `docker exec ltesystem service pcscd restart`; `lsusb \| grep -iE "acr128|072f"`; `timeout 6 pcsc_scan -n` / 检查 PC/SC |
| ICCID write fails | Card type locks ICCID (e.g. `sysmoISIM-SJA2`, `testsim`) | Use `iccid:"auto"` to keep factory value per `configs/sim_profiles.yaml`; never force rewrite / 使用 auto 保留出厂值 |
| CSV replacement `422` | Malformed row / duplicate name or IMSI / invalid fields | Validate 10 columns, unique values, 15-digit IMSI, trailing empty line; keep backup; existing SQN is preserved, not rolled back / 校验 CSV 格式 |
| `captures/{id}` `404` | File not created yet or wrong id | Valid ids: `lte-data`, `s1ap`, `enb`, `epc`; start cell with capture enabled first / 核对 ID 与文件 |
| `diagnostics/connectivity` returns `429` | Another diagnostic running | Wait and retry; one diagnostic slot / 等待诊断槽 |
| Diagnostic shows incomplete capture | Live pcap may end with a partial record or change during scan | Do not infer absence from incomplete scan; stop cell or re-run deliberately; see [CAPTURE_INTEGRITY](CAPTURE_INTEGRITY_2026-09-07.md) / 不完整扫描不能推断不存在 |
| Explicit IMSI audit `412` | Reliable per-UE credential binding unavailable | Expected fail-closed boundary; no credentials or job side effects. Legacy empty-body flow remains with `ownership_verified=false` / 设计边界 |

### Timezone, data and operations / 时区、数据与运维

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| Profile/user data gone after Compose down | Volume removed with `down -v` or wrong project name | Resolve actual volume from container; never `down -v`; restore verified backup / 禁止删卷 |
| Restored old CSV breaks current users | SQN or key overwritten with stale data | Stop cell; restore atomically with verification; never overwrite newer SQN from backup / 保护最新 SQN |
| Backup/recovery needed | Before upgrade or risky change | Resolve `PROJECT` and actual `/data` volume, stop cell, archive `/data` with `tar`, record SHA-256; full commands in [DEPLOY.md](DEPLOY.md#4-识别并备份实际数据卷--resolve-and-back-up-the-actual-data-volume) |
| Web UI exact origin mismatch | TLS proxy or hostname not listed | Use literal IP/localhost or HTTPS; add hostname to `ui_allowed_hosts`; validate Origin end to end / 核对 Host/Origin |

## 3. Error codes / 错误码

| code | HTTP | Meaning / 含义 |
|---:|---:|---|
| 0 | 200/201/202 | Success / 成功 |
| 40001 | 400 | Invalid JSON/multipart / JSON 或表单错误 |
| 40101 | 401 | Bearer token missing or incorrect / 鉴权失败 |
| 40401 | 404 | Path or confirmed resource not found / 不存在 |
| 40501 | 405 | Method not allowed / 方法不允许 |
| 40901 | 409 | Lifecycle/resource/job conflict (e.g. cell running) / 状态冲突 |
| 41201 | 412 | Precondition unmet (hardware, dictionary, CHAP/capture, ownership) / 前置条件不足 |
| 41301 | 413 | Body/upload too large (default 8 MiB) / 超出上限 |
| 42901 | 429 | Diagnostic slot busy (`diagnostic_busy`) / 诊断忙 |
| 42201 | 422 | Field or subscriber CSV validation failure / 校验失败 |
| 42202 | 422 | Capture cannot be decoded reliably / 抓包不可解码 |
| 50001 | 500 | Internal/native failure or invalid existing subscriber DB / 内部错误 |
| 50301 | 503 | SDR/card reader unavailable / 硬件不可用 |
| 50302 | 503 | tshark or dependency unavailable / 依赖不可用 |

## 4. Logs and data evidence / 日志与数据证据

| Evidence / 证据 | Location / 位置 |
|---|---|
| Rendered start configs | `/data/conf/epc_run.conf`, `enb_run.conf`, `rr.conf` |
| Static radio configs | `/data/conf/sib.conf`, `rb.conf` |
| EPC/eNB logs | `/data/log/srsLTE_epc.log`, `/data/log/srsLTE_enb.log` |
| Captures | `/data/log/lte_data.pcap`, `srsLTE_enb.pcap`, `srsLTE_enb_s1ap.pcap`, `srsLTE_epc.pcap` |
| UE snapshot | `/data/log/ue-sessions.json`, `GET /api/v1/ues` |
| Subscriber DB (secret) | `/data/conf/user_db.csv` — never print/publish |
| Profile | `/data/last_start.json` |
| Kernel / USB | `journalctl -k --since '-15 min'` |

Never publish raw captures, subscriber CSV or keys. Redact logs and include
image digest/revision, exact Compose files, request IDs, band/APN parameters
(non-secret) and timestamp when reporting. 分享前脱敏。

## 5. Safe recovery / 安全恢复

1. Stop the cell before touching subscriber/SIM/network state or deployment.
2. Capture evidence first; keep a private copy off the server.
3. Resolve the real data volume from the running container and keep it mounted
   across replacement; never run `docker compose down -v` or volume prune.
4. On backup failure, restart the existing container; do not replace it.
5. Restore `data.tgz` only with the service stopped, after SHA-256 verification,
   and never downgrade newer SQNs.
6. Report unresolved issues with sanitized evidence and what was already tried.

## 6. FAQ / 常见问题

**Does the console work without exposing 8081? / 不开放 8081 能用控制台吗？**
Yes. It covers management reads and cell start/stop through the same-origin
gateway. SIM, subscriber writes, diagnostics trigger, captures and audit require
the direct API. 控制台仅覆盖只读管理与启停；其余接口需显式开放 8081。

**How do I disable authentication? / 如何关闭鉴权？**
Set YAML `api_token: ""` **and** ensure `LTE_API_TOKEN` is empty/unset, because
a non-empty environment token overrides YAML while an empty one does not clear
it. Restart the service. 两个来源都留空后重启。

**Why is the cell stopped after container restart? / 重建容器后小区为何停止？**
By design: automatic cell startup is forbidden. The profile persists and `{}`
restarts with the verified configuration. 容器与小区都需要显式启动。

**Why did `{}` fail with 422? / 为什么 `{}` 返回 422？**
No complete valid saved profile exists (fresh volume or malformed file). Start
once with explicit parameters or verify `/data/last_start.json`. 首次需完整参数。

**Why does the phone show an IP but web pages fail? / 有 IP 但打不开网页？**
Check PCO DNS reachability, APN policy (`strict` vs `restricted`), uplink
routing/NAT and `/diagnostics/connectivity`; IP presence is not Internet proof.
检查 PCO DNS、APN 策略与分层诊断。

**Why is my old `8081` client broken? / 旧客户端为何失效？**
The independent API is disabled and unpublished by default in 2.1. Enable it
explicitly and publish 8081; re-import the updated Postman collection. 2.1 默认
不启用独立 API，需要显式开放。

**Why does `/ues` show `state=stale`? / `/ues` 为何为 stale？**
The EPC snapshot is older than the freshness bound or mismatched run/PID/schema.
Inspect `srsLTE_epc.log`; do not infer "no UEs" from a stale snapshot. 快照过期或
归属不符，不等同于无 UE。

**Can I use SDR hardware concurrently with another project? / 能与其他项目共用 SDR 吗？**
One process must own the SDR at a time. Stop the other cell/job first; never
probe a busy radio. 同一 SDR 同时只能由一个任务占用。
