[English](API.md) | [简体中文](API.zh-CN.md)

# LTE-System API v3

> **Release update:** This contract ships in image 2.1 with restricted explicitly enabled. Server build/CPU regressions and normal-path registration were observed; incorrect-APN handset behavior and Internet acceptance remain pending. See [the release record](RELEASE_2.1_2026-09-07.md).

The machine-readable contract is [`api/openapi.yaml`](api/openapi.yaml). v3 exposes only the standard `/api/v1/*` surface; root-path legacy endpoints and singular `/api/v1/ue` have been removed.

## Common Contract

- Full API base URL: `http://HOST:8081`, listening only when `expose_api: true` / `LTE_EXPOSE_API=true`; clients must not use the listen address `0.0.0.0`.
- JSON envelope: `{"code":int,"message":string,"data":object|null,"request_id":string}`; success `code=0`.
- Every response has `X-Request-ID`. Unknown paths and methods return standard 404/405 envelopes respectively.
- When configuration `api_token` is non-empty, every request must carry `Authorization: Bearer TOKEN`; an empty effective token allows anonymous access. A non-empty `LTE_API_TOKEN` overrides file configuration; see the next section.
- JSON body must be a single object; extra values, arrays, `null` or trailing garbage return 400. Upload default limit is 8 MiB.

### Same-container console and ports

The console listens on `:18081` by default, and the independent API does not listen by default. `ui_listen_addr` / `LTE_UI_LISTEN` controls the console; `listen_addr` / `LTE_LISTEN` controls the optional API; `expose_api` / `LTE_EXPOSE_API` determines whether the API socket is created. Environment switches accept only `true` or `false`. When both ports are enabled, the port numbers must differ. Tests use the bridge base file plus `docker-compose.test.yml`, publishing both 18081/8081; runtime version remains **2.1**. Disabling the independent API does not disable the console's authenticated management gateway.

The console's same-origin `/api/v1` gateway allows only: GET `cell`, `network`, `ues`, `ues/{imsi}`, `subscribers`, `subscribers/{imsi}`, `profile`, `health`, `diagnostics/connectivity`; POST/DELETE `cell`. Other endpoints are not forwarded through the console.

- The same-origin gateway forwards only the management operations listed above. The complete Postman collection targets the optional independent API, not the restricted gateway.
- The gateway still enforces the same Bearer check and never injects the server token. Cross-origin browser requests are rejected; mutations additionally require `X-LTE-UI: 1`. CORS is not enabled. The independent API retains the original contract.
- The console by default accepts only IP literal or `localhost` Host; custom domain names must be listed in YAML `ui_allowed_hosts` (without scheme and port) to avoid DNS rebinding in open mode. Named console hosts require an explicit `ui_allowed_hosts` entry; literal IPs and localhost are accepted by default. This is independent of the Origin comparison.
- `GET /ui-config.json` belongs to public static console metadata (not part of the standard API envelope), returning only `version`, `api_exposed`, `api_port`, `ui_port`, `auth_required`. Ports are container listen ports, not custom host mappings; there are no tokens or private configuration.
- Public console metadata contains only those five fields. Static assets are public; API data is protected when a token is configured. Browser tokens are held in memory only and cleared on reload.
- Current Origin checks require matching request scheme/Host. TLS-terminating reverse proxy trust is not configured in this increment; do not directly apply a proxy configuration that changes scheme. Test with LAN HTTP and use SSH tunneling remotely. Never bypass checks by removing or altering Origin headers.

Starting the console/API does not start the cell. See [Web UI guide](WEB_UI.md) for operation, accessibility, deployment and the distinction between configured state and observed connectivity.

### Static-token authentication (2.1 increment)

Copy `configs/app.yaml.example` to the private `configs/app.yaml` and set the following field. Examples stay empty; no real token is generated or committed:

```yaml
# Empty disables authentication
api_token: ""
# To enable, replace with your own fixed value:
# api_token: "TOKEN"
```

