[English](USAGE.md) | [简体中文](USAGE.zh-CN.md)

# Operator's guide — lte-system 2.1

This guide describes day-to-day use of the Web console and `/api/v1` API:
access, start/stop, handset attach, multi-UE checks, SIM/subscriber management,
connectivity diagnostics, capture/audit boundaries and safe shutdown. Exact
payloads are in [API.md](API.md); host rules in [RULES.md](RULES.md).

> **Safety:** Only owned test SIMs/terminals, authorized frequencies and
> effective physical shielding when required. The lab has no PSTN/IMS or real
> emergency-calling service.

## 1. Access model

| Surface | Default | Reachable routes |
|---|---|---|
| Console | `http://HOST:18081` | Embedded pages, public `/ui-config.json`, limited same-origin `/api/v1` gateway (management reads + `GET/POST/DELETE /cell`) |
| Direct full API | Off; `http://HOST:8081/api/v1` only when `LTE_EXPOSE_API=true` | All 20 standard operations, Postman, uploads, captures, SIM, audit |
| Public metadata | `/ui-config.json` | Exactly `version`, `api_exposed`, `api_port`, `ui_port`, `auth_required` |

- The console gateway rejects crack, SIM, upload, subscriber mutation and
  capture routes with `404`. Use the explicitly enabled direct API for those.
  Gateway mutations require same-origin plus `X-LTE-UI: 1`; authentication is
  never injected by the server.
- Token precedence: non-empty `LTE_API_TOKEN` → YAML `api_token` → empty
  (anonymous). An empty environment value does not erase a YAML token. Clear
  both sources to disable authentication, then restart the service.
- A non-empty token protects every route and method, including health, upload,
  download and unknown paths, returning `401/40101` with `WWW-Authenticate:
  Bearer`. The console asks for the token in the session dialog and keeps it in
  current-page memory only; reload requires re-entry.
- Configuration is read at API startup, never hot-reloaded. Change private YAML
  or the environment, then restart the container/service.

## 2. Web console tour

Open `http://HOST:18081`. Header controls: language switch (Chinese/EN), theme,
refresh, connection indicator and **Session** token dialog. If anonymous mode
is active, the console connects without a token.

| Page | Main features |
|---|---|
| Overview | Cell state, current UE session count/distribution, UE network plan and topology, service readiness, quick links; separate caveats for configured vs observed state |
| Cell control | Live process view; start by reusing saved profile (`{}`), by loading/editing the saved profile, or by explicit complete parameters; type the confirmation keyword `确认` to start; stop cell with confirmation dialog; view last operation |
| UE devices | Current session snapshot: EMM/ECM, IP, requested/selected APN, access policy and reason, bearers; detail by IMSI; status when snapshot is missing/stale/disabled |
| Subscribers | Read-only searchable list of provisioned HSS rows and current registration state; no create/edit/delete/upload actions |
| Network diagnostics | Run one bounded read-only connectivity diagnostic manually; result sections registration, PDN, CHAP, user plane, DNS, network |
| Settings & help | Version/revision, auth/session state, theme/language and field guidance |

The console never starts the cell automatically; cell start/stop always shows
an explicit confirmation and exposes `request_id` for correlation.

## 3. Inspect before starting

```bash
BASE=http://127.0.0.1:8081/api/v1     # direct API (exposed)
AUTH=()                               # AUTH=(-H "Authorization: Bearer TOKEN") when enabled
curl -fsS "${AUTH[@]}" "$BASE/cell" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/profile" | jq .data
curl -fsS "${AUTH[@]}" "$BASE/subscribers?limit=50&offset=0" | jq .data
```

- `GET /cell` returns manager state (`epc`, `enb`, `pcap`, `running`), saved
  profile/start config and `network`/`resolved_network`. It does not probe or
  start anything.
- `GET /profile` returns `has_profile` and the saved startup profile used by
  `{}`. No subscriber data or secrets are embedded.
- `GET /subscribers` lists provisioned HSS rows; it is configuration, not an
  online list. Never print or publish the full `user_db.csv`.

## 4. Start and stop the cell

Only run while the cell is stopped. One request can take about 6–10 seconds.

### 4.1 Reuse the verified saved profile

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

