[English](CHANGELOG.md) | [简体中文](CHANGELOG.zh-CN.md)

# Changelog

## [2.1] Console 18081, API 8081 - 2026-09-09

- Unify source defaults, YAML example, bridge/host Compose, Dockerfile, management smoke, OpenAPI/Postman and bilingual docs as requested: console 18081, API 8081; the independent API remains disabled by default and the test instance explicitly exposes both ports.
- Adjust the existing formal 2.1 image on the server via environment variables and port mapping, replacing temporary console port 8083; do not overwrite the Hub image or move v2.1. Preserve the original data volume and authentication, leave GSM unchanged, and keep the cell stopped. Old image EXPOSE 8080 is historical metadata and does not mean it is listening.

## [2.1] Single version-tag policy - 2026-09-09

- Publish future releases with only a version tag, without generating sha-commit/latest aliases; retain OCI revision, Git tag, Release commit/digest and checksum provenance.
- Update preflight, publication, resume and regression tests so historical `source_tag` fields no longer require corresponding Hub tags; never overwrite a published version or modify the existing 2.1 image.
- Add a manual, read-only-by-default legacy 2.1 alias maintenance workflow: after verifying the pinned Release/commit/digest, it can delete a single SHA alias in a targeted way, but never delete the version tag or shared manifest; insufficient permissions fail explicitly. Old v2.1 code is not moved; use the new maintenance workflow for verification after migration.

## [2.1] Formal publication acceptance - 2026-09-09

