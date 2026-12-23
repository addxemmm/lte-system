[English](SECURITY.md) | [简体中文](SECURITY.zh-CN.md)

# Security policy

## Supported versions

Security fixes apply to the current `2.1` release line (`ltesystem-dep:2.1` /
the published Docker Hub `2.1` image). The archived `1.x` Python line is
end-of-life and unsupported.

## Reporting a vulnerability

Use GitHub **private security advisory** on `addxemmm/lte-system`
(Security → Advisories), or contact the maintainer privately. Do not open a
public issue for suspected vulnerabilities and never publish live tokens, SIM
keys, subscriber databases, captures or host addresses. Include affected
version/revision (`VERSION` + `git log --oneline -3`), exact Compose files,
image digest if known, minimal synthetic reproduction and request IDs.

If a secret leaked, rotate it first (new token, new test SIM keys), preserve a
private incident record, then remove it from current files **and** Git history.
A later commit does not invalidate an exposed secret.

## Threat model

| Topic | Reality |
|---|---|
| Authentication | Optional shared static bearer token. YAML `api_token` empty means **anonymous** access; non-empty `LTE_API_TOKEN` overrides YAML; an empty environment value does not clear a file token. Clear both sources to disable auth. Restart after changes. |
| Scope of token | Protects every route and method, including health, downloads, uploads and unknown paths; only one Authorization header is accepted; query/cookie/body tokens are ignored. Returns 401/40101 with `WWW-Authenticate: Bearer`. |
| Console gateway | Same-origin `/api/v1` permits only management reads and `GET/POST/DELETE /cell`; mutations require `X-LTE-UI: 1` and same-origin. It never injects a token. SIM, subscriber writes, crack, capture and upload require the explicitly exposed direct API. |
| Browser token | Kept only in current page memory; lost on reload; never in URL, `ui-config.json`, static assets or browser storage. |
| Network exposure | Default console `18081`; direct API `8081` off unless explicitly enabled. Never expose either to the Internet. Use a trusted LAN, SSH tunnel or authenticated TLS proxy. |
| Transport | The app serves HTTP; tokens and data are unencrypted. Use TLS or SSH tunneling on untrusted links. |
| Host/Origin/TLS | `ui_allowed_hosts` restricts console hostnames; `localhost`/literal IPs work by default. Origin checks are strict and do not trust `X-Forwarded-Proto`; an ordinary TLS-terminating proxy requires end-to-end validation. These reduce CSRF/DNS-rebinding risk but do not replace authentication or firewall rules. |
| Container | `privileged: true` and `/dev/bus/usb` support UHD, TUN, NAT and PC/SC. Do not co-locate untrusted workloads or share SDR/USB with another active radio process. |
| RF and SIM | RF transmission is regulated; use only authorized frequencies, owned test SIMs/terminals and shielding when required. Fixed test credentials in examples are placeholders for lab use — never use them in production. |

## Data and secret handling

- Real tokens belong only in private YAML (`configs/app.yaml`), ignored `.env`
  or server-private env; never in image build args, Git, URLs, Postman exports,
  screenshots or issues.
- `user_db.csv` contains Ki/OPc; backups and `/data` archives must be private
  (`0600`/restricted) and never uploaded. Captures and native logs contain
  subscriber/traffic metadata.
- The lab exposes no PSTN, IMS/VoLTE or real emergency calling. Do not attempt
  to use it for emergency services.
- Third-party components (srsRAN, UHD, pySIM, firmware, system packages) retain
  their own terms; see [NOTICE.md](NOTICE.md) and
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). This policy does not certify
  their licensing, spectrum compliance or hardware safety.
