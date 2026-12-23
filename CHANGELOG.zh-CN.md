[English](CHANGELOG.md) | [简体中文](CHANGELOG.zh-CN.md)

# 更新日志

## [2.1] 前端 18081、后端 8081 - 2026-09-09

- 按用户指定统一源码默认值、YAML example、bridge/host Compose、Dockerfile、管理 smoke、OpenAPI/Postman 与中英文档：前端 18081，后端 8081；独立后端仍默认不启用，测试实例显式开放双端口。
- 服务器通过环境变量与端口映射调整已有正式 2.1 镜像，替换临时前端 8083；不覆盖 Hub 镜像或移动 v2.1。原数据卷和鉴权保留，GSM 不变，小区仍停止。旧镜像的 EXPOSE 8080 是历史元数据，不代表仍在监听。

## [2.1] Docker Hub 单版本标签 - 2026-09-09

- 按用户要求，后续发布仅创建版本号标签，不生成 sha-commit/latest 别名；保留 OCI revision、Git tag、Release commit/digest 和校验和溯源。
- 更新预检、发布、恢复和回归，历史 source_tag 字段不再要求对应 Hub 标签；不覆盖已发布版本或改动现有 2.1 镜像。
- 增加仅手动执行、默认只读的旧 2.1 别名维护流程：核对固定 Release/commit/digest 后可定向删除单个 SHA 别名，禁止删除版本号或共享 manifest；权限不足时明确失败。旧 v2.1 代码不移动，迁移后核对使用新维护流程。

## [2.1] 正式发布验收 - 2026-09-09