- Precedence: trimmed non-empty `LTE_API_TOKEN` > file `api_token` > empty value. Empty/whitespace environment values do not erase a file token; to disable authentication, leave both the file and environment variable empty.
- When non-empty, protects all routes and methods, including health, downloads and unknown paths; only one `Authorization` header is accepted, and tokens in URL parameters, cookies or JSON body are not accepted. The Bearer scheme is case-insensitive; the token value is case-sensitive.
- Missing, incorrect or duplicate Authorization returns HTTP `401`, business code `40101`, `WWW-Authenticate: Bearer` and the standard request ID; it does not enter business handling. Anonymous mode ignores the auth header; subsequent parameter validation still runs normally.
- Configuration is loaded only at API startup. Changing the file or environment variable requires restarting the API; it is not hot-reloaded. A selected missing, unreadable or invalid-YAML configuration file fails startup, avoiding accidental open access after a mistyped path.
- Discovery also does not ignore file-probe errors; if no configuration is found at all and the environment token is empty, startup fails. To allow anonymous access, keep a valid configuration file with `api_token` empty or omitted; a non-empty environment token still supports startup without a file.
- Default search order is `/app/configs/app.yaml`, `configs/app.yaml`, `/data/app.yaml`; explicit `LTE_CONFIG` determines the actual path read. The Docker image usually already has the first entry; adding `/data/app.yaml` alone does not override it; see [Configuration reference](CONFIGURATION.md).
- A token is a shared management credential, not Google sign-in, JWT, user permissions or transport encryption. Use a sufficiently long random value without internal whitespace; restrict configuration file permissions, never commit secrets, and use HTTPS or SSH over untrusted networks. Logs and responses do not output tokens.

Postman: set the collection/environment `token` to the same effective value; leave it empty for anonymous mode. Both collections set or remove Authorization before sending based on the effective variable value; see [Postman guide](../postman/README.md). Runtime version remains **2.1**; API v3 and Postman schema v2.1 labels are separate contracts. File-token support and the console were deployed in the [2026-09-09 management test release](WEB_UI_RELEASE_2026-09-09.md); RF was not started.

## 1. Cell

### `POST /api/v1/cell`

The default start request should send the minimal body `{}` to inherit the verified `/data/last_start.json`, avoiding Postman accidentally overwriting site DNS, interfaces and isolation policy. Only a first-time configuration without a saved profile should explicitly send parameters:

```json
{
  "band":"7", "apn":"srsapn", "mcc":"001", "mnc":"01",
  "network":"auto", "dns":"192.168.100.1",
  "ue_subnet":"172.16.0.0/24", "ue_access":"isolated",
  "apn_mismatch_policy":"strict"
}
```

When `network` is omitted, empty or `auto`, it resolves by the IPv4 default route metric in the current network namespace; `network` in `GET /api/v1/cell` is the requested policy, and `resolved_network` is the actual interface. `dns` must be a UE-reachable resolver. Currently only one configured APN / one SGi subnet is supported; `ue_subnet` must be an RFC1918 `/24`, default `172.16.0.0/24`; `ue_access=isolated|allow`, default `isolated`.

2.1 adds parameter `apn_mismatch_policy=strict|restricted`: omitted/old profiles use strict (wrong APN rejects registration); restricted establishes a restricted default bearer for an already SIM/AKA-authenticated, syntactically valid but explicitly mismatched APN, and drops bidirectional user plane in SPGW. Correct/omitted APN remains normal; malformed APN is still rejected. The parameter is saved to the profile, inherited by empty requests, and can be explicitly overridden with strict; invalid values return field-level 422. `ue_access=allow` does not lift restricted limits. The new version takes effect only after a matched build, deployment and explicit enablement; see [Restricted access](APN_RESTRICTED_ACCESS_2026-09-07.md).

Unreleased `apn_mismatch_policy` defaults to strict for compatibility. Explicit restricted mode retains normal subscriber/AKA checks and admits only syntactically valid APN mismatches with a restricted default bearer and bidirectional SPGW drops. The effective setting is inherited/persisted with the startup profile; invalid values return 422. This is not a claim that the current server supports the new mode.

Success 200; invalid fields 422; already running 409; no SDR 503. Startup may take about 6–10 seconds.

### `GET /api/v1/cell`

Returns Manager-managed EPC/eNB/pcap status, saved configuration, and `network`/`resolved_network`. State does not equal UE registration or public Internet reachability.

### `DELETE /api/v1/cell`

Idempotent stop; returns `stopped:true` while running, `stopped:false` when already idle; both are 200.

### `GET /api/v1/network`

Read-only returns the Manager's currently effective UE network plan:

