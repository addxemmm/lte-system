[English](README.md) | [简体中文](README.zh-CN.md)

# user_db.csv 用户数据库

HSS 用户数据库（srsRAN EPC 用）。

格式（srsRAN 原生，`#` 开头为注释）：

```csv
Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc
```

## 示例卡与种子文件

种子文件自带多个测试用户（如 `ue0/ue1/ue3…`，含常用测试 IMSI），首发开箱即用：

```csv
ue3,mil,001012333333333,00112233445566778899aabbccddeeff,opc,63bfa50ee6523365ff14c1f45f88737d,8001,000000001234,7,dynamic
```

- 2 位 MNC 的 IMSI 前 5 位为 MCC/MNC（如 `00101` → `/api/v1/cell` 填 `mcc=001 mnc=01`）
- `Key`/`OPc` 必须与卡内预置完全一致，否则鉴权失败（表现为 attach 后 `UE Authentication Rejected`）
- 保留 EPC 写回的最新 SQN；先根据鉴权日志区分同步失败与无线掉线，不盲目重置 SQN。

## 加卡

先停止小区，优先用 `/api/v1/subscribers` 管理订户。CSV 替换接口也只在停站时接受；不直接覆盖运行中的数据库。

- 有写卡器：调 `/api/v1/simcards`（自动追加，见 [`docs/SIM.zh-CN.md`](../docs/SIM.zh-CN.md)）
- 无写卡器：按上面格式手写一行 → 调 `/api/v1/config/subscribers` 上传，或直接替换服务器 `/data/conf/user_db.csv` 后重启容器
- `Name` 必须唯一；末尾保留一个空行（srsRAN 解析要求）

## 相关文件

- [`configs/user_db.csv.example`](user_db.csv.example) — 带注释的多用户种子文件
- [`configs/app.yaml.example`](app.yaml.example) 的 `sim_defaults` — `/api/v1/simcards` 缺省值，与示例卡参数对齐
- `sib.conf` / `rb.conf` — srsRAN_4G 小区静态配置（`rb.conf` 即原 srsLTE 的 `drb.conf`，上游改名；`qci 7/9` 承载与旧版一致），跟随镜像
- `rr.conf` — 参考渲染文件；live 版本由 [`internal/lte`](../internal/lte) 在每次 `/api/v1/cell` 时按频段渲染（含显式 `ul_earfcn`，模板见 [`internal/lte/manager.go`](../internal/lte/manager.go)）
- [`configs/sim_profiles.yaml`](sim_profiles.yaml) — 卡型说明

---
**导航：** [仓库根](../README.zh-CN.md) · [SIM](../docs/SIM.zh-CN.md) · [QUICKSTART](../docs/QUICKSTART.zh-CN.md)
