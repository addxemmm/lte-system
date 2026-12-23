[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md)

# Contributing

Thanks for helping improve `lte-system`, a laboratory LTE cell + SIM tool. This
project is stateless and API-contract driven: correctness, explicit failure
semantics and evidence-based RF validation matter most.

## Before you start

- Read [AGENTS.md](AGENTS.md), [docs/RULES.md](docs/RULES.md),
  [docs/API.md](docs/API.md) and [docs/CONFIGURATION.md](docs/CONFIGURATION.md).
- Only use owned test SIMs/terminals and authorized frequencies, with shielding
  where required. Development machines edit, run Go/Python tests and manage
  Git; they do not build/run Docker, run resident services or emit RF.
- Never commit real Ki/OPc, IMSIs, tokens, subscriber CSVs, logs, captures,
  private host addresses or `.env*` files.

## Workflow

1. Branch from `main` (`folk/<topic>` is fine); one concern per pull request.
2. Make the smallest correct change; prefer the standard library and existing
   patterns; no new dependencies without justification.
3. Keep code, tests and docs in lockstep:
   - API or schema change: update `internal/api`, `docs/API.md`,
     `docs/api/openapi.yaml`, both `postman/` collections, `docs/USAGE.md` when
     behavior is user-visible, and contract tests.
   - Config/env/Compose change: update `configs/app.yaml.example`,
     `deploy/docker/*.yml`, `docs/CONFIGURATION.md`, `docs/DEPLOY.md`,
     `deploy/docker/README.md` and relevant startup validation tests.
   - Console change: keep assets under `internal/webui/static` embedded with
     `go:embed` (no Node/nginx runtime); update `docs/WEB_UI.md` / `docs/USAGE.md`
     for route, token or gateway-visible behavior.
   - Radio, SIM, subscriber or diagnostic change: update `docs/RULES.md`,
     `docs/SIM.md`, `docs/SDR.md`, `docs/TROUBLESHOOTING.md` as applicable.
4. Remove obsolete paths, compatibility shims and stale docs instead of keeping
   both old and new behavior. 2.1 exposes only standard `/api/v1`; root routes
   and singleton `/api/v1/ue` stay removed.

## Checks

Development machines (no Docker/RF):

```bash
gofmt -l .
go vet ./...
go test ./...
python -m unittest discover -s scripts/tests -v
# Optional race check when the toolchain supports it:
go test -race ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/lte-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

Optional JS/Postman checks:

```bash
python scripts/tests/test_postman_contract.py
python scripts/tests/test_webui_frontend.py
```

SDR server only:

- Full Docker image builds (`deploy/docker/Dockerfile`, pinned srsRAN + CTests),
  `Dockerfile.web-upgrade` only on a confirmed identical 2.1 core.
- Read-only smoke: `BASE=http://127.0.0.1:8081 bash scripts/smoke.sh`.
- Real RF, SIM-reader, subscriber and handset acceptance. PRs affecting RF, SIM
  or network policy must attach sanitized server/handset evidence (image
  digest/revision, commands, observed outcomes); no evidence means no merge for
  RF-affecting changes.

Automated tests, CTests and API smoke do not prove handset registration,
Internet access, throughput, RF stability or restricted-APN handset behavior.

## Commits and PRs

- Bilingual subject `<scope>: <what> / <Chinese summary>` (e.g.
  `docs: add usage guide / <Chinese translation>`); one logical change per commit.
- PR description: problem, change, docs/API updated, commands run and results,
  RF/acceptance boundaries, linked issues.
- Do not bump `VERSION` or publish images in a normal PR; see
  [docs/RELEASING.md](docs/RELEASING.md). Version tags trigger the publication
  workflow; ordinary branch pushes only test.

## Reporting bugs

Include version/revision, image digest/reference, exact Compose files, redacted
`GET /cell`, `/profile`, `/ues` and `/diagnostics/connectivity` outputs, relevant
logs, SDR hardware and parameters used. Never include real keys, full
`user_db.csv` or raw captures.

Security issues go through [SECURITY.md](SECURITY.md), not public issues.
