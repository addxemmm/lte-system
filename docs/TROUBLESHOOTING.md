[English](TROUBLESHOOTING.md) | [简体中文](TROUBLESHOOTING.zh-CN.md)

# Troubleshooting and FAQ — lte-system 2.1

Use read-only checks first. Never "fix" a fault by deleting volumes, flushing
host iptables or repeatedly restarting RF. Host commands run on the SDR server
only.

## 1. First-response checks

```bash
# Host
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker inspect ltesystem --format '{{.Name}} {{.Config.Image}} {{.State.Status}} {{.State.Health.Status}}'
docker logs --tail 150 ltesystem
ss -ltnp '( sport = :18081 or sport = :8081 )'

# Container
sudo docker exec ltesystem /usr/local/bin/lte-system --version
sudo docker exec ltesystem date -Is
sudo docker exec ltesystem ls -la /data /data/conf /data/log
sudo docker exec ltesystem tail -n 100 /data/log/srsLTE_epc.log
sudo docker exec ltesystem tail -n 100 /data/log/srsLTE_enb.log

# API (when direct API is exposed)
BASE=http://127.0.0.1:8081
curl -i -sS "$BASE/api/v1/cell"
curl -i -sS "$BASE/api/v1/health"
curl -sS http://127.0.0.1:18081/ui-config.json
```

`GET /api/v1/health` may probe SDR hardware; avoid it while another radio task
owns the USB device. `/ui-config.json` is public, secret-free and always
available on the console port.

## 2. Symptom → check → action

### Ports, console and access

| Symptom | Cause | Action |
|---|---|---|
| `8081` connection refused | Direct API is disabled by default | Set `LTE_EXPOSE_API=true` (strict boolean) and expose port 8081. Bridge mode also requires `-f deploy/docker/docker-compose.test.yml`; host mode uses `LTE_LISTEN` without `ports`. |
| Console at `8080` fails | Current source default is `18081`; old Hub `2.1` image retains baked `8080` | Use `http://HOST:18081`; for the old image set `LTE_UI_LISTEN=0.0.0.0:18081` and mapping `18081:18081` |
| `LTE_UI_PORT` == `LTE_API_PORT` | Docker cannot publish two host ports on the same number | Use distinct host ports in test deployments |
| Startup fails after env change | `LTE_EXPOSE_API` accepts only `true`/`false`; list/filter errors show fields | Fix the value; YAML parse errors intentionally hide scalar secrets; inspect effective config without printing secrets |
| Console says `401` / gateway rejects | Token configured and not supplied/wrong | Enter the effective token in the console session dialog; API calls need `Authorization: Bearer TOKEN`. Clear both YAML `api_token` and environment `LTE_API_TOKEN` to disable authentication, then restart |
| Browser gets `403` on console mutations | Cross-origin request, wrong Host, or TLS-terminating proxy changes scheme | Access through `http://HOST:18081` on a literal IP/`localhost` (or `https` directly); add custom hostnames to YAML `ui_allowed_hosts`; do not trust spoofed forwarded headers. Validate TLS proxy behavior end to end |
| Console gateway returns `404` for SIM/crack/capture/upload | By design: the same-origin gateway is restricted | Use the explicitly enabled direct API on `8081` with the same token |
| Service does not start after reboot | Compose policy is `restart: "no"` | Start the verified container manually (`docker start ltesystem`); the cell still needs an explicit start |

### Cell and radio