`{}` inherits band, APN, DNS, gains, uplink and isolation policy from
`/data/last_start.json`; it is intended for daily starts and avoids overwriting
field DNS or network policy with examples. It fails with `422` if no complete
valid profile exists.

### 4.2 First install or intentional change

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

| Field | Notes |
|---|---|
| `band` | LTE band number supported by the radio; rendered into EARFCN/config |
| `apn` | Single configured APN; the UE must match it (case-insensitive) |
| `mcc`, `mnc` | PLMN identity; use test values that match SIM policy |
| `network` | Omitted/empty/`auto` resolves the current namespace default IPv4 uplink; or explicit container interface (`eth0` in bridge) |
| `dns` | Must be a UE-reachable IPv4 resolver; do not advertise Docker loopback |
| `ue_subnet` | RFC1918 `/24`, default `172.16.0.0/24`; `.1` is SGi, `.2`–`.254` for UEs |
| `ue_access` | `isolated` (default, blocks UE-to-UE) or `allow` |
| `apn_mismatch_policy` | `strict` default; `restricted` opt-in restricted bearer with bidirectional SPGW drop |
| `full_net_name`, `short_net_name` | Network display name sent in NITZ |
| `sdr` | `uhd`, `bladerf`, `zmq` or `auto` |
| `device_args` | Passed to `enb.conf`; `auto` + detected B210 injects VM-USB stabilising args; explicit values win |
| `tx_gain`, `rx_gain` | Default 80 / 40; raise gradually, don't max out |
| `n_prb` | Radio blocks; default 25 (5 MHz) on VM USB, 50/100 on bare metal only after validation |

Response codes: `200` started; `409` already running/transitioning; `422`
invalid field (see `data.errors`); `503` SDR unavailable or network setup failure.
If startup fails, check container logs before retrying; do not loop restarts.

### 4.3 Stop

```bash
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/cell"
```

Idempotent: returns `stopped:true` when stopping a running stack, `stopped:false`
when already stopped. Stop cleans only the Manager's processes and rules; it
does not stop the container itself.

## 5. Handset attach and multi-UE validation

1. Each SIM uses a **distinct IMSI** whose `Key`/`OPc` match `user_db.csv` and
   the card. Reusing one IMSI on two devices replaces the context; it is not
   two independent users.
2. Select the configured test network manually or automatically. Android's APN
   **Name** is only a local label; **APN** must equal the server APN. An
   explicitly incorrect APN is rejected in `strict` mode; an omitted APN uses
   the default; matching is case-insensitive.
3. After editing the APN, save/select it, disable Wi-Fi, enable cellular data
   and toggle airplane mode to build a new default bearer.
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
- `ues` never exposes RSRP/RSSI; do not infer signal strength from API fields.
- One EPC/eNB pair supports multiple UE contexts; the compiled limit is not a
  throughput guarantee. Provisioned subscriber count, core sessions, radio
  connections and working Internet connections are different counts. Open
  pages by domain on two handsets simultaneously for an end-to-end test.

## 6. Subscribers and SIM programming

All subscriber and SIM mutations require a **stopped** cell (`409` while
running); the manager serializes them with start. Back up the volume first.

### 6.1 Subscriber API

```bash
# Create (HTTP 201)
curl -fsS -X POST "${AUTH[@]}" "$BASE/subscribers" \
  -H 'Content-Type: application/json' \
  -d '{"name":"ue9","auth":"mil","imsi":"001010123456789",
       "key":"00112233445566778899aabbccddeeff","op_type":"opc",
       "opc":"63bfa50ee6523365ff14c1f45f88737d","amf":"8001",
       "sqn":"000000000001","qci":7,"ip_alloc":"dynamic"}'
# Update name/qci/ip_alloc only
curl -fsS -X PATCH "${AUTH[@]}" "$BASE/subscribers/001010123456789" \
  -H 'Content-Type: application/json' -d '{"name":"ue9b","qci":9}'
# Delete authorization row
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/subscribers/001010123456789"
# Bulk replace from CSV upload
curl -fsS -X POST "${AUTH[@]}" "$BASE/config/subscribers" \
  -F 'userdb=@user_db.csv'
```

