[English](README.md) | [简体中文](README.zh-CN.md)

# samples 真机样本

真机样本（只读）。

- `epc-ue-attached.log` — 一次成功入网的完整 EPC 日志（151 行）
- `epc-ue-attached.log` 关键三连（`/basicinfo` 就是解析这三行）：`ESM Info: APN <你的APN>` → `Found User <IMSI>` → `get_new_ue_ipv4 pool ip addr <分配IP>`
- 调不通时拿你的实时日志和它逐段对照：`epc-ue-attached.log`
- `atr-new-card.txt` / `atr-old-card.txt` — 两批白卡的 ATR（`pcsc_scan` 输出），新批次已在 [`configs/sim_profiles.yaml`](../../configs/sim_profiles.yaml) 登记为 `testsim` 兼容卡
- 有写卡器后写卡前先对 ATR：`pcsc_scan`

---
**导航：** [文档索引](../README.zh-CN.md) · [QUICKSTART](../QUICKSTART.zh-CN.md)
