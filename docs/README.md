[English](README.md) | [简体中文](README.zh-CN.md)

# docs — Documentation Index

Documentation describes the current **2.1** release line. Active guides are
available in English and Chinese. Dated historical records, archived legacy
documents and legal notice/license files retain their original format. Start
with QUICKSTART, then the operator's guide, then the topic references. Commands
that touch Docker, SDR or RF run on the SDR server.

## Start here

| Document | Contents |
|---|---|
| [../README.md](../README.md) | Project overview, features, architecture, requirements, quick start, configuration summary and doc map |
| [QUICKSTART.md](QUICKSTART.md) | Shortest path: inspect, reuse saved profile, handset APN setup, multi-UE check, stop |
| [USAGE.md](USAGE.md) | Complete operator manual for the six-page console and `/api/v1`: workflows, diagnostics, SIM/subscribers, capture/audit, restricted APN, safe shutdown |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Symptom → check → action tables, error codes, logs, safe recovery, FAQ |

## Reference

| Document | Contents |
|---|---|
| [CONFIGURATION.md](CONFIGURATION.md) | Environment variables, private YAML, Compose overlays, ports, storage paths and precedence |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Go packages, embedded console/gateway, lifecycle, network plan, data ownership and trust boundaries |
| [API.md](API.md) | Complete `/api/v1` contract: envelopes, status codes, errors, fields and pagination |
| [api/openapi.yaml](api/openapi.yaml) | Machine-readable OpenAPI 3.0 contract |
| [../postman/README.md](../postman/README.md) | Postman collections, variables, token rules and assertion interpretation |
| [WEB_UI.md](WEB_UI.md) | Console gateway scope, listeners, token handling, Host/Origin/TLS and start/stop rules |
| [RULES.md](RULES.md) | Persistence, lifecycle, multi-UE and network rules |
| [SIM.md](SIM.md) | SIM programming, no-reader path, card profiles and reader troubleshooting |
| [SDR.md](SDR.md) | USRP B210 genuine/BlackSDR FPGA switching, bladeRF, antennas, RF parameters and common errors |

## Operations and evidence

| Document | Contents |
|---|---|
| [DEPLOY.md](DEPLOY.md) | Server deploy, volume backup, build paths, test modes, rollback, management-only boot |
| [PORTS_2026-09-09.md](PORTS_2026-09-09.md) | Current source defaults UI 18081 / API 8081 and port migration acceptance |
| [WEB_UI_RELEASE_2026-09-09.md](WEB_UI_RELEASE_2026-09-09.md) | 2.1 console acceptance and requested shutdown record |
| [RELEASE_2.1_2026-09-07.md](RELEASE_2.1_2026-09-07.md) | 2.1 deployment, restricted policy, evidence and rollback notes |
| [RELEASING.md](RELEASING.md) | Version policy, GitHub/Docker Hub automation, verify/build/publish/resume and retry rules |
| [releases/2.1-automation-acceptance.md](releases/2.1-automation-acceptance.md) | Formal publication, digest and idempotent resume evidence |
| [releases/2.1.md](releases/2.1.md) | Historical 2.1 release notes; current ports are in PORTS_2026-09-09 and DEPLOY |
| [releases/TEMPLATE.md](releases/TEMPLATE.md) | Bilingual template for future formal releases |
| [../CHANGELOG.md](../CHANGELOG.md) | Bilingual change history |
| [MIGRATION.md](MIGRATION.md) | v1 Python → Go mapping, schema/API generations and historical migrations |
| [AUDIT_2026-09-06.md](AUDIT_2026-09-06.md) | Historical code/security audit and hardening notes |
| [../AGENTS.md](../AGENTS.md) · [../CONTRIBUTING.md](../CONTRIBUTING.md) · [../SECURITY.md](../SECURITY.md) | Development rules, contribution checks and security policy |

## Feature and verification notes

| Document | Contents |
|---|---|
| [MULTI_UE_2026-09-07.md](MULTI_UE_2026-09-07.md) | Multi-UE snapshots, APN fixes, network isolation and validation |
| [UE_DIAGNOSTICS_2026-09-06.md](UE_DIAGNOSTICS_2026-09-06.md) | Handset attach/NAS issues and RF A–B–A evidence |
| [NETWORK_DIAGNOSTICS_2026-09-07.md](NETWORK_DIAGNOSTICS_2026-09-07.md) | Connectivity diagnostics, DNS findings and bridge validation |
| [CAPTURE_INTEGRITY_2026-09-07.md](CAPTURE_INTEGRITY_2026-09-07.md) | Live capture integrity diagnostics and delivery limits |
| [APN_RESTRICTED_ACCESS_2026-09-07.md](APN_RESTRICTED_ACCESS_2026-09-07.md) | Restricted APN policy design, schemas and verification scope |
| [RADIO_STABILITY_2026-09-07.md](RADIO_STABILITY_2026-09-07.md) | Intermittent handset service loss, logging load, APN rejection semantics |
| [UE_PRESENCE_DESIGN_2026-09-07.md](UE_PRESENCE_DESIGN_2026-09-07.md) | Unimplemented dual-source UE presence design |
| [../deploy/README.md](../deploy/README.md) · [../deploy/docker/README.md](../deploy/docker/README.md) | Deployment artifacts and Docker build/compose guide |
| [../configs/README.md](../configs/README.md) | `user_db.csv` format, seed examples and config files |
| [../scripts/README.md](../scripts/README.md) | Sync, packaging and release script usage |
| [../postman/README.md](../postman/README.md) | Full collection and read-only smoke collection |
| [samples/README.md](samples/README.md) | Real attach logs and test-SIM ATR samples |
| [legacy/README.md](legacy/README.md) | Archived early Chinese docs (historical only) |
| [images/](images/) | Architecture diagrams and SIM-writing figures |
| [../NOTICE.md](../NOTICE.md) · [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) · [../LICENSE](../LICENSE) | Third-party terms and project license |

## Conventions

- Runtime/image version remains `2.1`; API v3 and schema 1/2 are separate
  contract labels. Dated records are historical evidence, not current
  instructions.
- Physical RF, handset Internet behavior and restricted-APN handset behavior
  are separate acceptance items from automated tests and API smoke checks.
- Never commit real tokens, IMSIs, Ki/OPc, host addresses, captures or logs.