```json
{"code":0,"message":"ok","data":{"active":true,"ue_subnet":"172.16.0.0/24",
 "sgi_address":"172.16.0.1","ue_access":"isolated","resolved_network":"eth0"},
 "request_id":"..."}
```

`active=false` means there is currently no active Manager network plan. This endpoint sends no probes, modifies no rules, and does not infer reachability of the Internet, DNS or arbitrary targets; use `/api/v1/diagnostics/connectivity` for layered evidence.

## 2. UE Sessions

### `GET /api/v1/ues`

Returns the structured snapshot atomically published by the current EPC process every second, without parsing or stitching text logs. Consumers support schema 1/2; new local producers use schema 2 and must upgrade together. The following is a schema 2 restricted-session example, not current-network acceptance evidence:

```json
{"code":0,"message":"ok","data":{
  "state":"current","cell_state":"running","schema_version":2,
  "run_id":"RUN_ID","sequence":42,"updated_at_unix_ms":1788700000000,
  "count":1,"sessions":[{
    "session_id":"RUN_ID:3","imsi":"001010123456789",
    "mme_ue_s1ap_id":1,"enb_ue_s1ap_id":2,"sctp_assoc_id":4,
    "emm_state":"registered","ecm_state":"idle","ue_ipv4":"172.16.0.2",
    "requested_apn":"wrong-apn","apn_source":"pdn_request",
    "selected_apn":"internet","apn_validated":false,
    "access_policy":"restricted","access_reason":"apn_mismatch",
    "bearers":[{"ebi":5,"qci":7,"state":"active"}]
  }]},"request_id":"..."}
```

- `state=current` means snapshot ownership and freshness are verified; `cell_state=running` is producer state. `registered + idle` means attached but with no current S1 radio connection; it does not mean disconnected and does not prove Internet reachability.
- IMSI may be empty before authentication; such contexts still appear in the list but cannot be queried by IMSI detail.
- `requested_apn` is the UE's actual requested value. Schema 1 preserves the original contract requiring `apn_validated=true` for `selected_apn`; in schema 2 selected APN represents the actual issued configuration, still non-empty when restricted, but `apn_validated=false`, without pretending to match the request.
- Every schema 2 session must carry `access_policy=normal|restricted|deny` and `access_reason=apn_match|apn_omitted|apn_mismatch|session_unavailable`. normal corresponds to successful validation, restricted to syntactically valid explicit wrong APN, deny to not-yet-confirmed/unavailable sessions. Unknown, missing, null or contradictory combinations are rejected; schema 1 does not accept these two new fields. Registration state and Internet access permission are interpreted separately.
- The API first reads file metadata, bounds the read to 1 MiB, then checks metadata again; it accepts only a snapshot matching the current `run_id`/PID, schema 1 or 2, `state=running`, with no duplicate sessions and updated within 5 seconds. The list has at most 256 sessions, 16 bearers per session.
- If no reliable current snapshot exists it still returns 200 with `data.state=missing|stale|invalid|cell_stopped` and `sessions=[]`; this does not mean "no UE". It never falls back to EPC logs that could stitch fields across UEs incorrectly.

### `GET /api/v1/ues/{imsi}`

Queries only sessions with an IMSI in the complete current snapshot. If the complete snapshot confirms absence, returns 404; when the snapshot is missing/stale/invalid, returns the above state rather than a fabricated 404. IMSI must be 15 digits. This API has no fabricated disconnect/delete operation.

## 3. Authorized Subscribers

Configuration authorization and current active sessions are different resources: `/subscribers` describes HSS rows allowed to authenticate, `/ues` describes runtime state. Subscriber responses contain only:

```json
{"name":"phone","auth":"mil","imsi":"001010123456789","op_type":"opc",
 "qci":7,"ip_alloc":"dynamic","authorized":true,"active":null,
 "credential_status":"configured"}
```

`active=true` only means that in the complete current snapshot this IMSI's EMM state is `registered` (ECM may be idle); `false` means not registered in the complete snapshot; `null` means there is no current snapshot that can be safely associated. Do not treat "authorized" as "online". No response or validation error returns Key, OP/OPc, AMF, SQN or their hash.

### `GET /api/v1/subscribers?limit=50&offset=0`

Paginated list; `limit` is 1–200. Missing database returns an empty array; invalid CSV fails the entire call with 500 and does not silently skip bad rows.

