# Operator's guide / 使用说明 — lte-system 2.1

This guide describes day-to-day use of the Web console and `/api/v1` API:
access, start/stop, handset attach, multi-UE checks, SIM/subscriber management,
connectivity diagnostics, capture/audit boundaries and safe shutdown. Exact
payloads are in [API.md](API.md); host rules in [RULES.md](RULES.md).
本手册说明控制台与 `/api/v1` 的日常使用：访问、启停、终端入网、多终端检查、写卡与
订户、连通性诊断、抓包/审计边界及安全停止。字段以 [API.md](API.md) 为准。

> **Safety / 安全：** Only owned test SIMs/terminals, authorized frequencies and
> effective physical shielding when required. The lab has no PSTN/IMS or real
> emergency-calling service. 仅限自有测试设备与授权频点；实验网络不提供 PSTN、
> IMS 或真实紧急呼叫。

## 1. Access model / 访问方式

| Surface / 入口 | Default / 默认 | Reachable routes / 可用能力 |
|---|---|---|
| Console / 控制台 | `http://HOST:18081` | Embedded pages, public `/ui-config.json`, limited same-origin `/api/v1` gateway (management reads + `GET/POST/DELETE /cell`) / 页面、五字段元数据与受限同源网关 |
| Direct full API / 直接完整 API | Off; `http://HOST:8081/api/v1` only when `LTE_EXPOSE_API=true` | All 20 standard operations, Postman, uploads, captures, SIM, audit / 全部标准接口 |
| Public metadata / 公开元数据 | `/ui-config.json` | Exactly `version`, `api_exposed`, `api_port`, `ui_port`, `auth_required` / 仅五字段 |

- The console gateway rejects crack, SIM, upload, subscriber mutation and
  capture routes with `404`. Use the explicitly enabled direct API for those.
  Gateway mutations require same-origin plus `X-LTE-UI: 1`; authentication is
  never injected by the server. 控制台网关不代理写卡、抓包、破解或订户写接口。
- Token precedence: non-empty `LTE_API_TOKEN` → YAML `api_token` → empty
  (anonymous). An empty environment value does not erase a YAML token. Clear
  both sources to disable authentication, then restart the service.
  令牌优先级：非空环境变量 → YAML → 空值；空环境变量不会清除文件令牌。
- A non-empty token protects every route and method, including health, upload,
  download and unknown paths, returning `401/40101` with `WWW-Authenticate:
  Bearer`. The console asks for the token in the session dialog and keeps it in
  current-page memory only; reload requires re-entry.
  令牌启用后保护全部路由与方法，401 返回标准 challenge；浏览器令牌仅驻留内存。
- Configuration is read at API startup, never hot-reloaded. Change private YAML
  or the environment, then restart the container/service.
  配置只在启动时加载，修改后必须重启。

## 2. Web console tour / 控制台导览

Open `http://HOST:18081`. Header controls: language switch (中/EN), theme,
refresh, connection indicator and **访问会话** token dialog. If anonymous mode
is active, the console connects without a token.
打开 `http://HOST:18081`；页头提供语言、主题、刷新、连接状态与令牌对话框。开放模式
无需令牌自动连接。

| Page / 页面 | Main features / 主要功能 |
|---|---|
| 概览 Overview | Cell state, current UE session count/distribution, UE network plan and topology, service readiness, quick links; separate caveats for configured vs observed state / 状态、会话分布、网络计划、拓扑与服务就绪 |
| 小区控制 Cell control | Live process view; start by reusing saved profile (`{}`), by loading/editing the saved profile, or by explicit complete parameters; type **确认** to start; stop cell with confirmation dialog; view last operation / 启动与停止、查看进程与最近操作 |
| UE 设备 UE devices | Current session snapshot: EMM/ECM, IP, requested/selected APN, access policy and reason, bearers; detail by IMSI; status when snapshot is missing/stale/disabled / 当前 UE 会话与策略 |
| 授权订户 Subscribers | Read-only searchable list of provisioned HSS rows and current registration state; no create/edit/delete/upload actions / 只读订户列表 |
| 网络诊断 Network diagnostics | Run one bounded read-only connectivity diagnostic manually; result sections registration, PDN, CHAP, user plane, DNS, network / 手动运行只读诊断 |
| 设置与帮助 Settings & help | Version/revision, auth/session state, theme/language and field guidance / 版本、会话、外观与帮助 |

