[English](SIM.md) | [简体中文](SIM.zh-CN.md)

# SIM Programming Guide

## 0. No Card Reader? Read This First

If you already have a programmed test SIM (card parameters match `user_db.csv`), skip `/api/v1/simcards` entirely:

```csv
ue0,mil,001010123456789,00112233445566778899aabbccddeeff,opc,63bfa50ee6523365ff14c1f45f88737d,8001,000000001234,7,dynamic
```

- The line above shows the format of the first row in [`configs/user_db.csv.example`](../configs/user_db.csv.example), automatically seeded to `/data/conf/user_db.csv` on the first `/api/v1/cell`
- Calling `/api/v1/simcards` without a card reader always returns HTTP 503 (`code: 50301`) (card reader not connected), **which is normal, not a fault**
- Just follow [`docs/QUICKSTART.md`](QUICKSTART.md) to start the eNodeB and attach the UE; the sections below only apply when you have a card reader

## 1. Legacy Hard-Coding Issues

The legacy implementation hard-codes `Ki=00112233445566778899aabbccddeeff`, `OPc=63bfa50ee6523365ff14c1f45f88737d`, `ADM=3030303030303030`, `ICCID=89860123456789012345` and `card=testsim`, and the request body only accepts `{"imsi":..}`. Changing cards, networks, or auth parameters required code changes, and some cards have factory-locked ICCID so rewriting always fails.

## 2. New Flexible Request Body

Stop the cell first. Version 3.0 serializes subscriber/SIM changes with Start and returns 409 while running, without stopping the cell automatically.

`imsi` (15-digit numeric string) is required; all other fields are optional and fall back to server defaults (compatible with legacy values).

```bash
# Minimal (run on server)
curl -X POST http://127.0.0.1:8081/api/v1/simcards -H 'Content-Type: application/json' -d '{"imsi":"001010123456780"}'
# Custom Ki/OPc
curl -X POST http://127.0.0.1:8081/api/v1/simcards -H 'Content-Type: application/json' -d '{"imsi":"001010123456781","ki":"00112233445566778899aabbccddeeff","opc":"63bfa50ee6523365ff14c1f45f88737d","op_type":"opc","auth":"mil","amf":"8000"}'
# 460 network
curl -X POST http://127.0.0.1:8081/api/v1/simcards -H 'Content-Type: application/json' -d '{"imsi":"460001234567890","mcc":"460","mnc":"00","spn":"CMCC","acc":"0200","card":"testsim"}'
# 3-digit MNC
curl -X POST http://127.0.0.1:8081/api/v1/simcards -H 'Content-Type: application/json' -d '{"imsi":"460031234567890","mcc":"460","mnc":"003","mnc3":true,"iccid":"auto","qci":7,"sqn":"000000001234"}'
```

`op` and `opc` are mutually exclusive; `iccid:"auto"` means omitting `-s` to keep the factory value; with `mnc3:true`, the 3-digit MNC is sliced from the IMSI.

## 3. user_db.csv Row Format

`Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc`, with a trailing empty line:

```csv
ue2,mil,001010123456780,00112233445566778899aabbccddeeff,opc,63bfa50ee6523365ff14c1f45f88737d,8000,0000000030c8,7,dynamic
```

`Name` must be unique, `Auth` is `mil/xor`, `Key/OP` is 32-bit hex matching the card, `AMF` is the AKA authentication management field, distinct from access-control class `ACC`, `QCI` is normally 7, and `IP_alloc` uses `dynamic`.

## 4. Card Types in sim_profiles.yaml

```bash
grep -A3 'type:' configs/sim_profiles.yaml
```

`testsim` is the test SIM for this project (including the 360 batch) with factory-preset `Ki` that cannot be changed; after SIM programming, the csv must match the factory values. `sysmoUSIM-SJS1` allows writing Ki/OPc and ICCID; `sysmoISIM-SJA2` allows writing Ki/OPc but has `iccid_writable:false`, so set `iccid:"auto"` and do not rewrite the ICCID.

## 5. Verify SIM Programming and Troubleshoot (Server Side)

Flow: write the card with `pySim-prog.py` → read it back with `pySim-read.py -p 0` to verify the IMSI → report whether the subscriber already exists, otherwise append to the csv:

```bash
sudo docker exec ltesystem bash -c "cd /opt/pysim && python3 pySim-read.py -p 0" | grep IMSI
sudo docker exec ltesystem tail -n 2 /data/conf/user_db.csv
```

ACR1281U troubleshooting:

```bash
sudo docker exec ltesystem service pcscd restart
sudo docker exec ltesystem lsusb | grep -iE "acr128|072f"
sudo docker exec ltesystem timeout 6 pcsc_scan -n
```

Reader detection runs in three layers (see `internal/sim/sim.go:checkReader`):
1. USB layer: an `ACR128` string or ACS vendor ID `072f` in `lsusb` means present;
2. PCSC layer: any `Reader` line means present, `Card inserted` means card;
3. pySim direct probe is the last resort only, and **any Python error counts as no reader** (previously a traceback was misreported as id 5 instead of id 2).

The standard API reports hardware errors using HTTP status, `code` and details; see [API](API.md).

pysim is pinned to 2023-07-09 (`ARG PYSIM_COMMIT` in the [`Dockerfile`](../deploy/docker/Dockerfile)) with the custom `testsim` logic overlaid from [`third_party/pysim/cards.py`](../third_party/pysim/cards.py). Do not upgrade to pysim master: its rewritten CLI and card registry are incompatible.

---
**Navigation:** [Docs Index](README.md) · [QUICKSTART](QUICKSTART.md) · [RULES](RULES.md) · [API v1](API.md) · [DEPLOY](DEPLOY.md) · [SIM](SIM.md) · [SDR](SDR.md) · [MIGRATION](MIGRATION.md)
