[English](README.md) | [简体中文](README.zh-CN.md)

# scripts — Helper Scripts

Helper scripts for local machine and server. `package_source.py` packages tracked source; git-add new files first. Smoke checks are read-only.

- `smoke.sh` — Smoke-test the running container on the **server**: `BASE=http://127.0.0.1:8081 bash scripts/smoke.sh`
- `deploy_to_ubuntu.sh` — For Linux/Mac local use: upload a fresh source snapshot and build remotely (no container replacement): `./scripts/deploy_to_ubuntu.sh addx@192.0.2.10`
- `deploy_from_windows.ps1` — For Windows dev machine: pack → scp → remote extract, optional `-Build` to build directly (deploy): `.\scripts\deploy_from_windows.ps1 -Build`

---
**Navigation:** [Repo Root](../README.md) · [DEPLOY](../docs/DEPLOY.md)