The console never starts the cell automatically; cell start/stop always shows
an explicit confirmation and exposes `request_id` for correlation.
控制台不会自动启动小区，启停操作均需明确确认并展示请求 ID。

## 3. Inspect before starting / 启动前检查

```bash
BASE=http://127.0.0.1:8081/api/v1     # direct API (exposed) / 已开放的完整 API
AUTH=()                               # AUTH=(-H "Authorization: Bearer TOKEN") when enabled
curl -fsS "${AUTH[@]}" "$BASE/cell" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/profile" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/subscribers?limit=50&offset=0" | jq .data
```

- `GET /cell` returns manager state (`epc`, `enb`, `pcap`, `running`), saved
  profile/start config and `network`/`resolved_network`. It does not probe or
  start anything.
  `GET /cell` 只返回管理状态与网络解析，不探测或启动。
- `GET /profile` returns `has_profile` and the saved startup profile used by
  `{}`. No subscriber data or secrets are embedded.
- `GET /subscribers` lists provisioned HSS rows; it is configuration, not an
  online list. Never print or publish the full `user_db.csv`.
  订户列表是配置而非在线状态，且 `user_db.csv` 含密钥。

## 4. Start and stop the cell / 启停小区

Only run while the cell is stopped. One request can take about 6–10 seconds.
仅在停止态启动，耗时约 6–10 秒。

### 4.1 Reuse the verified saved profile / 复用已验证存档

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

`{}` inherits band, APN, DNS, gains, uplink and isolation policy from
`/data/last_start.json`; it is intended for daily starts and avoids overwriting
field DNS or network policy with examples. It fails with `422` if no complete
valid profile exists.
`{}` 继承上次验证配置，适合日常启动；无有效存档时返回 422。

### 4.2 First installation / 修改网络配置 / First install or intentional change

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

| Field / 字段 | Notes / 说明 |
|---|---|
| `band` | LTE band number supported by the radio; rendered into EARFCN/config / 受支持的 LTE 频段 |
| `apn` | Single configured APN; the UE must match it (case-insensitive) / 单配置 APN |
| `mcc`, `mnc` | PLMN identity; use test values that match SIM policy / 测试 PLMN |
| `network` | Omitted/empty/`auto` resolves the current namespace default IPv4 uplink; or explicit container interface (`eth0` in bridge) / 自动解析或显式容器接口 |
| `dns` | Must be a UE-reachable IPv4 resolver; do not advertise Docker loopback / 手机可达 DNS |
| `ue_subnet` | RFC1918 `/24`, default `172.16.0.0/24`; `.1` is SGi, `.2`–`.254` for UEs / UE 私网段 |
| `ue_access` | `isolated` (default, blocks UE-to-UE) or `allow` / UE 间隔离或互访 |
| `apn_mismatch_policy` | `strict` default; `restricted` opt-in restricted bearer with bidirectional SPGW drop / APN 不匹配策略 |
| `full_net_name`, `short_net_name` | Network display name sent in NITZ / NITZ 显示名 |
| `sdr` | `uhd`, `bladerf`, `zmq` or `auto` / SDR 类型 |
| `device_args` | Passed to `enb.conf`; `auto` + detected B210 injects VM-USB stabilising args; explicit values win / 设备参数 |
| `tx_gain`, `rx_gain` | Default 80 / 40; raise gradually, don't max out / 增益，默认 80/40 |
| `n_prb` | Radio blocks; default 25 (5 MHz) on VM USB, 50/100 on bare metal only after validation / 资源块 |

