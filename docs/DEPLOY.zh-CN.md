[English](DEPLOY.md) | [简体中文](DEPLOY.zh-CN.md)

# 部署与回滚

> 当前源码默认前端 **18081**、后端 **8081**，后端仍需显式启用。已发布的不可变 Hub `2.1` 镜像内置旧 UI 默认值/`EXPOSE 8080`，本次没有覆盖该镜像；使用它时显式设置 `LTE_UI_LISTEN=0.0.0.0:18081` 并发布 `18081:18081`。当前服务器已采用此配置。裸 `8080/tcp` 元数据不等于宿主发布或实际监听。详见 [端口统一记录](PORTS_2026-09-09.md)。
>
> 开发机只编辑、测试与管理 Git；Docker 构建、容器替换和 SDR 验证均在服务器执行。版本保持 **2.1**。容器启动管理服务，但不会自动启动 LTE 小区。

> **部署默认值有破坏性变化：** 旧客户端默认使用的独立 `HOST:8081` API 不再监听或发布。默认入口改为 `HOST:18081` Web 控制台及其有限同源管理网关。旧客户端或完整 API 测试必须显式设置 `LTE_EXPOSE_API=true`；bridge 还必须叠加 `docker-compose.test.yml` 发布 8081。

## 1. 文件、端口与范围

| 模式 | Compose 文件 | 宿主入口 | 独立完整 API |
|---|---|---|---|
| bridge 默认 | `deploy/docker/docker-compose.bridge.yml` | `${LTE_UI_PORT:-18081}:18081` | 关闭且不发布 |
| bridge 测试 | bridge + `deploy/docker/docker-compose.test.yml` | `${LTE_UI_PORT:-18081}:18081` | `${LTE_API_PORT:-8081}:8081`，已启用 |
| host 默认 | `deploy/docker/docker-compose.yml` | `${LTE_UI_LISTEN:-0.0.0.0:18081}` | 关闭；无 `ports` |
| host 测试 | host 基础 + `LTE_EXPOSE_API=true` | `LTE_UI_LISTEN` | `LTE_LISTEN`（默认 `0.0.0.0:8081`）；仍无 `ports` |

bridge 和 host 两个**基础文件绝不叠加**。`docker-compose.test.yml` 只是 bridge 测试 override。测试时 `LTE_UI_PORT` 和 `LTE_API_PORT` 必须不同。应用只在 `expose_api=true` 时拒绝相同的内部 UI/API 监听端口。Dockerfile 的 `EXPOSE` 是元数据，不构成网络隔离。

控制台同源 `/api/v1` 只包含管理只读路径和 `GET/POST/DELETE /api/v1/cell`；仍经过原 Bearer Token 门禁。它不代理 crack、SIM、upload、capture 或订户写操作。完整 API 只能从显式启用的独立监听访问。路由明细见 [Web 控制台](WEB_UI.zh-CN.md)。

## 2. 同步源码与本地验证

部署脚本打包 **Git 已跟踪文件的工作区内容**。新文件必须先 `git add`；未暂存的已跟踪修改会包含。脚本排除真实卡库、字典、私有 `configs/app.yaml`、`.env*`、运行日志与抓包。同步/构建脚本不重建容器、不启动小区。

```powershell
# Windows 开发机：同步；-Build 远端构建，不替换容器。
./scripts/deploy_from_windows.ps1 -HostAlias TARGET -Build
```

```bash
# Linux 开发机：同步并远端构建，不替换容器。
bash scripts/deploy_to_ubuntu.sh addx@TARGET
```

提交或服务器构建前运行：

```bash
go test ./...
go vet ./...
python -m unittest discover -s scripts/tests -v
```

开发机不运行 `docker build/run`、无线探测或常驻服务。

## 3. 配置、Token、Host 与 TLS

私有服务器 `.env` 示例；不要提交真实 Token：

