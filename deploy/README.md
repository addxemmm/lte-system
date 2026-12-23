[English](README.md) | [简体中文](README.zh-CN.md)

# deploy — Deployment Artifacts

Server deploy artifacts.

> Full Docker guide: **`docker/README.md`** (three-stage image build, compose field-by-field, version iteration, entrypoint flow, build troubleshooting). Index below:

- `docker/Dockerfile` — Three-stage build: srsRAN_4G (`release_23_11`, Ubuntu 22.04) → Go binary → runtime image. Build on the **server**; dev machine never runs docker
- `docker/docker-compose.yml` — Official startup: `host` network + `privileged` + USB mapping, `UHD_FPGA: compat` for BlackSDR compatible board
- `docker/entrypoint.sh` — Container startup: select FPGA → seed/seeding `/data` (`sib,rb.conf` overwritten with image, `rr.conf` rendered per band on each `/start`; `user_db.csv`/`wordlist` copied only when missing) → start `pcscd` → exec Go service
- `docker/select-uhd-fpga.sh` — `stock` (genuine B210) / `compat` (compatible board) image switching

For deploy steps see [`docs/DEPLOY.md`](../docs/DEPLOY.md); for daily code sync to server see [`scripts/README.md`](../scripts/README.md).

---
**Navigation:** [Repo Root](../README.md) · [Docs Index](../docs/README.md) · [Docker Guide](docker/README.md)