- 已成功生成 [v2.1 GitHub Release](https://github.com/addxemmm/lte-system/releases/tag/v2.1)，公开 Docker Hub 的 `2.1` 与完整 SHA tag 指向同一已验证镜像；源码 commit 为 `a449d7cc57e79b5497525a6e12ebec3ab6737f7e`。
- 全部发布门禁与重复 `resume` 验收成功，后者核对源码/digest 后保持产物不变。详见 [完整双语验收记录](docs/releases/2.1-automation-acceptance.md)。
- 本条为发版后补充文档，不移动 `v2.1`；版本保持 2.1，本次没有部署服务器、启动 LTE 或改动 GSM。后续条目保留当时的历史状态。

## [2.1] 自动发布流程 - 2026-09-09

- 用户确认 Docker Hub 改为 Public；新增 verify/build/publish/resume，版本 tag 自动发布，普通分支仅 CI。
- 分离凭据验证、无 Secrets 构建和发布 job，固定 Actions SHA；全量构建与无硬件 smoke 后传递同一归档，校验身份再上传。
- VERSION 内嵌到 Go，校验 Git tag/OCI 标签；草稿先存证，记录双语 Release、源码/包清单/校验和及远端 digest，支持同产物恢复，拒绝版本覆盖。
- 完整镜像内新增匹配 patched srsRAN 源码与构建材料，保留 pySIM 源码；公开分发许可责任与尚未实现的 SBOM/签名/漏洞扫描明确记录。
- 此条为代码变更记录，不代表任何发布运行成功；实际状态以 Actions、Hub digest 与 GitHub Release 为准。不启动 LTE、不部署或改动 GSM。

## [2.1] 前端交付与发布规划 - 2026-09-09

- 交付六页中英管理台、深浅主题、移动布局、SVG 拓扑、操作确认与只读状态；默认 Web 8080，独立完整 API 8081 需显式启用。同源管理网关沿用可选 Bearer 鉴权，Token 仅存内存。同步 API/OpenAPI/Postman、部署和前端测试；详细证据见 [Web 验收](docs/WEB_UI_RELEASE_2026-09-09.md)，发布规则见 [RELEASING](docs/RELEASING.zh-CN.md)。
- 内嵌 Web 管理台与后端同容器的 2.1 管理面测试此前已成功；未执行 RF 测试。2026-09-09 03:11:57 UTC 已按用户请求停止 `ltesystem`（exit 0），8080/8081 均无监听，数据卷和镜像保留。
- 当前镜像 ID 前缀 `afb2118...` 来自未提交工作树快照，OCI revision 为 `289cb31-worktree-7697670a9d0f`；它不是随后提交的 Git commit 的构建产物，也不是 Docker Hub 已发布镜像。
- 新增中英双语发布流程与 Release notes 模板：2.1 保持历史兼容版本，未来正式版本使用 SemVer（如 2.1.1）且 Git tag 为 `v<VERSION>`，以独立提交、不可变版本/SHA tag、digest、SBOM、provenance 和许可/源码门禁追溯。
- Docker Hub 已选 Private；namespace、仓库和 Token 仍待配置；GitHub Actions 发布架构仅为规划，尚未实现或启用。本次没有创建 tag/GitHub Release、构建或推送正式镜像、自动部署、启动小区或发射。`VERSION` 仍为 2.1。
- 当前 CI/完整 Dockerfile 使用 Go 1.22，Web 增量 Dockerfile 使用 Go 1.26.8；版本仍在 UI/Compose/构建参数硬编码，正式发布前必须统一为 `VERSION` 驱动并解决工具链策略。完整 Dockerfile 当前无 OCI labels，且基础镜像、apt/pip 与固件下载可漂移，因此可追溯不等于逐位可复现。
- 正式镜像包含 AGPL/GPL 组件与兼容固件；公开分发前必须确认接收者可获取对应源码、notices 与固件再分发授权。私有 GitHub 链接不足以服务公开 Docker Hub 接收者，缺少固件授权证据时不得把整镜像标为 MIT。

## [2.1] 本地增量 - 2026-09-08

- 配置文件新增可选 `api_token`；非空启用全部路由的固定 Bearer 鉴权，空值开放；保留非空环境变量覆盖，空环境变量不清除文件配置。
- 启动加载、常量时间比较、重复鉴权头拒绝和标准 401 challenge；指定配置文件失效时启动失败，解析错误不回显秘密。
- 同步配置示例、中英文档、OpenAPI、两份 Postman JSON 与离线回归；`VERSION`、镜像默认 tag 保持 2.1，未部署或重启。

> 2.1 已于 2026-09-07 12:02 UTC 部署并启动，restricted 生效；服务器七项 CTest 与只读 smoke 通过。清理 12 个旧 LTE 标签/6 个镜像，保留一套回滚与全部数据。手机错误 APN 验收仍待进行。详见 [发布证据](docs/RELEASE_2.1_2026-09-07.md)。

## [2.1] - 2026-09-07

- 本次使用用户指定镜像编号 `ltesystem-dep:2.1`（按 2.0→2.1 编号），同步 `VERSION` 和两种 Compose 的镜像默认值。这不是从历史 3.0 降级：保留标准 `/api/v1`、多 UE、订户和网络管理，旧根路径接口与单条 `/api/v1/ue` 不恢复；下方 3.0 历史记录保留。
- APN restricted 显式启用，strict 默认；配套交付 schema-2 EPC producer 与兼容 schema 1/2 的 Go 消费端。SPGW 确认后才发布 normal/restricted，受限用户面双向丢弃。
- 本次候选包含工作树中既有的 PAP/CHAP 弱口令审计、抓包完整性和作业前置校验差异，独立于 APN 接入策略；UE 双源在线状态仍仅有设计、未实现。
- 已完成最终 Windows/Linux Go/vet/race、Python 契约、服务器完整镜像构建与七项 CTest，并部署启动。保留原卷、最新 SQN、RF、bridge/8081；当前回滚标签为 `ltesystem-dep:rollback-release-2.1-20260907T113519Z`。手机错误 APN 验收待执行。
- 认证审计发布边界：显式 IMSI 请求因缺少可靠逐 UE 凭据绑定返回 412，不泄凭据、不停小区；订户数据库读取失败为服务错误。无 IMSI 的 legacy 审计保留，ownership_verified=false。两项修复已独立复核并通过发布前测试；不宣称支持按 IMSI 审计。
- 详细范围、测试边界与已执行发布/回滚步骤见 [2.1 发布说明](docs/RELEASE_2.1_2026-09-07.md)。以下较早的未发布条目保留为历史上下文。

## 历史未发布检查点：2026-09-07 错误 APN 受限接入

- 新增 `apn_mismatch_policy=strict|restricted`：默认保持严格拒绝，明确启用 restricted 后，合法订户的格式合法错误 APN 可获得受限默认承载；保留 SIM/AKA，并在 SPGW 阻断双向用户面。
- 普通/受限动态地址分类、会话代次校验、失败回收与有界删除重试；正常 idle 寻呼保留多包队列。
- EPC 快照升级 schema 2，Go 同时读取旧 schema 1；公开访问策略但不把注册当作 Internet 可用性。文档、OpenAPI、Postman 和合成回归同步。
- 未构建部署镜像、未启用服务器或修改 RF/SIM。最终测试与手机验收边界见 [专项记录](docs/APN_RESTRICTED_ACCESS_2026-09-07.md)。

## 未发布草稿：2026-09-07 抓包完整性诊断

- 区分活跃 S1AP 抓包的未完成尾 record、坏格式、错误 DLT、工具不兼容与读取失败；只检查有界私有完整前缀，源文件不变。
- 不完整扫描不再被当作无 CHAP 证据；响应只含协议元数据，更新标准文档、OpenAPI、Postman 断言与合成回归。
- UE 双源清单仅交付设计，认证提取/Hashcat 未修改，现行 UE/subscriber 契约保持。

## [3.0] - 2026-09-07

- 标准接口收敛：删除根路径旧接口和单条 `/api/v1/ue`；提供 `/api/v1/ues`、按 IMSI 查询、订户管理与网络规划；同步 OpenAPI、Postman 和迁移文档。
- 多终端状态来自 EPC 当前上下文原子快照，绑定进程和启动代次；区分缺失、过期、停止、注册与无线连接状态，不再拼接不同终端的历史日志。
- 严格校验实际 APN，显式错误 APN 不再回落放行；省略 APN 使用配置的默认值，匹配不区分大小写。
- 修复动态 IP 回收、地址池耗尽处理和 GTP 会话关联；保持 ECM idle 地址并验证上行 TEID 与源 IPv4 的绑定。
- 可配置私网 `/24` UE 地址池和终端间隔离/互访；规则限定当前网络命名空间并由启动生命周期管理。保留 bridge 和仅发布 API 端口。
- 订户与写卡变更必须停站，原子卡库写入保留已有 SQN，响应不返回密钥；Postman 默认空启动请求继承已验证的 DNS 和上行配置。
- 本次不引入多 APN、多 VLAN 或按组路由；编译容量不是 BlackSDR/虚拟机现场并发性能保证。详见 [多终端迁移与验证](docs/MULTI_UE_2026-09-07.md)。

## 2026-09-06 局域网访问修正

- 按用户要求将 Compose 默认监听恢复为 `0.0.0.0:8081`，可直接通过服务器 IP 访问；保留现有鉴权配置及 `LTE_LISTEN` 覆盖能力。

## 2026-09-06 审查加固

- 修复子进程竞态、误杀、资源泄漏和启动取消回滚。
- 串行化 SIM/订户写入，拒绝认证冲突，修复 CSV 边界。
- 严格 JSON、原子并发上传、统一 413、完整请求审计。
- 独立部署快照、私有数据排除、回环默认值、可回滚镜像及受保护数据卷。
- Windows/Linux race、mock 和服务器隔离 HTTP 验证通过；真实 RF/写卡未执行。
- 详见 [审查与发布记录](docs/AUDIT_2026-09-06.md)。


本项目的所有重要变更都记录在这里。版本规则：
`VERSION` 文件 + `ltesystem-dep:<VERSION>` 镜像 tag。

## [2.0] - 2026-09-05

在 Ubuntu SDR 主机上完整重建，已端到端验证（CPE 入网、鉴权、IP、NAT、DNS、抓包）。

- Go + srsRAN_4G（`release_23_11`）：9 个工具 API 行为保留（`message_id` 语义），新增 `GET /healthz`、`/status`、`/profile`
- 灵活的 `/writesim`（所有卡参数可选）和 `/start`（`sdr/device_args/gains/n_prb/net names/dns`、存档 saved profile 继承、经由 `/data/last_start.json` 空包体重用上次配置）
- srsRAN_4G 兼容性修复（现场发现）：`drb.conf`→`rb.conf`、上游 `rr.conf` 格式、每频段显式 `ul_earfcn`（上游 TDD 推导损坏）
- 虚拟机 USB 调优：B210 自动 `device_args`、默认 5MHz（`n_prb 25`）、防僵尸进程跟踪
- Docker 多段镜像（1.53GB，原 3.46GB）、FPGA stock/compat 切换、原子化配置种子 seeding、DOCKER-USER 转发 + MSS clamp 自动化
- 文档：QUICKSTART/RULES/API 参考/SIM/SDR/MIGRATION + 金牌 EPC 样本

## [1.x] - 2023（历史，EOL）

v1.x Python + srsLTE，手工容器，`legacy-python-workspace/` 存档 saved profile。见 [`docs/legacy/`](docs/legacy)。不再维护；无安全修复。