```dotenv
LTE_IMAGE=ltesystem-dep:WEB_TEST_TAG
LTE_UI_PORT=18081
LTE_API_PORT=8081
LTE_EXPOSE_API=false
LTE_API_TOKEN=TOKEN
```

bridge 容器内地址固定为 `0.0.0.0:18081` 和 `0.0.0.0:8081`；host 可用 `LTE_UI_LISTEN`/`LTE_LISTEN` 覆盖。`LTE_EXPOSE_API` 是严格布尔值，只接受 `true`/`false`。非空 `LTE_API_TOKEN` 优先于 YAML `api_token`；空环境变量不清除 YAML Token。Token 不写入镜像、URL、Git 或 `/ui-config.json`。

需要私有 YAML 时，以只读 bind mount 显式选择，保持实际文件在镜像/Git 外：

```yaml
services:
  lte-system:
    environment:
      LTE_CONFIG: /run/lte-system/app.yaml
    volumes:
      - type: bind
        source: /ABSOLUTE/PATH/app.yaml
        target: /run/lte-system/app.yaml
        read_only: true
        bind:
          create_host_path: false
```

自定义 DNS 名称必须在 YAML `ui_allowed_hosts` 中列出，只写 hostname，不写 scheme/port。空列表默认接受 literal IP 与 localhost。匿名控制台仍允许任何可达用户调用网关范围内的小区启停；Host allowlist 不替代 Token、防火墙或可信管理网。

Origin 校验使用 Go 收到的直接 `r.TLS`，当前不信任 `X-Forwarded-Proto`。普通 TLS 终止反代会造成浏览器 `https` Origin 与后端所见 HTTP 不一致，状态变更返回 403。引入反代前必须验证同源和直接 TLS 行为，不要通过伪造 Origin/X-Forwarded-Proto 放宽检查。

## 4. 识别并备份实际数据卷

`lte-data` 是逻辑名，实际名称取决于 Compose 项目。替换前从现有容器读取，停机前确认没有在途写卡/上传；不要假设裸 `lte-data`，也不要执行 `down -v`。

```bash
set -euo pipefail
umask 077
RELEASE=$(date -u +%Y%m%dT%H%M%SZ)
OLD_IMAGE=$(docker inspect ltesystem --format '{{.Image}}')
PROJECT=$(docker inspect ltesystem --format '{{index .Config.Labels "com.docker.compose.project"}}')
DATA_VOLUME=$(docker inspect ltesystem --format '{{range .Mounts}}{{if and (eq .Destination "/data") (eq .Type "volume")}}{{.Name}}{{end}}{{end}}')
test -n "$PROJECT" && test -n "$DATA_VOLUME"
docker volume inspect "$DATA_VOLUME" >/dev/null
BACKUP_DIR="$HOME/lte-backups/$RELEASE"
mkdir -p "$BACKUP_DIR"; chmod 700 "$BACKUP_DIR"
printf '%s\n' "$OLD_IMAGE" > "$BACKUP_DIR/image-id.txt"
printf '%s\n' "$PROJECT" > "$BACKUP_DIR/project.txt"
printf '%s\n' "$DATA_VOLUME" > "$BACKUP_DIR/volume.txt"
# 仅在要求保留回滚镜像时执行；当前测试部署按用户要求不保留回滚镜像。
# docker tag "$OLD_IMAGE" "ltesystem-dep:rollback-$RELEASE"
docker stop --time 210 ltesystem
docker run --rm --network none --read-only --entrypoint tar \
  --mount "type=volume,src=$DATA_VOLUME,dst=/data,readonly" \
  --mount "type=bind,src=$BACKUP_DIR,dst=/backup" \
  "$OLD_IMAGE" czf /backup/data.tgz -C /data .
tar tzf "$BACKUP_DIR/data.tgz" >/dev/null
sha256sum "$BACKUP_DIR/data.tgz" > "$BACKUP_DIR/data.tgz.sha256"
```