Response codes: `200` started; `409` already running/transitioning; `422`
invalid field (see `data.errors`); `503` SDR unavailable or network setup failure.
If startup fails, check container logs before retrying; do not loop restarts.
启动失败先查日志，不要自动反复重试。

### 4.3 Stop / 停止

```bash
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/cell"
```

Idempotent: returns `stopped:true` when stopping a running stack, `stopped:false`
when already stopped. Stop cleans only the Manager's processes and rules; it
does not stop the container itself.
幂等停止；只回收本管理器的进程与规则，不停止容器。

## 5. Handset attach and multi-UE validation / 手机入网与多终端验证

1. Each SIM uses a **distinct IMSI** whose `Key`/`OPc` match `user_db.csv` and
   the card. Reusing one IMSI on two devices replaces the context; it is not
   two independent users.
   每张卡使用独立 IMSI，且认证材料与订户库一致；重复 IMSI 会替换上下文。
2. Select the configured test network manually or automatically. Android's APN
   **Name** is only a local label; **APN** must equal the server APN. An
   explicitly incorrect APN is rejected in `strict` mode; an omitted APN uses
   the default; matching is case-insensitive.
   手机 APN 字段必须匹配服务端；APN 显示名称不参与匹配。
3. After editing the APN, save/select it, disable Wi-Fi, enable cellular data
   and toggle airplane mode to build a new default bearer.
   修改 APN 后重新建立默认承载。
4. Verify with:

```bash
curl -fsS "${AUTH[@]}" "$BASE/ues" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/ues/001010123456789" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/diagnostics/connectivity" | jq .data
```

- `ues` returns an atomically published snapshot. `state=current` and
  `cell_state=running` mean the snapshot is fresh and the producer is
  consistent; `registered + idle` means attached with no active radio
  connection, not disconnection. `missing`, `stale`, `invalid` or `cell_stopped`
  are not an authoritative empty UE list.
  会话来自新鲜原子快照；缺失/过期/非法不等于“没有 UE”。
- `ues` never exposes RSRP/RSSI; do not infer signal strength from API fields.
- One EPC/eNB pair supports multiple UE contexts; the compiled limit is not a
  throughput guarantee. Provisioned subscriber count, core sessions, radio
  connections and working Internet connections are different counts. Open
  pages by domain on two handsets simultaneously for an end-to-end test.
  设备/会话/实际可上网数量不同；以两台手机同时按域名访问作为端到端验证。

## 6. Subscribers and SIM programming / 订户与写卡

All subscriber and SIM mutations require a **stopped** cell (`409` while
running); the manager serializes them with start. Back up the volume first.
订阅与写卡变更均须先停站，并与启动互斥；修改前备份。

### 6.1 Subscriber API / 订户接口

```bash
# Create / 新增 (HTTP 201)
curl -fsS -X POST "${AUTH[@]}" "$BASE/subscribers" \
  -H 'Content-Type: application/json' \
  -d '{"name":"ue9","auth":"mil","imsi":"001010123456789",
       "key":"00112233445566778899aabbccddeeff","op_type":"opc",
       "opc":"63bfa50ee6523365ff14c1f45f88737d","amf":"8001",
       "sqn":"000000000001","qci":7,"ip_alloc":"dynamic"}'
# Update name/qci/ip_alloc only / 仅修改可改字段
curl -fsS -X PATCH "${AUTH[@]}" "$BASE/subscribers/001010123456789" \
  -H 'Content-Type: application/json' -d '{"name":"ue9b","qci":9}'
# Delete authorization row / 删除授权行
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/subscribers/001010123456789"
# Bulk replace from CSV upload / 批量替换 CSV
curl -fsS -X POST "${AUTH[@]}" "$BASE/config/subscribers" \
  -F 'userdb=@user_db.csv'
```

