[English](MIGRATION.md) | [简体中文](MIGRATION.zh-CN.md)

# Architecture and migration

> The current runtime/image version is **2.1**. Historical 3.0 references identify the API documentation generation with standard `/api/v1` only, not the current image version. The comparison and dated entries below are historical; old routes, default ports and image-retention rules are not current guidance. Web 18081 is now the default and direct API 8081 requires explicit opt-in; see [deployment](DEPLOY.md), [Web UI](WEB_UI.md) and [release management](RELEASING.md).

The v1.x implementation was removed from the working tree; see git tag `archive/v1-python` (HTTP service + `run.sh`/`stop.sh` scripts + daemon config). The table below compares the two generations:

| v1.x | v2.x (This Repository) | Description |
|---|---|---|
| Python HTTP service `:8081` | [`cmd/server`](../cmd/server) + [`internal/api`](../internal/api) (stdlib) | 9 endpoints + `message_id` semantics preserved |
| Generate conf via shell echo | [`internal/lte`](../internal/lte) text/template | Remove absolute-path hard-coding; band→EARFCN table preserved |
| `ps \| grep srs` state machine | [`internal/sysop`](../internal/sysop) pgrep + process group | No longer kills unrelated processes with the same name |
| `os.popen` shell concatenation | `exec.Command` array + validation | Prevents injection (APN/IMSI/band) |
| `tcpdump &` | Manager child process | Kill linked with stop |
| `tshark … grep -A 7` index-based parsing | [`internal/crack`](../internal/crack) regex parsing | Tolerates tshark version drift |
| `hashcat --force &` | `StartAsync` + `--show` | Same `-m 4800` |
| Fully hard-coded SIM programming | [`internal/sim`](../internal/sim) + `configs/app.yaml` defaults | `IMSI` required, others optional |
| `user_db.csv[1738:]` magic-number slicing | CSV parsing + `ueN` auto-increment | Safe concurrent appends |
| `/home/workspace/log` hard-coded path | `LTE_DATA_DIR` (`/data`) | Persisted via compose volume |
| srsLTE (discontinued) | srsRAN_4G `release_23_11` | Binary names unchanged (`srsenb`/`srsepc`), log keywords unchanged |
| srsLTE `drb.conf`/`drb_config` | srsRAN_4G `rb.conf`/`rb_config` | Upstream rename; the old key makes the eNB exit immediately |
| srsLTE `rr.conf` (legacy `meas_report_desc` format, no `ul_earfcn`) | Upstream `rr.conf.example` format, rendered per band on each start | The new version rejects the legacy measurement report format; UL derivation fails under TDD, so `ul_earfcn` must be explicit (FDD=DL+18000, TDD=DL) |
| Zombie processes counted via `ps \| grep` | `ps -eo pid,stat,comm` excludes `Z` state, `Wait()` reaping after kill and auto-reap on natural exit | Leftover `<defunct>` after crashes is no longer misreported as running; eNB init failure fails fast instead of pretending to run |
| Fixed carrier display name `srsRAN` | New in `/start`, delivered via NITZ: `full_net_name`/`short_net_name` | Still `srsRAN` by default, changed via parameters, echoed by `/status` |
| DNS hard-coded to `8.8.8.8` | New `dns` + `default_dns` config in `/start` | When uplink filters public DNS, switch to gateway/intranet DNS |
| Only MASQUERADE for Internet access | Each `/start` validates IPv4 forwarding and ensures scoped namespace FORWARD + bidirectional MSS; `/stop` cleans only owned rules | New Docker defaults to FORWARD DROP and silently drops UE traffic; the GTP path needs MSS clamp |

When files are missing, `getfile` in v1.x wrongly returned `message_id 2`; v2.x returns `3` as documented (the only intentional behavior fix).

Legacy asset locations: git tag `archive/v1-python` (full v1.x implementation + original multi-user seeds; [`configs/user_db.csv.example`](../configs/user_db.csv.example) keeps that multi-user seed), [`docs/legacy/`](legacy) (early Chinese doc archive), [`docs/samples/`](samples) (successful attach log samples + test SIM ATR).

## 2026-09 Audit hardening

- Each child has one Wait owner; a done channel publishes exit status, including signal exits.
- Status/Stop only report and terminate children created by this Manager; same-name external processes only block new startup and are never adopted or killed.
- Startup initialization waits honor cancellation and roll back; parent log descriptors are closed in time. Only NAT/forwarding rules actually added in this run are cleaned; idle Stop has no host-rule side effects.
- SIM programming, subscriber CSV append, API database replacement and first seed share a process-local mutex; authentication configuration conflicts fail before hardware operations. This lock does not coordinate external EPC writes back: stop the cell before modifying the database.
- JSON must be a single object; uploads atomically replace files using unique temporary files; v1 over-limit requests uniformly return 413; 401/panic responses also carry request IDs and audit records.
- Deployment uses independent snapshots excluding private data; per the user's deployment requirement, Compose defaults to all-interface `0.0.0.0:8081` binding and tokens can be passed. Releases retain the actual data volume and old image; see [DEPLOY](DEPLOY.md).

