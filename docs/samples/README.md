[English](README.md) | [简体中文](README.zh-CN.md)

# samples — Real-device Samples

Real-device samples (read-only).

- `epc-ue-attached.log` — Complete EPC log of one successful attach (151 lines)
- Key triple in `epc-ue-attached.log` (parsed by `/basicinfo`): `ESM Info: APN <你的APN>` → `Found User <IMSI>` → `get_new_ue_ipv4 pool ip addr <分配IP>`
- When attach fails, compare your live log against it section by section: `epc-ue-attached.log`
- `atr-new-card.txt` / `atr-old-card.txt` — ATRs (`pcsc_scan` output) of two white-card batches; the new batch is registered in [`configs/sim_profiles.yaml`](../../configs/sim_profiles.yaml) as `testsim` compatible card
- With a card writer, check the ATR before writing: `pcsc_scan`

---
**Navigation:** [Docs Index](../README.md) · [QUICKSTART](../QUICKSTART.md)
