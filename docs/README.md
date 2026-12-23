# docs — 文档索引 Docs Index

All documents are bilingual (English + Chinese) and describe the current
**2.1** release line. Start with QUICKSTART, then the operator's guide, then the
topic references. Commands that touch Docker, SDR or RF run on the SDR server.
全部文档为中英双语，对应当前 2.1 发布线；建议按“快速开始 → 使用手册 → 专题参考”
阅读，涉及 Docker、SDR 或射频的命令仅在服务器执行。

## Start here / 入门

| Document / 文档 | Contents / 内容 |
|---|---|
| [../README.md](../README.md) | Project overview, features, architecture, requirements, quick start, configuration summary and doc map / 项目总览、特性、架构、环境、快速开始与文档导航 |
| [QUICKSTART.md](QUICKSTART.md) | Shortest path: inspect, reuse saved profile, handset APN setup, multi-UE check, stop / 最短入网流程 |
| [USAGE.md](USAGE.md) | Complete operator manual for the six-page console and `/api/v1`: workflows, diagnostics, SIM/subscribers, capture/audit, restricted APN, safe shutdown / 完整使用说明 |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Symptom → check → action tables, error codes, logs, safe recovery, FAQ / 现象、检查、处理、错误码与常见问题 |

## Reference / 参考

| Document / 文档 | Contents / 内容 |
|---|---|
| [CONFIGURATION.md](CONFIGURATION.md) | Environment variables, private YAML, Compose overlays, ports, storage paths and precedence / 配置总表 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Go packages, embedded console/gateway, lifecycle, network plan, data ownership and trust boundaries / 架构与边界 |
| [API.md](API.md) | Complete `/api/v1` contract: envelopes, status codes, errors, fields and pagination / 完整 API 契约 |
| [api/openapi.yaml](api/openapi.yaml) | Machine-readable OpenAPI 3.0 contract / 机器可读契约 |
| [../postman/README.md](../postman/README.md) | Postman collections, variables, token rules and assertion interpretation / Postman 使用说明 |
| [WEB_UI.md](WEB_UI.md) | Console gateway scope, listeners, token handling, Host/Origin/TLS and start/stop rules / 控制台与端口契约 |
| [RULES.md](RULES.md) | Persistence, lifecycle, multi-UE and network rules / 使用规则 |
| [SIM.md](SIM.md) | SIM programming, no-reader path, card profiles and reader troubleshooting / 写卡说明 |
| [SDR.md](SDR.md) | USRP B210 genuine/BlackSDR FPGA switching, bladeRF, antennas, RF parameters and common errors / 射频指南 |

## Operations and evidence / 运维与记录

| Document / 文档 | Contents / 内容 |
|---|---|
| [DEPLOY.md](DEPLOY.md) | Server deploy, volume backup, build paths, test modes, rollback, management-only boot / 部署、备份、构建与回滚 |
| [PORTS_2026-09-09.md](PORTS_2026-09-09.md) | Current source defaults UI 18081 / API 8081 and port migration acceptance / 端口统一记录 |
| [WEB_UI_RELEASE_2026-09-09.md](WEB_UI_RELEASE_2026-09-09.md) | 2.1 console acceptance and requested shutdown record / 控制台验收与停机记录 |
| [RELEASE_2.1_2026-09-07.md](RELEASE_2.1_2026-09-07.md) | 2.1 deployment, restricted policy, evidence and rollback notes / 2.1 发布记录 |
| [RELEASING.md](RELEASING.md) | Version policy, GitHub/Docker Hub automation, verify/build/publish/resume and retry rules / 发布管理 |
| [releases/2.1-automation-acceptance.md](releases/2.1-automation-acceptance.md) | Formal publication, digest and idempotent resume evidence / 正式发布验收 |
| [releases/2.1.md](releases/2.1.md) | Historical 2.1 release notes; current ports are in PORTS_2026-09-09 and DEPLOY / 历史发布说明 |
| [releases/TEMPLATE.md](releases/TEMPLATE.md) | Bilingual template for future formal releases / 发布记录模板 |
| [../CHANGELOG.md](../CHANGELOG.md) | Bilingual change history / 变更记录 |
| [MIGRATION.md](MIGRATION.md) | v1 Python → Go mapping, schema/API generations and historical migrations / 架构与接口迁移 |
| [AUDIT_2026-09-06.md](AUDIT_2026-09-06.md) | Historical code/security audit and hardening notes / 历史审查与加固 |
| [../AGENTS.md](../AGENTS.md) · [../CONTRIBUTING.md](../CONTRIBUTING.md) · [../SECURITY.md](../SECURITY.md) | Development rules, contribution checks and security policy / 开发规范、贡献与安全政策 |