### `GET /api/v1/subscribers/{imsi}`

Returns one sanitized configuration; missing 404.

### `POST /api/v1/subscribers`

Can add only while stopped; success 201. Body includes `name,auth,imsi,key,op_type,op|opc,amf,sqn,qci,ip_alloc`; both name and IMSI must be unique, IMSI is 15 digits, Key and OP/OPc are 32 hex, AMF is 4 hex, SQN is 12 hex, QCI is 1–9. This API only adds `ip_alloc=dynamic`; existing static values are readable but cannot be added or modified via the API.

### `PATCH /api/v1/subscribers/{imsi}`

While stopped, can change `name`, `qci`, `ip_alloc` (new value only `dynamic`; existing static values are read-only). `key/op/opc/op_type/auth/amf/sqn` always return 422 even if passed `null`; in particular, never overwrite the latest EPC SQN.

### `DELETE /api/v1/subscribers/{imsi}`

Deletes the authorized row only while stopped; returns `disconnected:false`, because deleting configuration does not disconnect the UE, and there is no fabricated online control capability.

All writes confirm the stopped state atomically via the Manager lifecycle lock, then acquire the subscriber lock in fixed lock order; running returns 409. Writes use a same-directory temporary file with permissions `0600`, fsync, full validation, then atomic replacement.

### `POST /api/v1/config/subscribers`

Stopped-only bulk replacement of `user_db.csv`, multipart field `userdb`. Strictly validates each line has exactly 10 columns, size/line count, duplicate name/IMSI/static IP, QCI and credential field formats; any failure returns 422 and leaves the original file unchanged. For IMSIs already existing in the upload, unconditionally preserve the latest SQN on disk; used for credential rotation, never roll back EPC SQN. Success data includes `sqn_policy=preserved_for_existing_imsi`.

## 4. Connectivity Diagnostics

`GET /api/v1/diagnostics/connectivity` is the read-only first choice for "attached but cannot access the Internet": it does not stop/restart the cell, create new captures, send probes, or change rules, and does not return IMSI or CHAP credentials.

- `registration` and `pdn` are aggregate-only evidence from bounded log windows, not stitched across UEs.
- `chap` is separate from LTE attach/AKA; `not_collected`, missing tshark, timeout, undecodable and unobserved handshake are expressed separately. iPhone need not use CHAP.
- `user_plane`/`dns` count uplink/downlink and DNS requests/responses in existing SGi pcap; UE direction is classified only by the current `NetworkPlanSnapshot.ue_subnet` and returns `classification_subnet`, never hard-coded or falling back to another subnet. Partially decodable files retain positive evidence and mark the scan incomplete.
- `network` is only configuration evidence; existing rules do not prove public Internet reachability.
- Only one diagnostic runs at a time; concurrent requests immediately return 429/`diagnostic_busy`. Each tshark uses `-n`, 3-second context budget/128 KiB output cap, pcap max 64 MiB; file IO is cooperatively cancellable, and 5 seconds is a sub-check budget, not a strict wall-clock SLA including file IO, process reaping and startup lock wait.

### Capture integrity

An S1AP file may be actively written; an unfinished last packet does not mean the entire file is corrupt. Diagnostics read only a bounded, permission-0600 temporary copy of a complete record prefix, cleaning it up when inspection ends; the original capture is not modified. Classic-PCAP micro/nanosecond little/big-endian formats and this project's DLT 150 are supported; other formats explicitly error. If the source file changes during reading or inspection, `scan_complete=false`.

A live S1AP capture can end mid-record. Diagnostics inspect a bounded private immutable complete-record prefix, then remove it, without modifying the original. Classic-PCAP micro/nanosecond byte orders and this project's DLT 150 are supported. Source mutation makes the scan incomplete.

- `capture_incomplete`: not finished writing or changed during inspection, `state=unknown`, not "no CHAP".
- `capture_format_invalid` / `capture_linktype_unsupported`: format or link type mismatch.
- `capture_no_packets`: file header only, no complete packet yet.
- `capture_read_failed` / `capture_not_regular`: read failed or non-regular file.
- `inspection_timeout` / `inspection_cancelled`: copy inspection timeout or request cancellation; distinct from `tshark_timeout`.
- `tshark_incompatible`: field or configuration option unsupported; raw stderr is not echoed.
- `pap_frames_observed`: only PAP protocol presence observed; usernames or passwords are not read.

