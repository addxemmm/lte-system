[English](SECURITY.md) | [简体中文](SECURITY.zh-CN.md)

# 安全政策

## 支持版本

安全修复仅适用于当前 `2.1` 发布线（`ltesystem-dep:2.1` / 已发布的 Docker Hub `2.1`
镜像）。已归档的 `1.x` Python 版本线已终止支持。

## 报告漏洞

请通过 `addxemmm/lte-system` 的 GitHub **私有安全公告**（Security → Advisories）报告，或
私下联系维护者。不要为疑似漏洞公开提交 issue，也绝不要发布真实令牌、SIM 密钥、订户库、
抓包或主机地址。请包含受影响版本/revision（`VERSION` + `git log --oneline -3`）、精确的
Compose 文件、镜像 digest（如已知）、最小合成复现步骤与请求 ID。

若密钥已泄露，请先轮换（新令牌、新测试 SIM 密钥），保留私下的安全事件记录，然后从当前文件
**以及** Git 历史中移除。后续提交不会让已暴露的密钥失效。

## 威胁模型

| 主题 | 说明 |
|---|---|
| 鉴权 | 可选共享静态 Bearer 令牌。YAML `api_token` 为空表示**匿名**访问；非空 `LTE_API_TOKEN` 覆盖 YAML；空环境变量不会清除文件令牌。要关闭鉴权必须清空两个来源，修改后需重启。 |
| 令牌范围 | 保护全部路由与方法，包括健康检查、下载、上传和未知路径；只接受一个 Authorization 头；忽略查询参数/cookie/请求体中的令牌。失败时返回 401/40101 与 `WWW-Authenticate: Bearer`。 |
| 控制台网关 | 同源 `/api/v1` 只允许管理只读与 `GET/POST/DELETE /cell`；变更操作要求 `X-LTE-UI: 1` 与同源。网关绝不注入令牌。写卡、订户写操作、crack、抓包与上传必须使用显式开放的直接 API。 |
| 浏览器令牌 | 仅保存在当前页面内存中；刷新即丢失；绝不进入 URL、`ui-config.json`、静态资源或浏览器存储。 |
| 网络暴露 | 默认仅控制台 `18081`；直接 API `8081` 未显式启用时不监听。两者都不得暴露到互联网。请使用可信 LAN、SSH 隧道或带认证的 TLS 代理。 |
| 传输 | 应用使用 HTTP；令牌与数据在链路上均未加密。在不可信链路上使用 TLS 或 SSH 隧道。 |
| Host/Origin/TLS | `ui_allowed_hosts` 限制控制台主机名；默认接受 `localhost`/字面 IP。Origin 校验严格且不信任 `X-Forwarded-Proto`；普通 TLS 终止代理需要端到端验证。这些措施降低 CSRF/DNS 重绑定风险，但不能替代鉴权或防火墙规则。 |
| 容器 | `privileged: true` 与 `/dev/bus/usb` 用于支持 UHD、TUN、NAT 与 PC/SC。不要与不可信工作负载共置，也不要让其他活跃射频进程共用 SDR/USB。 |
| 射频与 SIM | 射频发射受法规约束；仅使用授权频点、自有测试 SIM/终端，必要时做好屏蔽。示例中的固定测试凭据仅用于实验室，绝不可用于生产。 |

## 数据与密钥处理

- 真实令牌只能存放在私有 YAML（`configs/app.yaml`）、被忽略的 `.env` 或服务器私有环境变量
  中；不得进入镜像构建参数、Git、URL、Postman 导出、截图或 issue。
- `user_db.csv` 包含 Ki/OPc；备份与 `/data` 归档必须私有（`0600`/受限权限），绝不上传。
  抓包与原生日志包含订户/流量元数据。
- 实验网络不提供 PSTN、IMS/VoLTE 或真实紧急呼叫。不要尝试将其用于紧急服务。
- 第三方组件（srsRAN、UHD、pySIM、固件、系统包）各自保留其许可条款；见 [NOTICE.md](NOTICE.md)
  与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。本政策不构成对其许可、频谱合规或硬件
  安全的认证。