- Responses never return Key, OP/OPc, AMF, SQN or hashes. `active` in a
  subscriber response means registered in the current complete snapshot, not
  Internet access; `null` means no safe current snapshot.
  响应不回显密钥；`active` 仅表示当前快照中的注册状态。
- `PATCH` cannot change `key/op/opc/op_type/auth/amf/sqn` (`422`); it will not
  roll back EPC SQN. Bulk replacement validates every 10-column row and
  unconditionally preserves the latest SQNs for existing IMSIs.
  `PATCH` 不改认证材料；批量替换保留既有 IMSI 的最新 SQN。
- `DELETE` removes the authorization row and returns `disconnected:false`; it
  does not disconnect an existing UE. 删除授权行不等于断开在线终端。
- CSV format: `Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc` with a
  trailing empty line; `Auth` is `mil`/`xor`; `IP_alloc` uses `dynamic` (existing
  static values remain readable but cannot be created/modified through the API).

### 6.2 SIM programming with a reader / 有写卡器时

Check whether a reader is detected. Without a reader, `/simcards` returns
`503/50301` — this is normal and attach is unaffected; skip this section.
无读卡器时跳过本节，503 属正常现象。

```bash
# Minimal request; imsi required, remaining fields use server defaults / 最小请求
curl -fsS -X POST "${AUTH[@]}" "$BASE/simcards" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456780"}'
# Custom Ki/OPc/card / 自定义参数
curl -fsS -X POST "${AUTH[@]}" "$BASE/simcards" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456781","ki":"00112233445566778899aabbccddeeff",
       "opc":"63bfa50ee6523365ff14c1f45f88737d","op_type":"opc",
       "auth":"mil","amf":"8000","qci":7,"iccid":"auto"}'
```

- Required: `imsi` (15 digits). Optional: `ki`, `op` or `opc` (mutually
  exclusive), `op_type`, `auth`, `amf`, `acc`, `adm`, `spn`, `sqn`, `qci`,
  `card`, `mcc`, `mnc`, `mnc3`, `iccid` (`"auto"` keeps factory ICCID).
  `imsi` 必填，其余可选；`op` 与 `opc` 互斥，`iccid:"auto"` 保留出厂值。
- Card types are defined in `configs/sim_profiles.yaml`. `testsim` has a
  factory-preset Ki that cannot be changed and must match `user_db.csv`;
  `sysmoUSIM-SJS1` supports writing Ki/OPc and ICCID; `sysmoISIM-SJA2` forbids
  ICCID rewriting (`iccid_writable:false`), so use `iccid:"auto"`.
  不同卡型写入能力不同，见卡型文件；`testsim` 的 Ki 由出厂决定。
- On success the subscriber is appended to `user_db.csv`; existing rows/SQNs are
  not overwritten. The operation can take up to ~180 seconds.
  成功后自动追加订户行并保留既有 SQN，最长约 180 秒。
- Verify read-back and CSV privately:

```bash
sudo docker exec ltesystem bash -c "cd /opt/pysim && python3 pySim-read.py -p 0" | grep IMSI
sudo docker exec ltesystem tail -n 2 /data/conf/user_db.csv
```

See [SIM.md](SIM.md) and [configs/README.md](../configs/README.md) for the
card-type table and reader troubleshooting (`pcscd`, `lsusb`, `pcsc_scan -n`).

## 7. Connectivity diagnostics / 连通性诊断

The console **网络诊断** page triggers the same request:

```bash
curl -fsS "${AUTH[@]}" "$BASE/diagnostics/connectivity" | jq .data
```

- It is read-only: does not stop/restart the cell, start captures, send probes,
  modify rules or return IMSI/CHAP credentials. It aggregates bounded evidence
  for `registration`, `pdn`, `chap`, `user_plane`, `dns` and `network`.
  只读聚合证据，不停止小区、不抓包、不发探测、不返回凭据。