- Responses never return Key, OP/OPc, AMF, SQN or hashes. `active` in a
  subscriber response means registered in the current complete snapshot, not
  Internet access; `null` means no safe current snapshot.
- `PATCH` cannot change `key/op/opc/op_type/auth/amf/sqn` (`422`); it will not
  roll back EPC SQN. Bulk replacement validates every 10-column row and
  unconditionally preserves the latest SQNs for existing IMSIs.
- `DELETE` removes the authorization row and returns `disconnected:false`; it
  does not disconnect an existing UE.
- CSV format: `Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc` with a
  trailing empty line; `Auth` is `mil`/`xor`; `IP_alloc` uses `dynamic` (existing
  static values remain readable but cannot be created/modified through the API).

### 6.2 SIM programming with a reader

Check whether a reader is detected. Without a reader, `/simcards` returns
`503/50301` — this is normal and attach is unaffected; skip this section.

```bash
# Minimal request; imsi required, remaining fields use server defaults
curl -fsS -X POST "${AUTH[@]}" "$BASE/simcards" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456780"}'
# Custom Ki/OPc/card
curl -fsS -X POST "${AUTH[@]}" "$BASE/simcards" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456781","ki":"00112233445566778899aabbccddeeff",
       "opc":"63bfa50ee6523365ff14c1f45f88737d","op_type":"opc",
       "auth":"mil","amf":"8000","qci":7,"iccid":"auto"}'
```

- Required: `imsi` (15 digits). Optional: `ki`, `op` or `opc` (mutually
  exclusive), `op_type`, `auth`, `amf`, `acc`, `adm`, `spn`, `sqn`, `qci`,
  `card`, `mcc`, `mnc`, `mnc3`, `iccid` (`"auto"` keeps factory ICCID).
- Card types are defined in `configs/sim_profiles.yaml`. `testsim` has a
  factory-preset Ki that cannot be changed and must match `user_db.csv`;
  `sysmoUSIM-SJS1` supports writing Ki/OPc and ICCID; `sysmoISIM-SJA2` forbids
  ICCID rewriting (`iccid_writable:false`), so use `iccid:"auto"`.
- On success the subscriber is appended to `user_db.csv`; existing rows/SQNs are
  not overwritten. The operation can take up to ~180 seconds.
- Verify read-back and CSV privately:

```bash
sudo docker exec ltesystem bash -c "cd /opt/pysim && python3 pySim-read.py -p 0" | grep IMSI
sudo docker exec ltesystem tail -n 2 /data/conf/user_db.csv
```

See [SIM.md](SIM.md) and [configs/README.md](../configs/README.md) for the
card-type table and reader troubleshooting (`pcscd`, `lsusb`, `pcsc_scan -n`).

## 7. Connectivity diagnostics

The console **Network diagnostics** page triggers the same request:

```bash
curl -fsS "${AUTH[@]}" "$BASE/diagnostics/connectivity" | jq .data
```

- It is read-only: does not stop/restart the cell, start captures, send probes,
  modify rules or return IMSI/CHAP credentials. It aggregates bounded evidence
  for `registration`, `pdn`, `chap`, `user_plane`, `dns` and `network`.
- Distinguish `not_collected`, missing `tshark`, timeouts, undecodable data and
  no observed handshake; `chap`/PAP is separate from LTE attach/AKA and an
  iPhone need not use CHAP. A missing CHAP observation does not mean attach
  failed.
- Only one diagnostic runs at a time; concurrent calls return `429/42901` with
  `diagnostic_busy`. `scan_complete=false` or partial capture means do not
  infer absence of evidence from an incomplete scan.
- `network.rule_present` only states configuration; `user_plane`/`dns` counts
  from bounded SGi samples are not complete session statistics. To verify
  actually working Internet, open pages by domain on the handset.

Recommended layered order for "attached but no Internet": radio/attach →
`/ues` APN policy and IP → `/diagnostics/connectivity` registration/PDN/DNS →
APN PCO DNS reachability → handset browser.

## 8. Capture and audit boundaries

Use the direct API only; the console gateway does not expose these routes.