## 2026-09 NAS interoperability fixes

srsRAN remains based on `release_23_11` / `eea87b1d893ae58e0b08bc381730c502024ae71f`. Image builds apply explicit patches from [`third_party/srsran`](../third_party/srsran) and run pure CPU C++ regressions. Upstream upgrades require re-reviewing patches, and the build rejects a mismatched baseline. See [UE diagnostics](UE_DIAGNOSTICS_2026-09-06.md).

Additional-PDN rejection fixes message structure/inner ESM decoding and response security protection; IPv4-only default bearers conditionally include cause 50 for original IPv4v6 requests. No IPv6, IMS or VoLTE was added, and BlackSDR FPGA, RF configuration, SIM contents or API contract were not changed.

## 2026-09 Bridge and read-only connectivity diagnostics

- `docker-compose.yml` remains the host compatibility/rollback entry; `docker-compose.bridge.yml` is used standalone with one fixed eth0 uplink and API-only publishing. Both share the same logical data volume and compat FPGA settings; migration must preserve the original Compose project name. Never merge the two compose files.
- New starts allow `network: "auto"`, resolving the current namespace's main-table default IPv4 uplink. Save the policy rather than the resolved interface name; `resolved_network` is reported separately. Explicit interfaces in old profiles remain compatible, but namespace migration must explicitly override them with auto.
- Check IPv4 forwarding before startup; fix mangle argument order and swallowed errors. Exact SGi/UE/uplink rules apply to both host and bridge, and error rollback touches only entries added by this Manager. Complex policy routing/ECMP is not equivalent to the current main-table auto selection.
- `GET /api/v1/diagnostics/connectivity` read-only summarizes evidence per layer, without stopping the cell, adding captures, starting a cracker or returning CHAP credentials. Missing CHAP is separate from LTE registration failure; an IP or packet count does not directly claim handset Internet access.

See [network diagnostics](NETWORK_DIAGNOSTICS_2026-09-07.md) for this round's DNS evidence, limitations, validation and release records; see [DEPLOY](DEPLOY.md) for migration and coordinated rollback.

---
**Navigation:** [Docs Index](README.md) · [QUICKSTART](QUICKSTART.md) · [RULES](RULES.md) · [API v1](API.md) · [DEPLOY](DEPLOY.md) · [SIM](SIM.md) · [SDR](SDR.md) · [MIGRATION](MIGRATION.md)

## 3.0: Multi-UE and standard-only API

- Legacy root APIs and `/api/v1/ue` have been removed; migrate to `/api/v1/ues`, lookup by IMSI, `/api/v1/subscribers` and `/api/v1/network`. Delete old Postman collections and import the new ones.
- Current session snapshots replace singleton log inference; strict APN policy blocks explicit wrong values; the handset's actual APN must match configuration, while its display name can be customized.
- UEs are isolated from each other by default, supporting a configurable private /24; bridge, persistent data and compatible FPGA are retained. Subscriber/SIM mutations require a stopped cell; do not forcibly rewrite authentication SQN.
- Exact fields are in [API](API.md); boundaries and validation are in the [multi-UE report](MULTI_UE_2026-09-07.md).

### 3.0 release handoff

The new image `ltesystem-dep:multiue-apn-20260907` is published and deployed with bridge/8081/BlackSDR preserved. Two registered UEs and distinct addresses were observed in one real current snapshot; the user explicitly corrected the earlier feedback and confirmed both phones can access the Internet simultaneously. `folk/multi-ue-apn` was validated on the server, merged back into `master` and deleted; release commit `cd63187` passed GitHub CI. Build logs, private data backups and raw session JSON remain only on the server; see the [multi-UE report](MULTI_UE_2026-09-07.md). Do not automatically program SIMs or change RF parameters; subsequently read git log, this file and AGENTS first.

Follow-ups: the user confirmed Xiaomi still intermittently loses service; missing association-set registration for valid ServiceRequest still needs a separate cleanup regression and is not treated as a confirmed radio root cause. At 07:00 UTC on 2026-09-07, `ltesystem-dep:enb-log-load-20260907` was published, reducing only eNB data-plane log overhead; RF/USB/FPGA/network/profile are unchanged. Postman gains enhanced assertions and a new six-GET read-only collection. See the [stability report](RADIO_STABILITY_2026-09-07.md).