| Symptom | Cause | Action |
|---|---|---|
| `POST /cell` returns `409` | Cell running or transitioning | Inspect `/api/v1/cell`; wait or `DELETE /cell` first |
| `POST /cell` returns `422` | Invalid field; `data.errors` lists causes | Verify `band`, `apn`, `mcc`/`mnc`, `dns`, `ue_subnet` (`/24` RFC1918), `ue_access`, `apn_mismatch_policy`; request overrides saved profile |
| `POST /cell` returns `503` | SDR missing/busy or dependency unavailable | Check `lsusb`, `uhd_find_devices` **only with cell stopped**, container logs, missing hardware permissions |
| Cell started but no network on phone | Wrong band, antenna, gain, PRB, SIM credentials or APN | Confirm phone supports band; check `tx_gain=80`, `rx_gain=40`, `n_prb=25` on VM USB; verify antennas on TX/RX and RX2, 1–3 m distance; check [SDR.md](SDR.md) |
| `No UHD Devices Found` / FPGA mismatch | USB2, weak power, wrong FPGA image | Use USB3 with adequate power; select `UHD_FPGA=compat` for BlackSDR clone, `stock` for genuine B210; do not mix images |
| `Tx while waiting for EOB, timed out` | VM USB throughput limit | Lower `n_prb` to 25; check host load and USB passthrough; bare metal may use 50/100 after validation |
| Phone discovers network slowly / intermittent loss | RF/paging/USB timing; do not assume one root cause | Inspect eNB/EPC logs (`UE Authentication Rejected`, paging, TCH), signal support and HS/USB behavior; see `AUDIT`, `RADIO_STABILITY` merged history in CHANGELOG |
| Cell fails at startup | Native eNB/EPC init failure | Read `/data/log/srsLTE_enb.log` and `srsLTE_epc.log`; rendered configs in `/data/conf` |

### Handset attach, APN and Internet

| Symptom | Cause | Action |
|---|---|---|
| Attach fails / `UE Authentication Rejected` | SIM `Key`/`OPc`/IMSI mismatch with `user_db.csv`, or wrong PLMN | Verify with `pySim-read.py`; do not print keys; stop cell before editing subscriber DB; keep latest SQN |
| Two phones interfere / one loses connection | Same IMSI used on two devices | Use a distinct IMSI per SIM; repeated attach replaces the subscriber context |
| Explicit wrong APN rejected | Default `strict` policy | Expected. Use matching APN; `restricted` only after explicit opt-in and validation |
| Restricted APN still cannot browse | Restricted bearer drops user-plane in both directions by design | This mode admits registration only; it is not Internet access. `ue_access=allow` does not lift it |
| Attached, IP shown, domains fail | PCO DNS unreachable or uplink DNS filtering | Validate `dns` on the UE path; container DNS and handset PCO DNS differ; test IP vs domain separately; use `/diagnostics/connectivity` |
| IP reachable but no Internet | Upstream routing/NAT/DNS or fake-IP proxy behavior | Check `GET /api/v1/network`, `/diagnostics/connectivity` DNS/user-plane evidence, and upstream policy; one successful target does not prove every site |
| Phone shows no signal but could access by IP? | Not an LTE symptom description — separate radio vs DNS vs data | Follow layered checks; never tune RF from DNS evidence |

### Subscribers, SIM and tools

| Symptom | Cause | Action |
|---|---|---|
| Subscriber/SIM mutation returns `409` | Cell is running/transitioning | `DELETE /api/v1/cell` first; changes are serialized with start |
| `POST /simcards` returns `503/50301` | No card reader detected | Normal if using pre-written cards; skip SIM programming |
| `POST /simcards` returns `412` | Reader present but no card / precondition | Insert card, check PC/SC, retry |
| Reader not found | USB/pcscd/service issue | `docker exec ltesystem service pcscd restart`; `lsusb \| grep -iE "acr128|072f"`; `timeout 6 pcsc_scan -n` |
| ICCID write fails | Card type locks ICCID (e.g. `sysmoISIM-SJA2`, `testsim`) | Use `iccid:"auto"` to keep factory value per `configs/sim_profiles.yaml`; never force rewrite |
| CSV replacement `422` | Malformed row / duplicate name or IMSI / invalid fields | Validate 10 columns, unique values, 15-digit IMSI, trailing empty line; keep backup; existing SQN is preserved, not rolled back |
| `captures/{id}` `404` | File not created yet or wrong id | Valid ids: `lte-data`, `s1ap`, `enb`, `epc`; start cell with capture enabled first |
| `diagnostics/connectivity` returns `429` | Another diagnostic running | Wait and retry; one diagnostic slot |
| Diagnostic shows incomplete capture | Live pcap may end with a partial record or change during scan | Do not infer absence from incomplete scan; stop cell or re-run deliberately; see [CAPTURE_INTEGRITY](CAPTURE_INTEGRITY_2026-09-07.md) |
| Explicit IMSI audit `412` | Reliable per-UE credential binding unavailable | Expected fail-closed boundary; no credentials or job side effects. Legacy empty-body flow remains with `ownership_verified=false` |

