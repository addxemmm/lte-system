[English](QUICKSTART.md) | [简体中文](QUICKSTART.zh-CN.md)

# 快速入网

只使用 `/api/v1` 标准接口。以下命令在 SDR 服务器执行；已写好的 SIM 不需要再次写卡。

## 1. 先看现状

```bash
BASE=http://127.0.0.1:8081
curl --fail "$BASE/api/v1/cell"
curl --fail "$BASE/api/v1/profile"
curl --fail "$BASE/api/v1/subscribers"
```

订户清单表示允许接入的卡，不表示当前在线。不要打印完整 `user_db.csv`，其中含认证密钥。

## 2. 复用配置启动

仅在小区停止时执行。`{}` 继承保存的频段、APN、DNS、增益和网络设置，避免示例覆盖已验证配置。

```bash
curl --fail -X POST "$BASE/api/v1/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

首次部署没有 profile 时，在 [API](API.zh-CN.md) 中填写完整启动参数。`network: "auto"` 选择当前容器的默认 IPv4 出口；bridge 内固定为 `eth0`。先验证实际 DNS 可达再配置 `dns`，不要把 Docker loopback resolver 下发给手机。

## 3. 手机设置

1. 各 SIM 使用独立 IMSI，且认证材料与订户库一致；两台设备使用同一 IMSI 会发生上下文替换，不是两个独立用户。
2. 选择本项目配置的测试网络。Android APN 的“名称”只是本地显示标签，可任意填写；“APN”栏才是网络标识，必须匹配服务端配置。
3. 修改 APN 后保存并选中，关闭 Wi-Fi、开启蜂窝数据，再开关一次飞行模式，重新建立默认承载。已有承载不会因编辑 UI 字段立即改变。

显式错误 APN 会被拒绝；没有发送 APN 与发送错误 APN 是不同情况，前者使用默认 APN。APN 不是用户认证密码，SIM AKA 认证仍然独立进行。该核心网提供 IPv4 数据，不提供 IMS/VoLTE 服务。

## 4. 检查多 UE 与联网

```bash
curl --fail "$BASE/api/v1/ues"
curl --fail "$BASE/api/v1/diagnostics/connectivity"
```

使用会话集合核对每个 IMSI 的独立 IP 和状态。配置的订户数、核心网会话数、无线连接数与实际可上网设备数不等价；历史 Attach 日志也不代表当前在线。两部手机同时通过域名打开网页，才是端到端多终端验证。

若 IP 可达而域名失败，优先查 PCO DNS 和解析器；若无线掉线，查 eNB HARQ、射频时序和信号，而不是盲目扩大 PRB 或改 SIM 密钥。

## 5. 停止

```bash
curl --fail -X DELETE "$BASE/api/v1/cell"
```

修改订户或写卡前先停止小区，防止与 EPC 的 SQN 写回竞争。升级保留数据卷和回滚镜像，详见 [DEPLOY](DEPLOY.zh-CN.md)。