- Successfully created [v2.1 GitHub Release](https://github.com/addxemmm/lte-system/releases/tag/v2.1); public Docker Hub `2.1` and full SHA tag point to the same verified image; source commit is `a449d7cc57e79b5497525a6e12ebec3ab6737f7e`.
- All publication gates and repeat `resume` acceptance passed; the latter verified source/digest and left artifacts unchanged. See the [bilingual acceptance record](docs/releases/2.1-automation-acceptance.md).
- This is post-release documentation and does not move `v2.1`; the version remains 2.1, with no server deployment, LTE startup or GSM changes. Later entries retain their historical state.

## [2.1] Automated publication workflow - 2026-09-09

- User confirmed Docker Hub is now Public; add verify/build/publish/resume, automatic version-tag publication and branch-only CI.
- Separate credential verification, secret-free build and publication jobs, pin Actions SHAs; pass the same archive after full build and hardware-free smoke, verify identity before upload.
- Embed VERSION in Go and validate Git tag/OCI labels; draft evidence first, record bilingual Release, source/package inventory/checksums and remote digest, support same-artifact resume and refuse version overwrite.
- Add matching patched srsRAN source and build materials to the full image, retain pySIM source; explicitly record public-distribution licensing responsibility and unimplemented SBOM/signing/vulnerability scanning.
- This entry records code changes and does not claim any publication run succeeded; actual status is defined by Actions, Hub digest and GitHub Release. No LTE startup, deployment or GSM changes.

## [2.1] Frontend delivery and release planning - 2026-09-09 (not released)

- Deliver six bilingual console pages, light/dark themes, mobile layout, SVG topology, action confirmation and read-only status; default Web is 8080, and the independent full API 8081 requires explicit enablement. The same-origin management gateway retains optional Bearer authentication, with tokens held only in memory. Synchronize API/OpenAPI/Postman, deployment and frontend tests; detailed evidence in [Web acceptance](docs/WEB_UI_RELEASE_2026-09-09.md), release rules in [RELEASING](docs/RELEASING.md).
- The embedded Web console and backend previously passed a version-2.1 management-plane test in one container; no RF testing was performed. At 2026-09-09 03:11:57 UTC, `ltesystem` was stopped at the user's request (exit 0); neither 8080 nor 8081 is listening, and the volume and image remain.
- Current image ID prefix `afb2118...` came from an uncommitted worktree snapshot with OCI revision `289cb31-worktree-7697670a9d0f`; it is not a build of a subsequently committed Git commit and is not a Docker Hub published image.
- Add a bilingual release process and Release-notes template: keep 2.1 as the historical compatibility version; future formal versions use SemVer (for example 2.1.1) with Git tag `v<VERSION>`, traced through an independent commit, immutable version/SHA tags, digest, SBOM, provenance and license/source gates.
- Docker Hub visibility was selected as Private; namespace, repository and token remain unconfigured; the GitHub Actions publication architecture is planned only, not implemented or enabled. This round created no tag/GitHub Release, built or pushed no formal image, performed no automatic deployment, did not start the cell and did not transmit. `VERSION` remains 2.1.
- Current CI/full Dockerfile use Go 1.22, while the Web-upgrade Dockerfile uses Go 1.26.8; versions are still hard-coded in UI/Compose/build arguments, and formal releases must make them `VERSION`-driven and resolve the toolchain policy. The full Dockerfile currently has no OCI labels, and base images, apt/pip and firmware downloads can drift, so traceability does not equal bit-for-bit reproducibility.
- Formal images include AGPL/GPL components and compatibility firmware; before public distribution, ensure recipients can obtain corresponding source, notices and firmware redistribution authorization. Private GitHub links are insufficient for public Docker Hub recipients, and the whole image must not be labeled MIT without firmware authorization evidence.

## [2.1] Local increment - 2026-09-08 (not deployed)

- Add optional configuration `api_token`: nonempty enables fixed Bearer authentication on all routes, empty allows open access; retain nonempty environment override, and empty environment values do not erase the file configuration.
- Load at startup, compare in constant time, reject duplicate authorization headers and return a standard 401 challenge; fail startup when a selected configuration file is invalid, and do not echo secrets in parse errors.
- Synchronize config examples, bilingual docs, OpenAPI, both Postman JSON files and offline regressions; `VERSION` and default image tag remain 2.1, with no deployment or restart.

> 2.1 was deployed and started at 12:02 UTC on 2026-09-07 with restricted enabled; seven server CTests and read-only smoke passed. Cleaned 12 old LTE tags/6 images, retaining one rollback set and all data. Handset incorrect-APN acceptance remains pending. See the [release evidence](docs/RELEASE_2.1_2026-09-07.md).

## [2.1] - 2026-09-07

- Use the user-selected image number `ltesystem-dep:2.1` (following their 2.0→2.1 numbering) and synchronize `VERSION` and both Compose image defaults. This is not a downgrade from historical 3.0: retain the standard `/api/v1`, multi-UE, subscriber and network management, without restoring old root-path APIs or singleton `/api/v1/ue`; the 3.0 historical record below is retained.
- APN restricted mode is explicitly enabled, with strict default; ship the schema-2 EPC producer and schema 1/2 compatible Go consumer together. Publish normal/restricted only after SPGW confirmation, and drop restricted user-plane traffic in both directions.
- This candidate includes existing working-tree PAP/CHAP weak-password audit, capture-integrity and job-precondition validation differences, independent of APN access policy; dual-source UE online status remains design-only and unimplemented.
- Final Windows/Linux Go/vet/race, Python contracts, full server image build and seven CTests passed, and the image is deployed and started. Preserve the original volume, latest SQNs, RF, bridge/8081; current rollback tag is `ltesystem-dep:rollback-release-2.1-20260907T113519Z`. Handset incorrect-APN acceptance remains to be performed.
- Authentication-audit release boundaries: explicit IMSI requests return 412 due to lack of reliable per-UE credential binding, without leaking credentials or stopping the cell; subscriber database read failure is a service error. Legacy auditing without IMSI remains with `ownership_verified=false`. The two fixes were independently reviewed and passed pre-release tests; per-IMSI auditing is not claimed.
- See the [2.1 release notes](docs/RELEASE_2.1_2026-09-07.md) for detailed scope, test boundaries and executed release/rollback steps. Earlier unreleased entries below remain as historical context.

## Historical unreleased checkpoint: 2026-09-07 restricted access for incorrect APN

- Add `apn_mismatch_policy=strict|restricted`: strict rejection remains the default; after explicitly enabling restricted, valid subscribers with syntactically valid incorrect APNs can get a restricted default bearer; preserve SIM/AKA and block bidirectional user-plane traffic at SPGW.
- Normal/restricted dynamic address classification, session generation validation, failure reclamation and bounded delete retries; normal idle paging retains multi-packet queues.
- EPC snapshot upgrades to schema 2 while Go also reads old schema 1; expose access policy without treating registration as Internet availability. Docs, OpenAPI, Postman and synthetic regressions synchronized.
- No image built or deployed, no server enabled, no RF/SIM changes. See the [feature record](docs/APN_RESTRICTED_ACCESS_2026-09-07.md) for final test and handset acceptance boundaries.

## Unreleased draft: 2026-09-07 capture-integrity diagnostics

- Distinguish incomplete tail records of live S1AP captures, bad format, wrong DLT, incompatible tool and read failures; inspect only a bounded private complete prefix, leaving the source file unchanged.
- Incomplete scans are no longer treated as evidence of no CHAP; responses contain protocol metadata only, with updated standard docs, OpenAPI, Postman assertions and synthetic regression.
- UE dual-source inventory is design-only; authentication extraction/Hashcat is unchanged, and the deployed UE/subscriber contract is preserved.

## [3.0] - 2026-09-07

- Standard API convergence: remove old root-path APIs and singleton `/api/v1/ue`; provide `/api/v1/ues`, lookup by IMSI, subscriber management and network planning; synchronize OpenAPI, Postman and migration docs.
- Multi-terminal state comes from an atomic snapshot of the current EPC context bound to process and startup generation; distinguish missing, stale, stopped, registered and radio-connected states, instead of combining historical logs from different terminals.
- Strictly validate the actual APN; explicitly incorrect APNs no longer fall back and pass; omitted APN uses the configured default, matching is case-insensitive.
- Fix dynamic IP reclamation, address-pool exhaustion handling and GTP session association; preserve ECM idle addresses and validate binding between uplink TEID and source IPv4.
- Configurable private-network `/24` UE address pool and inter-terminal isolation/access; rules are scoped to the current network namespace and managed by the startup lifecycle. Retain bridge and API-port-only publishing.
- Subscriber and SIM changes require a stopped cell; atomic database writes preserve existing SQNs and responses do not return keys; Postman's default empty start request inherits the verified DNS and uplink settings.
- This release does not introduce multiple APNs, multiple VLANs or group-based routing; compiled capacity is not a field concurrency performance guarantee for BlackSDR/VM. See [multi-UE migration and validation](docs/MULTI_UE_2026-09-07.md).

## 2026-09-06 LAN access correction

- Per the user request, restore the Compose default listener to `0.0.0.0:8081` for direct server-IP access; retain existing authentication configuration and `LTE_LISTEN` override capability.

## 2026-09-06 Audit hardening

- Fix child-process races, mistaken kills, resource leaks and startup cancellation rollback.
- Serialize SIM/subscriber writes, reject credential conflicts and fix CSV boundaries.
- Strict JSON, atomic concurrent uploads, unified 413 and complete request auditing.
- Fresh deployment snapshots, private-data exclusion, loopback defaults, rollback images and protected data volumes.
- Windows/Linux race, mock and isolated server HTTP validation passed; real RF/SIM programming was not executed.
- See the [audit and release report](docs/AUDIT_2026-09-06.md).


All notable changes to this project are documented here. Versioning:
`VERSION` file + `ltesystem-dep:<VERSION>` image tag.

## [2.0] - 2026-09-05

Full rebuild on the Ubuntu SDR host, validated end-to-end (CPE attach, authentication, IP, NAT, DNS, packet capture).

- Go + srsRAN_4G (`release_23_11`): 9 tool API behaviors retained (`message_id` semantics), plus `GET /healthz`, `/status`, `/profile`
- Flexible `/writesim` (all card parameters optional) and `/start` (`sdr/device_args/gains/n_prb/net names/dns`, saved profile inheritance, empty-body reuse of last configuration via `/data/last_start.json`)
- srsRAN_4G compatibility fixes (found live): `drb.conf`→`rb.conf`, upstream `rr.conf` format, explicit per-band `ul_earfcn` (upstream TDD derivation broken)
- VM USB tuning: B210 automatic `device_args`, default 5MHz (`n_prb 25`), zombie-proof process tracking
- Docker multi-stage image (1.53GB, down from 3.46GB), FPGA stock/compat switching, atomic config seeding, DOCKER-USER forwarding + MSS clamp automation
- Docs: QUICKSTART/RULES/API reference/SIM/SDR/MIGRATION + golden EPC sample

## [1.x] - 2023 (legacy, EOL)

v1.x Python + srsLTE, manual container, `legacy-python-workspace/` saved profile. See [`docs/legacy/`](docs/legacy). No longer maintained; no security fixes.
