[English](README.md) | [简体中文](README.zh-CN.md)

# Postman Collections — LTE-System API v3

> **Release update:** This collection matches the deployed 2.1 contract; synthetic/API checks do not prove incorrect-APN handset behavior or Internet connectivity. See [the release record](../docs/RELEASE_2.1_2026-09-07.md).

## Version identifiers

The runtime/release remains **2.1**. **API v3** in the collection name is the existing API contract label, while `collection/v2.1.0` is only the Postman JSON schema version. Authentication does not rename or version the API contract.

## Import

Remove or replace any older `lte-system` collection in Postman before importing:

1. `lte-system.postman_collection.json`: full collection, **21 requests / 20 unique operations**. Includes start, stop, subscriber/SIM writes and crack; these requests must be run manually as needed, never run the whole collection as a side-effect-free smoke run.
2. `lte-system.readonly-smoke.postman_collection.json`: read-only smoke collection, exactly **6 GETs**: `cell`, `network`, `ues`, `subscribers`, `profile`, `diagnostics/connectivity`. It contains no health, capture, crack, RF start/stop, SIM writing or CRUD.

## Variables

**Console port update:** By default only the frontend 18081 and the restricted same-origin management gateway are enabled. The full collection continues to use `http://HOST:8081`, which requires `LTE_EXPOSE_API=true` at startup and publishing 8081 (test compose override). The six GETs of the read-only collection can also use the frontend origin `http://HOST:18081`; the full collection does not work through that frontend gateway. Token rules are identical in both cases. See [console deployment](../docs/WEB_UI.md).

- `base_url` defaults to the unroutable placeholder `http://HOST:8081`; change it to the API origin without appending `/api/v1`.
- With static token authentication enabled on the server, fill `token` in the Postman collection or environment scope; leave it empty for anonymous mode. The repository default is empty; do not fill in or commit real secrets.
- DNS, IMSI, Key, OPc and SQN defaults in the full collection are all `REPLACE_WITH_*` placeholders and contain no site IPs or credentials. Fill test-environment values only into local Postman variables; do not commit them.
- Daily startup uses the first Start request, whose body is exactly `{}`, to inherit the verified profile. Only on a first install without a profile, fill in and use the separate first-time setup template.

`base_url` is a non-routable placeholder. Configure `token` only when authentication is enabled. Credential and deployment-specific variables are deliberately unusable placeholders; set them locally. The default Start body is exactly `{}` so it does not overwrite a verified saved profile.

## Fixed-token authentication

- `configs/app.yaml`'s `api_token: ""` disables authentication by default; a trimmed non-empty file value enables Bearer checks on all routes.
- A non-empty `LTE_API_TOKEN` environment variable overrides the file configuration; unset, empty or whitespace-only values do not override. The token is also trimmed.
- Configuration is read only at API startup; restart the API after modifying YAML or environment variables.
- File-token support shipped with the [2026-09-09 management test release](../docs/WEB_UI_RELEASE_2026-09-09.md). Anonymous mode requires a valid configuration file with an empty token; a missing or unreadable configuration must not be worked around by clearing the Postman token.
- With authentication enabled, a missing or incorrect token returns HTTP `401`, response `code=40101`, and includes `WWW-Authenticate: Bearer`.

Both collections define collection-level `noauth` and one collection pre-request script. Every request has no request-level auth override and inherits that collection setting. The script first removes every stale/generated `Authorization` header, resolves `token` through `pm.variables.get`, trims it, and adds exactly one `Authorization: Bearer <token>` header only when the result is non-empty. Thus an empty or whitespace-only token sends no authorization header and cannot produce `Bearer `.

Postman resolves `token` from highest to lowest priority as local, iteration data, environment, collection, then global scope. Because the imported collection defines an empty default, use a collection value or a higher-priority environment/data/local value; a global value alone is shadowed by the collection default.

## Assertions

The full collection provides status, standard envelope and key schema assertions for safe JSON GETs. UE/subscriber detail accepts only contract-allowed success or 404; invalid placeholders producing 422 fail the test, avoiding treating misconfiguration as success. Diagnostics strictly distinguish:

- HTTP 200 must have `code=0` and include registration/PDN/CHAP/user-plane/DNS/network evidence layers;
- HTTP 429 must have `code=42901` and `data.reason=diagnostic_busy`;
- any other status fails.

The six read-only smoke requests all carry assertions, but they verify only the API contract, Manager configuration and existing sampled evidence; they do not send Internet/DNS probes and do not prove the handset can actually reach the Internet, resolve domains, or maintain a stable radio link. Intermittent drops on devices such as Xiaomi still require diagnosis against live eNB/EPC/RF logs.

Capture-integrity assertions read `chap.capture` metadata, check boolean state and packet counts, and reject "incomplete yet scan_complete=true" as well as credential fields. The new dual-source UE presence scheme remains design-only; later authentication endpoint boundaries are described below and in the API reference.

The assertions validate API envelopes and bounded evidence only. They do not probe Internet/DNS reachability or prove UE radio stability.

### Restricted APN increment

A later local increment adds schema 1/2 compatibility assertions to the UE list: schema 2 distinguishes `normal`, `restricted` and `deny` and rejects missing policy fields or contradictory APN/policy combinations. This is not the dual-source presence feature and does not prove the handset is online. The default Start body remains exactly `{}` and does not automatically change the saved policy. Restricted mode is enabled only after full acceptance of the new version, deployment, a stopped cell, and manual `{"apn_mismatch_policy":"restricted"}`; old profiles default to `strict`. See [Restricted APN design and validation](../docs/APN_RESTRICTED_ACCESS_2026-09-07.md).

### Targeted audit boundary

Explicit-IMSI audits do not yet have reliable per-UE credential binding: unknown subscriber 404, subscriber database read failure 500, known target 412, with no credential extraction, no cell stop and no job start. An empty body is the existing capture-wide flow and always `ownership_verified=false`; do not treat EPC aggregate context as target attribution.

---
**Navigation:** [Repo Root](../README.md) · [API v3](../docs/API.md) · [OpenAPI](../docs/api/openapi.yaml)
