[English](QUICKSTART.md) | [简体中文](QUICKSTART.zh-CN.md)

# Quick start

Use only the `/api/v1` standard API. Run these commands on the SDR server; an already programmed SIM does not need programming again.

## 1. Inspect first

```bash
BASE=http://127.0.0.1:8081
curl --fail "$BASE/api/v1/cell"
curl --fail "$BASE/api/v1/profile"
curl --fail "$BASE/api/v1/subscribers"
```

The subscriber inventory lists provisioned SIMs, not current connections. Do not print the full `user_db.csv`: it contains authentication keys.

## 2. Start using the saved profile

Run only while the cell is stopped. `{}` inherits the saved band, APN, DNS, gains and network settings instead of overwriting a working configuration.

```bash
curl --fail -X POST "$BASE/api/v1/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

For a first deployment without a profile, supply the initial parameters documented in [API](API.md). `network: "auto"` selects the container's default IPv4 uplink, fixed to `eth0` in bridge mode. Validate DNS reachability before setting `dns`; never advertise Docker's loopback resolver to a handset.

## 3. Handset setup

1. Use a distinct IMSI for each SIM with matching subscriber credentials. Reusing one IMSI on two devices replaces the subscriber context rather than creating two independent users.
2. Select the configured test network. Android's APN **Name** is a local display label; the **APN** field is the network identifier that must match the server.
3. Save/select the APN, disable Wi-Fi, enable cellular data and toggle airplane mode to establish a new default bearer. Editing a UI field does not immediately change an existing bearer.

An explicitly incorrect APN is rejected. An omitted APN selects the default and is distinct from a wrong APN. APN selection is separate from SIM AKA authentication. This core provides IPv4 data, not IMS/VoLTE.

## 4. Check multiple UEs and connectivity

```bash
curl --fail "$BASE/api/v1/ues"
curl --fail "$BASE/api/v1/diagnostics/connectivity"
```

Use the session collection to inspect each IMSI's IP and state. Provisioned subscribers, core sessions, radio connections and working Internet connections are different counts. Historical Attach logs do not prove current connectivity. Open websites by domain simultaneously on both handsets for an end-to-end multi-UE test.

If IP connectivity works but domains fail, inspect PCO DNS and resolver reachability. For radio drops, inspect eNB HARQ, RF timing and signal quality rather than blindly increasing PRBs or changing SIM credentials.

## 5. Stop

```bash
curl --fail -X DELETE "$BASE/api/v1/cell"
```

Stop the cell before subscriber changes or SIM programming to avoid racing EPC SQN writes. Preserve the data volume and rollback image during upgrades; see [DEPLOY](DEPLOY.md).