- Distinguish `not_collected`, missing `tshark`, timeouts, undecodable data and
  no observed handshake; `chap`/PAP is separate from LTE attach/AKA and an
  iPhone need not use CHAP. A missing CHAP observation does not mean attach
  failed.
  未采集、缺少工具、超时、不可解码与未观察握手含义不同；CHAP 与附着分离。
- Only one diagnostic runs at a time; concurrent calls return `429/42901` with
  `diagnostic_busy`. `scan_complete=false` or partial capture means do not
  infer absence of evidence from an incomplete scan.
  并发诊断返回 429；不完整抓包不得推断“不存在”。
- `network.rule_present` only states configuration; `user_plane`/`dns` counts
  from bounded SGi samples are not complete session statistics. To verify
  actually working Internet, open pages by domain on the handset.
  规则存在或包计数不证明手机可上网，须真机按域名验证。

Recommended layered order for "attached but no Internet": radio/attach →
`/ues` APN policy and IP → `/diagnostics/connectivity` registration/PDN/DNS →
apt PCO DNS reachability → handset browser. 按层排查，不要直接改参数。

## 8. Capture and audit boundaries / 抓包与审计边界

Use the direct API only; the console gateway does not expose these routes.
仅通过显式启用的完整 API 使用。

```bash
# Download captures when present / 存在时下载
curl -fsS "${AUTH[@]}" -o lte_data.pcap "$BASE/captures/lte-data"
curl -fsS "${AUTH[@]}" -o enb.pcap "$BASE/captures/enb"
curl -fsS "${AUTH[@]}" -o s1ap.pcap "$BASE/captures/s1ap"
curl -fsS "${AUTH[@]}" -o epc.pcap "$BASE/captures/epc"

# Replace dictionary for the next audit job / 替换下次审计字典
curl -fsS -X POST "${AUTH[@]}" "$BASE/config/wordlist" -F 'wordlist=@wordlist.list'

# Legacy capture-wide audit / 既有整包审计
curl -fsS -X POST "${AUTH[@]}" "$BASE/crack/jobs" \
  -H 'Content-Type: application/json' -d '{}'
curl -fsS "${AUTH[@]}" "$BASE/crack/result"
```

- Capture files live under `/data/log/`; a live S1AP/SGi file may end with a
  partial record. Diagnostics report `capture_incomplete`, bad format/DLT or an
  empty capture explicitly; never infer "no CHAP" from an incomplete scan.
  活跃抓包末尾可能不完整；诊断会显式报告，不等于不存在认证。
- An empty-body `POST /crack/jobs` is the legacy capture-wide flow: first checks
  PAP without stopping the cell; otherwise requires a dictionary and may stop
  the cell for a CHAP job (`202`), always with `ownership_verified=false`.
- Explicit `{"imsi":"<15 digits>","confirm_ownership":true}` validates the
  subscriber: unknown IMSI `404`, database error `500`, and a known subscriber
  still returns `412` because reliable per-UE credential binding is
  unavailable; no credentials are returned and no cell/job side effect occurs.
  The explicit `?imsi=` form of `/crack/result` follows the same boundary.
  显式 IMSI 审计返回 412 且无副作用；不得把聚合上下文当成凭据归属。
- A dictionary miss (`no_password`) is not proof of a strong password.
  字典未命中不证明口令强度。

## 9. Restricted APN policy / 受限 APN 策略

- `strict` (default, including old profiles without the field): explicit wrong
  APN is rejected while legitimate AKA/auth checks remain.
  `strict` 为默认，显式错误 APN 被拒绝。
- `restricted` must be explicitly chosen after paired deployment, with the
  cell stopped and a valid profile. Request fields override the saved profile,
  so send only the intended override, for example
  `POST /cell {"apn_mismatch_policy":"restricted"}` (or include the field in a
  complete first-install request). Empty `{}` inherits the saved policy and
  never enables it silently; explicit `strict` switches back.
  `restricted` 需显式选择，空请求只继承存档，不会自动启用；显式 `strict` 可切回。