`chap.capture` may add `snapshot_size_bytes`, `complete_packets`, `incomplete`. `chap_observed=true` only means protocol metadata exists; it does not guarantee a complete authentication exchange, much less successful password recovery. When `scan_complete=false`, do not infer protocol absence from unobserved results; integrity reasons are provided by read-only diagnostics and existing failure diagnostic branches. This paragraph describes the earlier diagnostics increment; section 5 defines the later authentication endpoint boundaries.

Optional capture metadata reports prefix size, complete-packet count and incompleteness. Protocol presence is not proof of a complete exchange or recovered credentials. Never interpret an incomplete negative scan as absence. This paragraph describes the earlier diagnostics increment; section 5 defines the later authentication endpoint boundaries.

Local diagnostic increment (not deployed): `tail_incomplete` means a partial header or final record was found; `source_changed` means file identity or metadata changed during inspection; `trailing_bytes` counts bytes excluded after successful record-boundary inspection, not dropped packets. Both causes can coexist; omitted fields do not guarantee an atomic snapshot. These fields only refine existing `incomplete`, without changing status codes, extraction, job preconditions or capture writing, and do not establish a logging configuration fault.

The new UE-presence scheme remains a [design](UE_PRESENCE_DESIGN_2026-09-07.md), not deployed; the current UE/subscriber contract above remains unchanged.

## 5. Other Standard Endpoints

- `POST /api/v1/crack/jobs`: An empty body retains the legacy capture-wide audit flow and asserts no target attribution. Explicit `{"imsi":"15 digits","confirm_ownership":true}` first validates the subscriber: unknown identity 404, database read failure 500; even if the subscriber exists, because there is no reliable per-UE credential binding yet it still returns 412, extracts no credentials, does not stop the cell, and starts no job. The legacy flow first checks PAP (without stopping the cell); without PAP it checks CHAP/dictionary, then stops the cell and starts the job (202); missing/empty dictionary returns 412. Successful results always have `ownership_verified=false`; `apn/imsi/ue_ipv4` are only EPC aggregate context and do not prove credential attribution.
- `GET /api/v1/crack/result`: the legacy flow returns PAP `ready`, CHAP `running|ready` or the corresponding error; explicit `?imsi=` similarly validates the subscriber and returns 412 when reliable binding is absent, returning no credentials. `no_password` only means the dictionary did not match, not password strength. Complete record prefixes avoid unfinished tail records, but do not resolve concurrent CHAP identifier reuse or establish per-UE association.
- `POST /api/v1/config/wordlist`: multipart `wordlist`, atomic replacement, used by the next job.
- `GET /api/v1/captures/{id}`: `lte-data|s1ap|enb|epc`; success returns a file, unknown/not-ready 404.
- `POST /api/v1/simcards`: up to about 180 seconds; the entire SIM write and database transaction is only allowed while stopped and is atomically mutually exclusive with Start; running returns 409. No card reader 503, no card 412.
- `GET /api/v1/profile`: returns only `has_profile` and `profile?`; see `/subscribers` for subscribers and `/ues` for runtime state.
- `GET /api/v1/health`: returns service, Manager running state and SDR detection; does not indicate UE or public Internet health.

## 6. Error Codes

| code | HTTP | Meaning |
|---|---:|---|
| 0 | 200/201/202 | Success |
| 40001 | 400 | Invalid JSON/multipart |
| 40101 | 401 | Missing or wrong Bearer token |
| 40401 | 404 | Path or confirmed resource does not exist |
| 40501 | 405 | Method not allowed |
| 40901 | 409 | Lifecycle/duplicate resource/job conflict |
| 41201 | 412 | CHAP/capture/hardware precondition unmet |
| 41301 | 413 | Body/upload limit exceeded |
| 42901 | 429 | Diagnostic execution slot busy |
| 42201 | 422 | Field or subscriber CSV validation failed |
| 42202 | 422 | Capture cannot be reliably decoded |
| 50001 | 500 | Internal failure or existing subscriber DB invalid |
| 50301 | 503 | SDR/card reader missing |
| 50302 | 503 | tshark or other dependency unavailable |

---
**Navigation:** [Docs Index](README.md) · [Migration](MIGRATION.md) · [Postman](../postman/README.md)
