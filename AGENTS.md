[English](AGENTS.md) | [简体中文](AGENTS.zh-CN.md)

# AGENTS.md — lte-system Development Guide

> Dev machines only handle code editing, docs, and git management; **do not run radio, docker, or long-lived services on dev machines**. All image builds, cell startup, SIM writing, and packet capture validation run on the SDR server (example `192.0.2.10` in this doc).

## 1. Concurrency and Subagents

- Prefer parallelism for independent work: on multi-domain tasks, launch `explore`/`general` subagents together via Task (e.g. srsRAN research × legacy logic inventory × layout design); the main session only merges and decides.
- Subagent prompts must include: working directory, target files, output cap (800–1500 words), and an explicit deliverable of "research/design only, no implementation" or the opposite, to avoid rework.
- Never give reads and writes of the same file to two parallel agents; do serial edits after merging.

## 2. Handoff

- Cross-session handoff recognizes only three things: `git log --oneline -10`, this file, and [`docs/MIGRATION.md`](docs/MIGRATION.md). New sessions read these three first before acting.
- Before interrupting, always leave: current branch, `git status --short`, unfinished todos, and next commands (e.g. `go test ./...`).
- Write handoff info into commit messages or docs comments, not chat slang.

## 3. Folk Experiments

- For high-risk changes (conf templates, SIM-writing params, kill logic), try them on a `folk/<name>` branch first and merge back to `main` only after validation.
- folk branches live for one PR cycle only; delete after merge; forking again from a folk branch is forbidden.
- folk branches touching radio/RF or SIM writing must attach server validation logs (`docker logs` + `curl` output) before merging.

## 4. Core Development Rules

- Dev machines may run: `go test ./...`, `go vet ./...`, `go build` (incl. `GOOS=linux` cross-compile), docs edits, and `git` ops. Never run: `docker build/run`, long-lived `./bin/lte-system`, or conclusive `uhd_find_devices` judgments (no hardware here).
- Read files with Read, search with Grep/Glob, edit with Edit (Read first), run commands with Bash (`workdir` pointed at the repo root, no `cd`).
- Keep each Edit minimal; API changes must also update [`docs/API.md`](docs/API.md) (v1 first) + [`docs/api/openapi.yaml`](docs/api/openapi.yaml) + the matching `*_test.go`.
- All endpoints use `/api/v1` (standard envelope + status codes); 3.0 removes legacy root routes and singleton `/api/v1/ue` at the user's request. Do not reintroduce compatibility aliases.
- Confidentiality: `wordlist.list`, real Ki/OPc, and server passwords never enter git (commit `.example` only); `firmware/uhd/*.bin` firmware is the allowed exception.
- Keep the repo slim: runtime artifacts (`*.log`/`*.pcap`/`bin/`/`__pycache__`/crashes/generated `*_run.conf`) never enter git; representative samples go to [`docs/samples/`](docs/samples) only; vendor blobs stay out.

## 5. Commits and Releases

- Release automation may build/test images on isolated GitHub-hosted Linux runners, never on the development machine or active SDR/GSM server. Build jobs receive no registry credentials; management smoke has no USB, privileges, host ports or cell startup.

- Commit messages are bilingual `<scope>: <中文> / <English>` (e.g. `api: 修复 getfile 缺 id / fix getfile missing id`); one commit does one thing.
- Before pushing: `go test ./...` all green + `go vet ./...` + `git status` shows no extra files.
- Sync an isolated source snapshot and build first, back up the actual data volume, replace and verify. Follow the user's current image-retention choice; remove obsolete images only after verification and never delete data volumes. Deployment does not auto-start the cell or transmit. Default bridge publishing exposes console 18081 only; the independent API requires explicit opt-in.
- When a new session needs to take over, just send the other party a link to this file.

---
**Navigation:** [README](README.md) · [Docs Index](docs/README.md) · [CONTRIBUTING](CONTRIBUTING.md)