## Feature and verification notes / 功能与专项验证

| Document / 文档 | Contents / 内容 |
|---|---|
| [MULTI_UE_2026-09-07.md](MULTI_UE_2026-09-07.md) | Multi-UE snapshots, APN fixes, network isolation and validation / 多终端、APN 与隔离 |
| [UE_DIAGNOSTICS_2026-09-06.md](UE_DIAGNOSTICS_2026-09-06.md) | Handset attach/NAS issues and RF A–B–A evidence / 入网诊断与射频证据 |
| [NETWORK_DIAGNOSTICS_2026-09-07.md](NETWORK_DIAGNOSTICS_2026-09-07.md) | Connectivity diagnostics, DNS findings and bridge validation / 网络诊断与 DNS |
| [CAPTURE_INTEGRITY_2026-09-07.md](CAPTURE_INTEGRITY_2026-09-07.md) | Live capture integrity diagnostics and delivery limits / 抓包完整性 |
| [APN_RESTRICTED_ACCESS_2026-09-07.md](APN_RESTRICTED_ACCESS_2026-09-07.md) | Restricted APN policy design, schemas and verification scope / 受限 APN 设计 |
| [RADIO_STABILITY_2026-09-07.md](RADIO_STABILITY_2026-09-07.md) | Intermittent handset service loss, logging load, APN rejection semantics / 无线稳定性记录 |
| [UE_PRESENCE_DESIGN_2026-09-07.md](UE_PRESENCE_DESIGN_2026-09-07.md) | Unimplemented dual-source UE presence design / 未上线设计 |
| [../deploy/README.md](../deploy/README.md) · [../deploy/docker/README.md](../deploy/docker/README.md) | Deployment artifacts and Docker build/compose guide / 部署物与 Docker 详解 |
| [../configs/README.md](../configs/README.md) | `user_db.csv` format, seed examples and config files / 订户库格式与配置 |
| [../scripts/README.md](../scripts/README.md) | Sync, packaging and release script usage / 脚本说明 |
| [../postman/README.md](../postman/README.md) | Full collection and read-only smoke collection / Postman 集合说明 |
| [samples/README.md](samples/README.md) | Real attach logs and test-SIM ATR samples / 真机样本 |
| [legacy/README.md](legacy/README.md) | Archived early Chinese docs (historical only) / 早期文档存档 |
| [images/](images/) | Architecture diagrams and SIM-writing figures / 架构图与写卡图 |
| [../NOTICE.md](../NOTICE.md) · [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) · [../LICENSE](../LICENSE) | Third-party terms and project license / 第三方说明与许可 |

## Conventions / 文档约定

- Runtime/image version remains `2.1`; API v3 and schema 1/2 are separate
  contract labels. Dated records are historical evidence, not current
  instructions. 运行版本、API 代际与 schema 版本含义不同；带日期文档是历史记录。
- Physical RF, handset Internet behavior and restricted-APN handset behavior
  are separate acceptance items from automated tests and API smoke checks.
  自动化测试与只读 smoke 不代表真机射频或上网验收。
- Never commit real tokens, IMSIs, Ki/OPc, host addresses, captures or logs.
  不提交真实密钥、身份、地址、抓包或日志。