- In restricted mode, valid explicit APN mismatches that passed SIM/AKA checks
  receive a restricted default bearer; SPGW drops their user-plane traffic in
  both directions (including DNS, LAN, local services and peers). `ue_access=
  allow` does not lift the restriction.
  受限模式仅允许受限承载并在 SPGW 双向丢弃用户面。
- Registration, an IP, an active bearer or `apn_validated=false` policy fields
  are not proof of Internet access. Validate wrong-APN handset behavior and
  Internet separately on real devices.
  注册、IP 或承载活跃不等于可上网，需真机单独验收。

## 10. Network, DNS and multi-UE resources / 网络、DNS 与多终端

- `network: "auto"` resolves the default IPv4 route in the container namespace
  and records the resolved interface in `GET /cell` (`resolved_network`).
  Complex policy routing/ECMP is not covered.
  `auto` 仅按主路由表解析，不覆盖复杂策略路由。
- Container DNS and UE PCO DNS (`dns` in the start profile) are separate
  settings. Configure a resolver that is actually reachable from the UE path;
  `ip` reachable but domain failures usually indicate PCO DNS/resolver problems.
  容器 DNS 与手机 PCO DNS 分开；域名失败优先查 PCO DNS。
- The lifecycle manages scoped IPv4 forwarding, NAT and MSS rules for the UE
  pool. `ue_access=isolated` blocks UE-to-UE forwarding only; it is not a full
  Internet-only firewall and does not isolate UEs from host/EPC-local services.
  隔离策略只限制 UE 互访，不是完整边界防火墙。
- Lifecycle troubleshooting: `docker logs`, `journalctl -k` and the rendered
  `/data/conf` files show what was configured; only the Manager's own rules are
  cleaned on stop. Do not globally flush host iptables.

## 11. Data, shutdown and reboot / 数据、停止与重启

- Durable files are under `/data` (profile, subscriber CSV, rendered configs,
  logs, optional captures). The project has no management database.
- Stop the cell from the console or `DELETE /api/v1/cell` to stop wireless
  processes while keeping the UI/API online. To stop the whole system, verify
  the container name/ID and run `docker stop --timeout 210 ltesystem`; Web/API
  go offline but the container/image/volume remain.
  停止小区保留管理面；停止整个系统需核对容器后 `docker stop --timeout 210`。
- `restart: "no"`: after a host reboot, start the container manually after
  confirming configuration and volume mounts; the cell still does not start
  automatically. 重启后需手动启动容器，小区仍不自动启动。
- Never use `docker compose down -v`, `--remove-orphans` on a shared project or
  broad Docker pruning. Resolve the actual data volume from the existing
  container before backup; see [DEPLOY.md](DEPLOY.md) and [WEB_UI.md](WEB_UI.md).

## 12. Verification checklist / 验收核对

1. Access: console 18081 loads; `/ui-config.json` has five fields; optional
   direct API 8081 only when enabled; token rules verified.
2. Security: console gateway rejects non-permitted routes; browser token is
   memory-only; anonymous mode limited to trusted LAN.
3. Start/stop: `{}` reuse after a complete profile; explicit change persisted;
   `409` while running; stop idempotent; no auto start after recreate.
4. UE: distinct IMSIs, APN handling (correct / omitted / wrong / restricted),
   `/ues` snapshot freshness and policy fields; two handsets open pages by
   domain.
5. Diagnostics: one-at-a-time, busy `429`, missing captures and incomplete
   scans distinct from failure; DNS/ICMP/DNS counts interpreted correctly.
6. SIM/subscribers: stop-only mutation gates, SQN preservation, no secrets in
   responses, reader/no-reader behavior.
7. Audit boundaries: explicit IMSI returns `412`; empty-body legacy flow has
   `ownership_verified=false`.

Full operational evidence: [RULES.md](RULES.md), [DEPLOY.md](DEPLOY.md),
[WEB_UI.md](WEB_UI.md), [SIM.md](SIM.md), [SDR.md](SDR.md) and
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).