```bash
# Download captures when present
curl -fsS "${AUTH[@]}" -o lte_data.pcap "$BASE/captures/lte-data"
curl -fsS "${AUTH[@]}" -o enb.pcap "$BASE/captures/enb"
curl -fsS "${AUTH[@]}" -o s1ap.pcap "$BASE/captures/s1ap"
curl -fsS "${AUTH[@]}" -o epc.pcap "$BASE/captures/epc"

# Replace dictionary for the next audit job
curl -fsS -X POST "${AUTH[@]}" "$BASE/config/wordlist" -F 'wordlist=@wordlist.list'

# Legacy capture-wide audit
curl -fsS -X POST "${AUTH[@]}" "$BASE/crack/jobs" \
  -H 'Content-Type: application/json' -d '{}'
curl -fsS "${AUTH[@]}" "$BASE/crack/result"
```

- Capture files live under `/data/log/`; a live S1AP/SGi file may end with a
  partial record. Diagnostics report `capture_incomplete`, bad format/DLT or an
  empty capture explicitly; never infer "no CHAP" from an incomplete scan.
- An empty-body `POST /crack/jobs` is the legacy capture-wide flow: first checks
  PAP without stopping the cell; otherwise requires a dictionary and may stop
  the cell for a CHAP job (`202`), always with `ownership_verified=false`.
- Explicit `{"imsi":"<15 digits>","confirm_ownership":true}` validates the
  subscriber: unknown IMSI `404`, database error `500`, and a known subscriber
  still returns `412` because reliable per-UE credential binding is
  unavailable; no credentials are returned and no cell/job side effect occurs.
  The explicit `?imsi=` form of `/crack/result` follows the same boundary.
- A dictionary miss (`no_password`) is not proof of a strong password.

## 9. Restricted APN policy

- `strict` (default, including old profiles without the field): explicit wrong
  APN is rejected while legitimate AKA/auth checks remain.
- `restricted` must be explicitly chosen after paired deployment, with the
  cell stopped and a valid profile. Request fields override the saved profile,
  so send only the intended override, for example
  `POST /cell {"apn_mismatch_policy":"restricted"}` (or include the field in a
  complete first-install request). Empty `{}` inherits the saved policy and
  never enables it silently; explicit `strict` switches back.
- In restricted mode, valid explicit APN mismatches that passed SIM/AKA checks
  receive a restricted default bearer; SPGW drops their user-plane traffic in
  both directions (including DNS, LAN, local services and peers). `ue_access=
  allow` does not lift the restriction.
- Registration, an IP, an active bearer or `apn_validated=false` policy fields
  are not proof of Internet access. Validate wrong-APN handset behavior and
  Internet separately on real devices.

## 10. Network, DNS and multi-UE resources

- `network: "auto"` resolves the default IPv4 route in the container namespace
  and records the resolved interface in `GET /cell` (`resolved_network`).
  Complex policy routing/ECMP is not covered.
- Container DNS and UE PCO DNS (`dns` in the start profile) are separate
  settings. Configure a resolver that is actually reachable from the UE path;
  `ip` reachable but domain failures usually indicate PCO DNS/resolver problems.
- The lifecycle manages scoped IPv4 forwarding, NAT and MSS rules for the UE
  pool. `ue_access=isolated` blocks UE-to-UE forwarding only; it is not a full
  Internet-only firewall and does not isolate UEs from host/EPC-local services.
- Lifecycle troubleshooting: `docker logs`, `journalctl -k` and the rendered
  `/data/conf` files show what was configured; only the Manager's own rules are
  cleaned on stop. Do not globally flush host iptables.

## 11. Data, shutdown and reboot

- Durable files are under `/data` (profile, subscriber CSV, rendered configs,
  logs, optional captures). The project has no management database.
- Stop the cell from the console or `DELETE /api/v1/cell` to stop wireless
  processes while keeping the UI/API online. To stop the whole system, verify
  the container name/ID and run `docker stop --timeout 210 ltesystem`; Web/API
  go offline but the container/image/volume remain.
- `restart: "no"`: after a host reboot, start the container manually after
  confirming configuration and volume mounts; the cell still does not start
  automatically.
- Never use `docker compose down -v`, `--remove-orphans` on a shared project or
  broad Docker pruning. Resolve the actual data volume from the existing
  container before backup; see [DEPLOY.md](DEPLOY.md) and [WEB_UI.md](WEB_UI.md).

## 12. Verification checklist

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
