[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md)

# 贡献指南

感谢参与改进 `lte-system`——一个实验室 LTE 小区 + SIM 工具。本项目无状态、以接口契约
为核心：正确性、明确的失败语义与基于证据的射频验收最重要。

## 开始前

- 阅读 [AGENTS.zh-CN.md](AGENTS.zh-CN.md)、[docs/RULES.zh-CN.md](docs/RULES.zh-CN.md)、
  [docs/API.zh-CN.md](docs/API.zh-CN.md) 与 [docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md)。
- 仅使用自有测试 SIM/终端与授权频点，必要时做好屏蔽。开发机负责编辑、运行 Go/Python 测试
  与管理 Git；不要构建/运行 Docker、启动常驻服务或发射射频。
- 切勿提交真实 Ki/OPc、IMSI、令牌、订户 CSV、日志、抓包、私有主机地址或 `.env*` 文件。

## 工作流

1. 从 `main` 拉分支（`folk/<topic>` 亦可）；每个 pull request 只处理一个问题。
2. 做最小且正确的改动；优先使用标准库与既有模式；没有充分理由不新增依赖。
3. 代码、测试与文档保持同步：
   - API 或 schema 变更：更新 `internal/api`、`docs/API.md`、
     `docs/api/openapi.yaml`、两个 `postman/` 集合、用户可见行为对应的
     `docs/USAGE.md` 以及契约测试。
   - 配置/环境变量/Compose 变更：更新 `configs/app.yaml.example`、
     `deploy/docker/*.yml`、`docs/CONFIGURATION.md`、`docs/DEPLOY.md`、
     `deploy/docker/README.md` 以及相关启动校验测试。
   - 控制台变更：资源继续放在 `internal/webui/static` 下并通过 `go:embed` 内嵌
     （不引入 Node/nginx 运行时）；路由、令牌或网关可见行为变化时更新 `docs/WEB_UI.md` /
     `docs/USAGE.md`。
   - 射频、SIM、订户或诊断变更：按需更新 `docs/RULES.md`、`docs/SIM.md`、
     `docs/SDR.md`、`docs/TROUBLESHOOTING.md`。
4. 删除过时路径、兼容 shim 与陈旧文档，而不是同时保留新旧行为。2.1 只暴露标准
   `/api/v1`；根路由与单条 `/api/v1/ue` 保持移除。

## 检查

开发机（不运行 Docker/射频）：

```bash
gofmt -l .
go vet ./...
go test ./...
python -m unittest discover -s scripts/tests -v
# 可选：工具链支持时运行竞态检查
go test -race ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/lte-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

可选的 JS/Postman 检查：

```bash
python scripts/tests/test_postman_contract.py
python scripts/tests/test_webui_frontend.py
```

仅在 SDR 服务器执行：

- 完整 Docker 镜像构建（`deploy/docker/Dockerfile`，固定版本 srsRAN + CTests）；
  `Dockerfile.web-upgrade` 仅用于已确认完全相同的 2.1 core。
- 只读冒烟：`BASE=http://127.0.0.1:8081 bash scripts/smoke.sh`。
- 真实射频、读卡器、订户与手机验收。影响射频、SIM 或网络策略的 PR 必须附脱敏的
  服务器/真机证据（镜像 digest/revision、命令、观察结果）；没有证据则射频相关改动不合并。

自动化测试、CTests 与 API 冒烟不能证明手机入网、互联网访问、吞吐量、射频稳定性或受限
APN 手机行为。

## 提交与 PR

- 双语标题 `<scope>: <what> / <中文说明>`（例如
  `docs: add usage guide / 补全使用说明`）；每个 commit 只包含一个逻辑变更。
- PR 描述应包含：问题、改动、更新的文档/API、执行的命令与结果、射频/验收边界、关联 issue。
- 普通 PR 不要提升 `VERSION` 或发布镜像；见 [docs/RELEASING.zh-CN.md](docs/RELEASING.zh-CN.md)。
  版本 tag 触发发布工作流；普通分支推送仅运行测试。

## 缺陷报告

请附版本/revision、镜像 digest/引用、精确的 Compose 文件、脱敏后的 `GET /cell`、`/profile`、
`/ues` 与 `/diagnostics/connectivity` 输出、相关日志、SDR 硬件与所用参数。切勿包含真实密钥、
完整 `user_db.csv` 或原始抓包。

安全问题请走 [SECURITY.zh-CN.md](SECURITY.zh-CN.md) 的私有渠道，不要公开发布 issue。
