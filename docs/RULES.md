[English](RULES.md) | [简体中文](RULES.zh-CN.md)

# Usage rules

## Persistence and lifecycle

| Content | Location | Meaning |
|---|---|---|
| Launch profile | `/data/last_start.json` | Reuse configuration, no automatic RF start |
| Subscriber database | `/data/conf/user_db.csv` | Sensitive credentials and SQN; preserve privately |
| Logs and captures | `/data/log/` | Historical evidence, not current online state |
| EPC/eNB sessions | Current processes | Re-established after restart |

One EPC/eNB pair per container does not mean one UE. The core and base station maintain multiple user contexts. The old statement that the first UE monopolizes Internet access was incorrect and has been removed. A compiled capacity limit is not a hardware performance guarantee.

## Standard operations

```bash
BASE=http://127.0.0.1:8081
curl --fail "$BASE/api/v1/cell"
curl --fail "$BASE/api/v1/profile"
curl --fail "$BASE/api/v1/subscribers"
curl --fail "$BASE/api/v1/ues"
# Start only when idle; preserve saved DNS
curl --fail -X POST "$BASE/api/v1/cell" -H 'Content-Type: application/json' -d '{}'
# Stop
curl --fail -X DELETE "$BASE/api/v1/cell"
```

Request fields override the saved profile, which overrides server defaults. Send only intentional changes. Postman's default `{}` start body is for reuse, not first-time setup.

## Multi-device management

- Use a different IMSI per device. Duplicate attachment with one IMSI replaces its context.
- Subscriber inventory is configuration; the UE collection is runtime evidence. Never combine unrelated last-seen APN, IMSI and IP log lines into a device.
- A single APN/default bearer supports multiple UEs. The APN UI label is not the identifier. Matching applies to new bearer requests, not retroactive changes to existing connections.
- Subscriber mutations require a stopped cell and are serialized with startup. Never overwrite current EPC SQNs with an old CSV. SIM programming does not start the cell.

## Networking and upgrades

Use the standalone [bridge deployment](../deploy/docker/docker-compose.bridge.yml), publishing only API TCP 8081. Internal S1AP/GTP-U need no published ports. `auto` resolves the uplink in the current namespace; handset PCO DNS is separate from container DNS.

Stop removes only this Manager's processes and rules. Never globally flush host iptables or prune Docker volumes. Preserve the Compose project, data volume, BlackSDR compat FPGA and old image when upgrading; see [DEPLOY](DEPLOY.md).

Match RF settings to the hardware, antennas and test environment. VM USB defaults to 25 PRBs. Multiple UEs share radio resources; more devices do not create more bandwidth. Explicitly stop the cell after testing.
