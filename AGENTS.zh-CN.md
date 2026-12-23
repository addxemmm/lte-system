[English](AGENTS.md) | [简体中文](AGENTS.zh-CN.md)

# AGENTS.md — lte-system 开发规范

> 开发机只负责代码编辑、文档与 git 管理；**不要在开发机运行射频、docker、常驻服务**。一切构建镜像、启动基站、写卡、抓包验证都在 SDR 服务器（本文示例 `192.0.2.10`）上执行。

## 1. 并发与 subagent

- 独立工作流优先并行：收到多域任务时，用 Task 工具同时起 `explore`/`general` 子代理（如：srsRAN 调研 × 旧逻辑盘点 × 布局设计），主会话只做合并与裁决。
- 子代理 prompt 必须包含：工作目录、目标文件、输出上限（800–1500 字）、“只调研/只设计，不写实现”或相反的明确交付物，避免返工。
- 不要把同一文件的读写分给两个并行代理；合并后再做串行 edit。

## 2. 交接

- 跨会话交接只认三样：`git log --oneline -10`、本文件、[`docs/MIGRATION.zh-CN.md`](docs/MIGRATION.zh-CN.md)。新会话先读这三样再动手。
- 中断前必须留下：当前分支、`git status --short`、未完成 todo、下一步命令（如 `go test ./...`）。
- 交接信息写进 commit message 或 docs 注释，不写聊天黑话。

## 3. 分叉试错

- 高风险改动（conf 模板、写卡参数、kill 逻辑）先建 `folk/<name>` 分支试，验证通过才合回 `main`。
- folk 分支只活一个 PR 周期，合后即删；禁止在 folk 分支上再分叉。
- 涉及射频/写卡的 folk 必须附服务器验证日志（`docker logs` + `curl` 输出）才能合。

## 4. 开发铁律

- 开发机可执行：`go test ./...`、`go vet ./...`、`go build`（含 `GOOS=linux` 交叉编译）、文档编辑、`git` 操作。不可执行：`docker build/run`、`./bin/lte-system` 常驻、`uhd_find_devices` 结论性判断（本机无硬件）。
- 读文件用 Read，查内容用 Grep/Glob，改文件用 Edit（先 Read），跑命令用 Bash（`workdir` 指到仓库根，不 `cd`）。
- 每个 Edit 保持最小 diff；改 API 必须同步改 [`docs/API.zh-CN.md`](docs/API.zh-CN.md)（v1 优先）+ [`docs/api/openapi.yaml`](docs/api/openapi.yaml) + 对应 `*_test.go`。
- 端点一律进 `/api/v1`（标准包络+状态码）；3.0 已按用户要求删除根路径旧接口及单条 `/api/v1/ue`，不得重新添加兼容 alias。
- 保密：`wordlist.list`、真实 Ki/OPc、服务器密码不进 git（只提交 `.example`）；`firmware/uhd/*.bin` 例外允许跟踪。
- 仓库瘦身：运行产物（`*.log`/`*.pcap`/`bin/`/`__pycache__`/crash/生成的 `*_run.conf`）永不入库；代表性样本只收 [`docs/samples/`](docs/samples)；厂商大包不入库。

## 5. 提交与发布

- 发布自动化可在 GitHub 托管的隔离 Linux runner 完整构建/测试镜像；这属于无硬件发布验证，不是开发机运行 Docker，也不是在 SDR/GSM 服务器部署。构建 job 不接收注册表凭据；管理 smoke 禁止 USB、特权、宿主端口和小区启动。

- 提交信息双语格式 `<scope>: <中文> / <English>`（如 `api: 修复 getfile 缺 id / fix getfile missing id`），一个提交只做一件事。
- 推远端前必跑：`go test ./...` 全绿 + `go vet ./...` + `git status` 无多余文件。
- 服务器发布先同步独立源快照并构建，再按 [`docs/DEPLOY.zh-CN.md`](docs/DEPLOY.zh-CN.md) 备份实际数据卷、替换并验证。镜像保留遵从用户当前要求；用户明确不要回滚镜像时，在新部署验证后定向删除旧镜像，不删数据卷。部署脚本不自动启动小区或发射；默认独立 bridge 编排，只发布管理台 18081，独立 API 需显式启用。
- 需要新会话接手时，把本文件链接发给对方即可。

---
**导航：** [README](README.zh-CN.md) · [文档索引](docs/README.zh-CN.md) · [CONTRIBUTING](CONTRIBUTING.zh-CN.md)
