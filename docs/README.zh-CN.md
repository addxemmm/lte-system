[English](README.md) | [简体中文](README.zh-CN.md)

# docs — 文档索引

全部文档对应当前 **2.1** 发布线。现行指南提供中英文两个版本；带日期的历史记录、归档旧文档
与法律声明/许可文件保留原有形式。建议按“快速开始 → 使用手册 → 专题参考”阅读；涉及
Docker、SDR 或射频的命令仅在服务器执行。

## 入门

| 文档 | 内容 |
|---|---|
| [../README.zh-CN.md](../README.zh-CN.md) | 项目总览、特性、架构、环境要求、快速开始、配置摘要与文档导航 |
| [QUICKSTART.zh-CN.md](QUICKSTART.zh-CN.md) | 最短入网流程：检查、复用保存配置、手机 APN 设置、多 UE 检查与停止 |
| [USAGE.zh-CN.md](USAGE.zh-CN.md) | 六页控制台与 `/api/v1` 的完整操作手册：工作流、诊断、SIM/订户、抓包/审计、受限 APN 与安全停机 |
| [TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md) | 现象 → 检查 → 处理表、错误码、日志、安全恢复与常见问题 |

## 参考

| 文档 | 内容 |
|---|---|
| [CONFIGURATION.zh-CN.md](CONFIGURATION.zh-CN.md) | 环境变量、私有 YAML、Compose overlay、端口、存储路径与优先级 |
| [ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md) | Go 包、内嵌控制台/网关、生命周期、网络规划、数据归属与信任边界 |
| [API.zh-CN.md](API.zh-CN.md) | 完整的 `/api/v1` 契约：响应信封、状态码、错误、字段与分页 |
| [api/openapi.yaml](api/openapi.yaml) | 机器可读的 OpenAPI 3.0 契约 |
| [../postman/README.zh-CN.md](../postman/README.zh-CN.md) | Postman 集合、变量、令牌规则与断言解读 |
| [WEB_UI.zh-CN.md](WEB_UI.zh-CN.md) | 控制台网关范围、监听、令牌处理、Host/Origin/TLS 与启停规则 |
| [RULES.zh-CN.md](RULES.zh-CN.md) | 持久化、生命周期、多 UE 与网络规则 |
| [SIM.zh-CN.md](SIM.zh-CN.md) | 写卡、无读卡器路径、卡型配置与读卡器排障 |
| [SDR.zh-CN.md](SDR.zh-CN.md) | USRP B210 正版/BlackSDR FPGA 切换、bladeRF、天线、射频参数与常见错误 |

## 运维与记录

| 文档 | 内容 |
|---|---|
| [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) | 服务器部署、卷备份、构建路径、测试模式、回滚与纯管理启动 |
| [PORTS_2026-09-09.md](PORTS_2026-09-09.md) | 当前源码默认 UI 18081 / API 8081 与端口迁移验收 |
| [WEB_UI_RELEASE_2026-09-09.md](WEB_UI_RELEASE_2026-09-09.md) | 2.1 控制台验收与按要求执行的停机记录 |
| [RELEASE_2.1_2026-09-07.md](RELEASE_2.1_2026-09-07.md) | 2.1 部署、受限策略、证据与回滚说明 |
| [RELEASING.zh-CN.md](RELEASING.zh-CN.md) | 版本策略、GitHub/Docker Hub 自动化、校验/构建/发布/续跑与重试规则 |
| [releases/2.1-automation-acceptance.md](releases/2.1-automation-acceptance.md) | 正式发布、digest 与幂等续跑证据 |
| [releases/2.1.md](releases/2.1.md) | 历史 2.1 发布说明；当前端口见 PORTS_2026-09-09 与 DEPLOY |
| [releases/TEMPLATE.md](releases/TEMPLATE.md) | 未来正式发布的中英双语模板 |
| [../CHANGELOG.zh-CN.md](../CHANGELOG.zh-CN.md) | 中英双语变更历史 |
| [MIGRATION.zh-CN.md](MIGRATION.zh-CN.md) | v1 Python → Go 映射、schema/API 代际与历史迁移 |
| [AUDIT_2026-09-06.md](AUDIT_2026-09-06.md) | 历史代码/安全审计与加固说明 |
| [../AGENTS.zh-CN.md](../AGENTS.zh-CN.md) · [../CONTRIBUTING.zh-CN.md](../CONTRIBUTING.zh-CN.md) · [../SECURITY.zh-CN.md](../SECURITY.zh-CN.md) | 开发规范、贡献检查与安全政策 |

## 功能与专项验证

| 文档 | 内容 |
|---|---|
| [MULTI_UE_2026-09-07.md](MULTI_UE_2026-09-07.md) | 多 UE 快照、APN 修复、网络隔离与验证 |
| [UE_DIAGNOSTICS_2026-09-06.md](UE_DIAGNOSTICS_2026-09-06.md) | 手机入网/NAS 问题与射频 A–B–A 证据 |
| [NETWORK_DIAGNOSTICS_2026-09-07.md](NETWORK_DIAGNOSTICS_2026-09-07.md) | 连通性诊断、DNS 发现与 bridge 验证 |
| [CAPTURE_INTEGRITY_2026-09-07.md](CAPTURE_INTEGRITY_2026-09-07.md) | 活跃抓包完整性诊断与交付限制 |
| [APN_RESTRICTED_ACCESS_2026-09-07.md](APN_RESTRICTED_ACCESS_2026-09-07.md) | 受限 APN 策略设计、schema 与验证范围 |
| [RADIO_STABILITY_2026-09-07.md](RADIO_STABILITY_2026-09-07.md) | 手机间歇性掉服务、日志负载与 APN 拒绝语义 |
| [UE_PRESENCE_DESIGN_2026-09-07.md](UE_PRESENCE_DESIGN_2026-09-07.md) | 未上线的双来源 UE 在线状态设计 |
| [../deploy/README.zh-CN.md](../deploy/README.zh-CN.md) · [../deploy/docker/README.zh-CN.md](../deploy/docker/README.zh-CN.md) | 部署物与 Docker 构建/编排说明 |
| [../configs/README.zh-CN.md](../configs/README.zh-CN.md) | `user_db.csv` 格式、种子示例与配置文件 |
| [../scripts/README.zh-CN.md](../scripts/README.zh-CN.md) | 同步、打包与发布脚本用法 |
| [../postman/README.zh-CN.md](../postman/README.zh-CN.md) | 完整集合与只读冒烟集合 |
| [samples/README.zh-CN.md](samples/README.zh-CN.md) | 真实入网日志与测试 SIM ATR 样本 |
| [legacy/README.md](legacy/README.md) | 早期中文文档存档（仅历史用途） |
| [images/](images/) | 架构图与写卡示意图 |
| [../NOTICE.md](../NOTICE.md) · [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) · [../LICENSE](../LICENSE) | 第三方条款与项目许可 |

## 文档约定

- 运行/镜像版本保持 `2.1`；API v3 与 schema 1/2 是独立的契约标签。带日期的记录是历史证据，
  不是当前操作指引。
- 物理射频、手机上网行为与受限 APN 手机行为是与自动化测试及 API 冒烟分开的验收项。
- 不得提交真实令牌、IMSI、Ki/OPc、主机地址、抓包或日志。
