[English](RULES.md) | [简体中文](RULES.zh-CN.md)

# 使用规则

## 持久化与生命周期

| 内容 | 位置 | 语义 |
|---|---|---|
| 启动配置 | `/data/last_start.json` | 复用配置，不自动发射 |
| 订户库 | `/data/conf/user_db.csv` | 认证材料与 SQN，必须保密和保留 |
| 日志、抓包 | `/data/log/` | 历史证据，不等于在线状态 |
| EPC/eNB 会话 | 当前进程 | 重启后重建 |

一个容器运行一组 EPC/eNB，不等于只支持一个 UE。srsRAN 的核心网和基站维护多个独立用户上下文；旧文档“首台独占上网”的说法不正确，已删除。编译容量上限也不等于当前硬件可稳定支持的终端数。

## 标准操作

```bash
BASE=http://127.0.0.1:8081
curl --fail "$BASE/api/v1/cell"
curl --fail "$BASE/api/v1/profile"
curl --fail "$BASE/api/v1/subscribers"
curl --fail "$BASE/api/v1/ues"
# 空闲时启动；不会覆盖保存的 DNS
curl --fail -X POST "$BASE/api/v1/cell" -H 'Content-Type: application/json' -d '{}'
# 结束
curl --fail -X DELETE "$BASE/api/v1/cell"
```

API 请求字段优先于保存的 profile，profile 优先于服务端默认。仅发送想改的字段；Postman 中启动请求的默认 `{}` 用于复用，不是首次安装配置。

## 多设备管理

- 一个 IMSI 对应一个订户身份；每个终端使用不同 IMSI。相同 IMSI 的重复接入会替换上下文。
- 订户清单是配置，UE 会话集合是运行证据。不要把最后一个 APN、IMSI、IP 的独立日志行拼接成一台设备。
- 单 APN 默认承载与多 UE 是兼容的。APN UI“名称”不是 APN 标识；严格匹配发生于新承载请求，不会追溯修改旧连接。
- 订户变更要求小区停止，并与启动互斥；禁止用旧 CSV 覆盖 EPC 更新后的 SQN。写卡不会自动启动基站。

## 网络与升级

默认使用独立 [bridge 编排](../deploy/docker/docker-compose.bridge.yml)，仅发布 API TCP 8081；S1AP/GTP-U 在容器内部，不需要发布。出口 `auto` 在当前 namespace 解析，终端 PCO DNS 与容器自身 DNS 分开配置。

Stop 只回收本 Manager 的进程和规则；不要对主机执行全局 iptables flush 或 Docker volume prune。镜像升级保留实际 Compose 项目名、数据卷、BlackSDR compat FPGA 和旧镜像。详见 [DEPLOY](DEPLOY.zh-CN.md)。

射频参数须与设备、天线和测试环境匹配。虚拟机 USB 默认 25 PRB；多 UE 共用无线资源，增加终端数不自动增加带宽。测试结束后显式停止小区。
