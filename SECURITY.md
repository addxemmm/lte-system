# Security policy / 安全政策

## Supported versions / 支持版本

Security fixes apply to the current `2.1` release line (`ltesystem-dep:2.1` /
the published Docker Hub `2.1` image). The archived `1.x` Python line is
end-of-life and unsupported. 仅当前 2.1 发布线与 2.1 镜像接收安全修复；1.x 已终止。

## Reporting a vulnerability / 报告漏洞

Use GitHub **private security advisory** on `addxemmm/lte-system`
(Security → Advisories), or contact the maintainer privately. Do not open a
public issue for suspected vulnerabilities and never publish live tokens, SIM
keys, subscriber databases, captures or host addresses. Include affected
version/revision (`VERSION` + `git log --oneline -3`), exact Compose files,
image digest if known, minimal synthetic reproduction and request IDs.
请走私密渠道，不公开漏洞细节或真实数据。

If a secret leaked, rotate it first (new token, new test SIM keys), preserve a
private incident record, then remove it from current files **and** Git history.
A later commit does not invalidate an exposed secret. 先轮换密钥并保留私下记录。

## Threat model / 威胁模型

| Topic / 主题 | Reality / 说明 |
|---|---|
| Authentication / 鉴权 | Optional shared static bearer token. YAML `api_token` empty means **anonymous** access; non-empty `LTE_API_TOKEN` overrides YAML; an empty environment value does not clear a file token. Clear both sources to disable auth. Restart after changes. / 可选静态令牌；空值即匿名，空环境值不清除文件令牌 |
| Scope of token / 令牌范围 | Protects every route and method, including health, downloads, uploads and unknown paths; only one Authorization header is accepted; query/cookie/body tokens are ignored. Returns 401/40101 with `WWW-Authenticate: Bearer`. / 保护全部路由，只接受单个 Authorization 头 |
| Console gateway / 控制台网关 | Same-origin `/api/v1` permits only management reads and `GET/POST/DELETE /cell`; mutations require `X-LTE-UI: 1` and same-origin. It never injects a token. SIM, subscriber writes, crack, capture and upload require the explicitly exposed direct API. / 控制台网关仅有限路由且不代填令牌 |
| Browser token / 浏览器令牌 | Kept only in current page memory; lost on reload; never in URL, `ui-config.json`, static assets or browser storage. / 仅驻留页面内存 |
| Network exposure / 网络暴露 | Default console `18081`; direct API `8081` off unless explicitly enabled. Never expose either to the Internet. Use a trusted LAN, SSH tunnel or authenticated TLS proxy. / 默认仅控制台，禁止公网暴露 |
| Transport / 传输 | The app serves HTTP; tokens and data are unencrypted. Use TLS or SSH tunneling on untrusted links. / 应用为 HTTP |
| Host/Origin/TLS / 主机与 Origin | `ui_allowed_hosts` restricts console hostnames; `localhost`/literal IPs work by default. Origin checks are strict and do not trust `X-Forwarded-Proto`; an ordinary TLS-terminating proxy requires end-to-end validation. These reduce CSRF/DNS-rebinding risk but do not replace authentication or firewall rules. / Host/Origin 校验不替代鉴权 |
| Container / 容器 | `privileged: true` and `/dev/bus/usb` support UHD, TUN, NAT and PC/SC. Do not co-locate untrusted workloads or share SDR/USB with another active radio process. / 特权与 USB 映射为硬件所需 |
| RF and SIM / 射频与卡 | RF transmission is regulated; use only authorized frequencies, owned test SIMs/terminals and shielding when required. Fixed test credentials in examples are placeholders for lab use — never use them in production. / 射频受法规约束，仅用实验室自有设备 |

## Data and secret handling / 数据与密钥处理

- Real tokens belong only in private YAML (`configs/app.yaml`), ignored `.env`
  or server-private env; never in image build args, Git, URLs, Postman exports,
  screenshots or issues. 真实令牌不进入镜像、Git、URL 或截图。
- `user_db.csv` contains Ki/OPc; backups and `/data` archives must be private
  (`0600`/restricted) and never uploaded. Captures and native logs contain
  subscriber/traffic metadata.
- The lab exposes no PSTN, IMS/VoLTE or real emergency calling. Do not attempt
  to use it for emergency services.
- Third-party components (srsRAN, UHD, pySIM, firmware, system packages) retain
  their own terms; see [NOTICE.md](NOTICE.md) and
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). This policy does not certify
  their licensing, spectrum compliance or hardware safety.
  第三方组件与固件条款见对应文档；本政策不构成许可或合规认证。
