[English](README.md) | [简体中文](README.zh-CN.md)

# user_db.csv — User Database

HSS user database (for srsRAN EPC).

Format (native srsRAN, lines starting with `#` are comments):

```csv
Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc
```

## Example Cards and Seed File

The seed file ships multiple test users (e.g. `ue0/ue1/ue3…` with common test IMSIs), ready out of the box:

```csv
ue3,mil,001012333333333,00112233445566778899aabbccddeeff,opc,63bfa50ee6523365ff14c1f45f88737d,8001,000000001234,7,dynamic
```

- For a 2-digit MNC, the first 5 IMSI digits are MCC/MNC (e.g. `00101` → `/api/v1/cell` with `mcc=001 mnc=01`)
- `Key`/`OPc` must exactly match the card preset, otherwise authentication fails (attach then `UE Authentication Rejected`)
- Preserve the latest SQN written by EPC. Distinguish authentication synchronization failures from radio drops before changing any SQN.

## Adding Cards

Stop the cell and prefer `/api/v1/subscribers`. CSV replacement is also stopped-only; never overwrite a running EPC database.

- With a card writer: call `/api/v1/simcards` (auto-append, see [`docs/SIM.md`](../docs/SIM.md))
- Without a writer: hand-write one line in the format above → upload via `/api/v1/config/subscribers`, or replace `/data/conf/user_db.csv` on the server and restart the container
- `Name` must be unique; keep one trailing empty line (required by srsRAN parsing)

## Related Files

- [`configs/user_db.csv.example`](user_db.csv.example) — Commented multi-user seed file
- `sim_defaults` in [`configs/app.yaml.example`](app.yaml.example) — defaults for `/api/v1/simcards`, aligned with the example card
- `sib.conf` / `rb.conf` — srsRAN_4G static cell config (`rb.conf` is the former srsLTE `drb.conf`, renamed upstream; `qci 7/9` bearers same as before), shipped with the image
- `rr.conf` — Reference rendered file; the live version is rendered per band by [`internal/lte`](../internal/lte) on each `/api/v1/cell` (with explicit `ul_earfcn`, template in [`internal/lte/manager.go`](../internal/lte/manager.go))
- [`configs/sim_profiles.yaml`](sim_profiles.yaml) — Card-type descriptions

---
**Navigation:** [Repo Root](../README.md) · [SIM](../docs/SIM.md) · [QUICKSTART](../docs/QUICKSTART.md)