### Timezone, data and operations

| Symptom | Cause | Action |
|---|---|---|
| Profile/user data gone after Compose down | Volume removed with `down -v` or wrong project name | Resolve actual volume from container; never `down -v`; restore verified backup |
| Restored old CSV breaks current users | SQN or key overwritten with stale data | Stop cell; restore atomically with verification; never overwrite newer SQN from backup |
| Backup/recovery needed | Before upgrade or risky change | Resolve `PROJECT` and actual `/data` volume, stop cell, archive `/data` with `tar`, record SHA-256; full commands in [DEPLOY.md](DEPLOY.md#4-resolve-and-back-up-the-actual-data-volume) |
| Web UI exact origin mismatch | TLS proxy or hostname not listed | Use literal IP/localhost or HTTPS; add hostname to `ui_allowed_hosts`; validate Origin end to end |

## 3. Error codes

| code | HTTP | Meaning |
|---:|---:|---|
| 0 | 200/201/202 | Success |
| 40001 | 400 | Invalid JSON/multipart |
| 40101 | 401 | Bearer token missing or incorrect |
| 40401 | 404 | Path or confirmed resource not found |
| 40501 | 405 | Method not allowed |
| 40901 | 409 | Lifecycle/resource/job conflict (e.g. cell running) |
| 41201 | 412 | Precondition unmet (hardware, dictionary, CHAP/capture, ownership) |
| 41301 | 413 | Body/upload too large (default 8 MiB) |
| 42901 | 429 | Diagnostic slot busy (`diagnostic_busy`) |
| 42201 | 422 | Field or subscriber CSV validation failure |
| 42202 | 422 | Capture cannot be decoded reliably |
| 50001 | 500 | Internal/native failure or invalid existing subscriber DB |
| 50301 | 503 | SDR/card reader unavailable |
| 50302 | 503 | tshark or dependency unavailable |

## 4. Logs and data evidence

| Evidence | Location |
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
(non-secret) and timestamp when reporting.

## 5. Safe recovery

1. Stop the cell before touching subscriber/SIM/network state or deployment.
2. Capture evidence first; keep a private copy off the server.
3. Resolve the real data volume from the running container and keep it mounted
   across replacement; never run `docker compose down -v` or volume prune.
4. On backup failure, restart the existing container; do not replace it.
5. Restore `data.tgz` only with the service stopped, after SHA-256 verification,
   and never downgrade newer SQNs.
6. Report unresolved issues with sanitized evidence and what was already tried.

## 6. FAQ

**Does the console work without exposing 8081?**
Yes. It covers management reads and cell start/stop through the same-origin
gateway. SIM, subscriber writes, diagnostics trigger, captures and audit require
the direct API.

**How do I disable authentication?**
Set YAML `api_token: ""` **and** ensure `LTE_API_TOKEN` is empty/unset, because
a non-empty environment token overrides YAML while an empty one does not clear
it. Restart the service.

**Why is the cell stopped after container restart?**
By design: automatic cell startup is forbidden. The profile persists and `{}`
restarts with the verified configuration.

**Why did `{}` fail with 422?**
No complete valid saved profile exists (fresh volume or malformed file). Start
once with explicit parameters or verify `/data/last_start.json`.

**Why does the phone show an IP but web pages fail?**
Check PCO DNS reachability, APN policy (`strict` vs `restricted`), uplink
routing/NAT and `/diagnostics/connectivity`; IP presence is not Internet proof.

**Why is my old `8081` client broken?**
The independent API is disabled and unpublished by default in 2.1. Enable it
explicitly and publish 8081; re-import the updated Postman collection.

**Why does `/ues` show `state=stale`?**
The EPC snapshot is older than the freshness bound or mismatched run/PID/schema.
Inspect `srsLTE_epc.log`; do not infer "no UEs" from a stale snapshot.

**Can I use SDR hardware concurrently with another project?**
One process must own the SDR at a time. Stop the other cell/job first; never
probe a busy radio.