备份失败立即 `docker start ltesystem`，不替换容器。备份含私有卡库，限制权限且不上传。保留同一卷也保留最新 SQN。

## 5. 两种构建

### 5.1 完整规范构建

`deploy/docker/Dockerfile` 是规范发布路径：重建固定 srsRAN core、运行 CPU CTest、构建 Go+embed 控制台并组装完整运行镜像。发布或 core/UHD/依赖变化必须使用它。

```bash
export LTE_IMAGE="ltesystem-dep:$RELEASE"
docker compose -p "$PROJECT" -f deploy/docker/docker-compose.bridge.yml config --quiet
docker compose -p "$PROJECT" -f deploy/docker/docker-compose.bridge.yml build
```

### 5.2 已验证 2.1 core 的 Web 增量

`deploy/docker/Dockerfile.web-upgrade` 只适用于已确认 core 与当前 2.1 完全相同的现有镜像。`RUNTIME_BASE` 必填，显式传 `ltesystem-dep:2.1` 或不可变 image ID/digest；它使用服务器已有的 `golang:1.26.8-bookworm` 编译全新 Go+embed 前端，然后在 base 上只替换 `/usr/local/bin/lte-system` 和由非敏感 `configs/app.yaml.example` 生成的 `/app/configs/app.yaml`。srsRAN、UHD、pySIM、系统库与 entrypoint 保持 base 内容。

```bash
BASE_IMAGE=ltesystem-dep:2.1       # 或已验证的不可变 sha256 镜像引用
REVISION=$(git rev-parse HEAD)
WEB_IMAGE="ltesystem-dep:web-test-${REVISION:0:12}"
docker build -f deploy/docker/Dockerfile.web-upgrade \
  --build-arg RUNTIME_BASE="$BASE_IMAGE" \
  --build-arg OCI_VERSION=2.1 \
  --build-arg OCI_REVISION="$REVISION" \
  -t "$WEB_IMAGE" .
```

该构建没有 Token build arg，不会烘焙真实 Token。OCI `version`/`revision` 标签由 build args 覆盖。由于父 2.1 镜像可能继承旧 `EXPOSE 8081` 元数据，增量镜像 inspect 可能同时看到 18081/8081；这不会发布端口，安全边界仍由 `LTE_EXPOSE_API=false` 与 Compose 仅发布 18081 实现。规范完整镜像只声明 18081。

增量构建不是通用升级：base core 未逐项确认、VERSION/core/依赖变化或正式发布时回到完整 Dockerfile。

本测试候选已对实际 2.1 base（`c18151d`）到当前源码做只读比较：C++、固件和静态无线配置无差异；差异仅含应用 example 配置与第三方说明文档，因此满足本次增量 core 前提。该结论只覆盖此 base/候选组合，不自动适用于其它标签。

## 6. 测试版替换与验证

先构建并完成第 4 节备份，再重建默认 bridge。使用原 `PROJECT`、同一实际卷与私有 env/override；不要改变其它容器。以下命令不会启动小区。

```bash
export LTE_IMAGE="$WEB_IMAGE"
COMPOSE=deploy/docker/docker-compose.bridge.yml
docker compose -p "$PROJECT" -f "$COMPOSE" config --quiet
docker compose -p "$PROJECT" -f "$COMPOSE" up -d --no-build --force-recreate
ACTUAL_VOLUME=$(docker inspect ltesystem --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}')
test "$ACTUAL_VOLUME" = "$DATA_VOLUME"
curl -fsS http://127.0.0.1:${LTE_UI_PORT:-18081}/ui-config.json
docker logs --tail 50 ltesystem
```

验证：18081 首页/静态资源与五字段 `/ui-config.json`；有 Token 时未授权网关请求为 401、授权请求成功；默认 8081 没有监听/发布；控制台受限路由工作且 crack/SIM/upload/capture 返回网关 404。浏览器测试确认 Token 只在页面内存，刷新后清除。不要在基础 smoke 中点击“启动小区”。