In a new window the user intentionally requested a wrong APN; the current snapshot showed no registration/address, matching current strict rejection policy. Therefore device counts/traffic load before and after differ, and one cannot claim outages improved. Next restore the correct actual APN, confirm both are registered, then correlate user outage times with RF/RRC logs; do not automatically change APN policy, gains or timers. Rollback uses `rollback-log-load-20260907` and the private backup, retaining newer SQN. Future code changes rerun full Go/vet and relevant C++ regressions.

## 2026-09-07 Capture diagnostics and UE design handoff

The current experiment branch `folk/ue-presence-auth-diagnostics` delivers only capture-integrity metadata diagnostics, documentation and Postman updates. Credential extraction/Hashcat implementation and eNB producer implementation were blocked by execution-tool safety guards; that chain was not changed and no 0004 patch was added. Incomplete UE consumer exploration was saved separately and removed from release source; it cannot be deployed alone. Existing UE/subscriber semantics remain unchanged; see [UE design](UE_PRESENCE_DESIGN_2026-09-07.md) for the design and later acceptance.

After changes run `go test ./...`, `go vet ./...`, `python -m unittest discover -s scripts/tests -v`; on Linux also full race and deployment checks. Build and deploy only on the server, maintaining bridge/8081/compat FPGA/original profile, retaining the volume, new SQN and old image. For concrete progress and release evidence see the [integrity report](CAPTURE_INTEGRITY_2026-09-07.md). Outstanding items still include the Hashcat chain, dual-source UE implementation/real-device handset-list acceptance, and the root cause of intermittent Xiaomi service loss.

### Final handoff for this round: unreleased

The final capture-race/process-wait revision also hit an execution-tool block, so the whole branch remains an unreleased draft; no build, deployment, merge or push. Passing initial draft tests does not cover the final unaccepted revision. Production remains `ltesystem-dep:enb-log-load-20260907`; bridge/8081/data volume and RF are unchanged. Next address execution permissions, then re-review the final diff and run full tests; do not publish from this branch before complete validation.

## 2026-09-07 Later local increment: restricted APN access (unreleased)

This section is new work after the historical handoffs above and does not modify their release records. Work remains on `folk/ue-presence-auth-diagnostics`; no branch switch, commit, push or deployment. The working tree contains other tasks' authentication-audit changes; review separate diffs and do not attribute the whole tree to the APN feature. For APN increment code, regressions and handset acceptance progress see the [dedicated record](APN_RESTRICTED_ACCESS_2026-09-07.md).

- New parameter defaults to strict, compatible with old profiles; a successful start saves the effective policy. restricted must be explicitly selected and preserves valid subscriber/AKA boundaries.
- New EPC producer is schema 2, Go consumers support 1/2; Go and EPC patched with 0001–0004 must ship together, never replace just one half.
- Before release complete local and server acceptance and include the new source in the reviewed version; deployment packaging only includes tracked working-tree files, so untracked new patches/tests do not form a complete release package.
- Enabling/rolling back policy requires a stopped cell then restart, not hot reload. Preserve bridge/8081, data volume, newest SQN and old image; no such server operations were performed this round.

Next validation commands: `go test ./...`, `go vet ./...`, Linux `go test -race ./...`, `python -m unittest discover -s scripts/tests -v`, CPU CTests with pinned upstream patches; see the dedicated record for test details and items pending real-device validation.

## 2026-09-07 Release candidate 2.1

The unreleased records above are historical checkpoints; this time the user requested organizing commits, pushing and deploying the latest version. The current candidate uses `ltesystem-dep:2.1` and does not roll back standard API or multi-UE capabilities. It includes complete APN source and audit-boundary fixes, excluding unverified late seed edits; see the [2.1 release record](RELEASE_2.1_2026-09-07.md) for details and final deployment status.

The release pushes from the current `folk/ue-presence-auth-diagnostics` branch without automatically merging master when handset acceptance evidence is lacking. Only after a successful server build does it stop the service, back up and replace; it preserves the original volume, latest SQN, profile/RF/bridge, retaining the old image for paired rollback.

### 2.1 deployment-complete handoff

Source `c18151d` was pushed; the full server build passed seven CTests, runs `ltesystem-dep:2.1` and explicitly enables restricted. Original volume/profile/RF are preserved; the schema 2 current snapshot at 12:05 UTC observed one normal/apn_omitted registered terminal, which is not yet wrong-APN/Internet acceptance. Twelve old LTE tags/six images were cleaned up, retaining only 2.1 and `rollback-release-2.1-20260907T113519Z`; GSM, data volumes and backups are unchanged. For image IDs, private evidence locations and rollback steps see the [2.1 release record](RELEASE_2.1_2026-09-07.md).