### 双端口完整 API 测试

```bash
COMPOSE_BASE=deploy/docker/docker-compose.bridge.yml
COMPOSE_TEST=deploy/docker/docker-compose.test.yml
test "${LTE_UI_PORT:-18081}" != "${LTE_API_PORT:-8081}"
docker compose -p "$PROJECT" -f "$COMPOSE_BASE" -f "$COMPOSE_TEST" config --quiet
docker compose -p "$PROJECT" -f "$COMPOSE_BASE" -f "$COMPOSE_TEST" up -d --no-build --force-recreate
BASE=http://127.0.0.1:${LTE_API_PORT:-8081} bash scripts/smoke.sh
```

测试 override 显式设置 `LTE_EXPOSE_API=true`，同时保留 18081。host 测试只设置该环境值，不叠加 test override、不使用 `ports`。smoke 只读 `/api/v1/cell` 和 `/api/v1/profile`，不会启停小区、写卡、上传、抓包或破解。

## 7. 跳过硬件探测的管理模式

正常 `/entrypoint.sh` 保持完整 LTE 语义：选择 FPGA、刷新/播种 `/data`、启动 `pcscd`、探测 UHD/bladeRF，最后执行 Go 服务。若管理测试必须避免探测另一任务正在使用的 SDR，可创建私有 override：

```yaml
services:
  lte-system:
    entrypoint: ["/usr/local/bin/lte-system"]
```

只在已确认 `docker_lte-data`（或从现有容器解析出的实际卷）已播种并将继续原样挂载时使用。该 override 跳过 FPGA 选择、`sib.conf`/`rb.conf` 刷新、`wordlist.list` 首次播种、PC/SC 与无线探测；空卷/首次部署不使用。直接 Go 启动不会自动启动小区。需要完整 LTE 或写卡行为时恢复正常 entrypoint。

## 8. 回滚

本节仅适用于已选择保留回滚镜像的部署。当前测试部署按用户要求保留数据备份与源快照，不保留旧镜像或多余 tag；没有旧镜像时需从源重建，不能使用下面的快速切换。

```bash
export LTE_IMAGE="ltesystem-dep:rollback-$RELEASE"
docker compose -p "$PROJECT" -f deploy/docker/docker-compose.bridge.yml up -d --no-build --force-recreate
curl -fsS http://127.0.0.1:${LTE_UI_PORT:-18081}/ui-config.json
```

回滚镜像时保持同一数据卷。只在服务停止、确有需要时校验 SHA-256 后恢复 `data.tgz`；恢复会覆盖同名文件，不能覆盖更新后的 SQN。保留旧镜像与备份，稳定验收前不清理 build cache。host 回滚要同时恢复原 host compose 与 profile 的网络/DNS；不要只换镜像。

## 9. Bridge 与运行边界

- bridge 需要 Compose >= 2.36.0，以固定容器 `eth0`；默认 `172.30.8.0/24` 不得与 UE 池 `172.16.0.0/24`、LAN、VPN 或其它 bridge 重叠。
- `/dev/bus/usb`、`lte-data:/data`、`privileged`、`UHD_FPGA=compat` 与 `stop_grace_period: 210s` 在 host/bridge 保持一致。
- 容器创建仅启动管理服务；小区启动仍需明确操作，且使用 bridge 时 profile 网络应为 `auto`。容器 DNS 与 UE PCO DNS 是不同配置。
- 不清空宿主 iptables，不把全局 FORWARD 改为 ACCEPT，不改动共享 GSM 容器。

---
**导航：** [文档索引](README.zh-CN.md) · [Web 控制台](WEB_UI.zh-CN.md) · [API](API.zh-CN.md) · [Docker](../deploy/docker/README.zh-CN.md) · [MIGRATION](MIGRATION.zh-CN.md)
