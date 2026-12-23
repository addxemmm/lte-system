[English](SDR.md) | [简体中文](SDR.zh-CN.md)

# Radio Guide (USRP B210 / bladeRF, server side)

## 1. USRP B210: Genuine vs BlackSDR clone

Genuine Ettus B210 and BlackSDR clone use different FPGAs; images are NOT interchangeable:

| Image | Size | Location | Hardware | SHA256 Prefix |
|---|---|---|---|---|
| `usrp_b210_fpga.bin` (under `ettus-B210-stock/`) | 4,224,632 B | [`firmware/uhd/ettus-B210-stock/`](../firmware/uhd/ettus-B210-stock) | Genuine B210 | `4ab68af9…` |
| `usrp_b210_fpga.bin` (under `blacksdr-B210mini-clone/`) | 3,825,788 B | [`firmware/uhd/blacksdr-B210mini-clone/`](../firmware/uhd/blacksdr-B210mini-clone) | BlackSDR compatible board | `8e2acce1…` |

Same filename in both dirs — identify by **directory name + `SHA256SUMS`** (`sha256sum -c`), see [`firmware/uhd/README.md`](../firmware/uhd/README.md).

Switching is done by [`deploy/docker/select-uhd-fpga.sh`](../deploy/docker/select-uhd-fpga.sh), essentially overwriting `usrp_b210_fpga.bin` under `UHD_IMAGES_DIR`:

```bash
UHD_FPGA=compat sudo docker compose -f deploy/docker/docker-compose.bridge.yml up -d
sudo docker exec ltesystem select-uhd-fpga compat
sudo docker exec ltesystem select-uhd-fpga stock
sudo docker exec ltesystem md5sum /usr/share/uhd/images/usrp_b210_fpga*.bin
echo $UHD_IMAGES_DIR
```

`Dockerfile` first runs `/usr/lib/uhd/utils/uhd_images_downloader.py` to fetch the stock image, then `COPY firmware/uhd/*.bin` to overwrite it. This machine uses `UHD_FPGA=compat` (see `docker-compose.yml`).

Hardware requirements: USB3 port + sufficient power (B210 at full TX power drops off the bus on USB2/weak power). Check as follows:

```bash
sudo docker exec ltesystem uhd_find_devices
```

Normal output contains `B210`/`B200`, serial, USB `3.0`; if empty or only `No UHD Devices Found`, check `lsusb`, change cable/port, or add an externally powered Hub; on FPGA mismatch switch `stock/compat` then `docker restart ltesystem`.

## Antennas (Important, Hard-Learned)

- You must use **700–2700MHz wideband 4G antennas** (the previously validated paddle panel antenna). Ordinary **2.4GHz WiFi whip antennas mismatch at B7 (2.68G) and barely radiate at B3 (1.84G)**; symptoms: CPE connects but lags by seconds, phones find no network — unrelated to eNB config, don't waste time on software.
- Connect both to TX/RX and RX2 and tighten; keep phones 1–3 m from antennas during tests (too close saturates, farther finds nothing).

## 2. bladeRF Devices

Supports x40 / xA4 / 2.0 micro with `device_name=bladerf`:

```bash
sudo docker exec ltesystem bladeRF-cli -e info
```

Per your model, place the `hostedx40.rbf` / `hostedxA4.rbf` / `hosted2.0micro.rbf` firmware into [`firmware/bladerf/`](../firmware/bladerf) (currently only a placeholder `README.md`; bake into `/etc/Nuand/bladeRF/` once hardware is available).

## 3. `/api/v1/cell` Radio Parameters

```bash
curl -s -X POST http://192.0.2.10:8081/api/v1/cell \
  -H 'Content-Type: application/json' \
  -d '{"band":"41","apn":"srsapn","mcc":"001","mnc":"01","network":"eth0","sdr":"auto","device_args":"auto","tx_gain":80,"rx_gain":40}' ; echo
```

- `sdr`: `uhd` (B210) | `bladerf` (`device_name=bladerf`) | `zmq` (simulation) | `auto` (if bladeRF is present and no B210, choose bladeRF; otherwise follow `default_sdr` in [`configs/app.yaml.example`](../configs/app.yaml.example)).
- `device_args`: passed through to `enb.conf [rf] device_args`. With `auto` + detected B210, the server auto-injects VM-USB stabilizing params (`recv/send_frame_size=9232`, `num_recv/send_frames=64`); explicit params always win; bladeRF/ZMQ are unaffected.
- `tx_gain/rx_gain`: override `default_tx_gain: 80` / `default_rx_gain: 40`; for B210 start from the defaults, don't max out directly.
- `n_prb`: default `25` (5MHz). VM USB throughput is limited; 10MHz (`50`) easily hits `Tx while waiting for EOB, timed out`, causing choppy signal and phones finding no network; bare metal may raise to `50`/`100`.

> VM USB troubleshooting: `sudo docker exec ltesystem grep -c "timed out" /data/log/enb_run.log` — steady growth within 1 minute means USB can't keep up; lower `n_prb` to `25` (already the default) first, then check host load and USB3 passthrough.

> `network` is the server uplink NIC name (e.g. `eth0`/`enpXsY`), not `wlo1` (the laptop Wi-Fi name from old docs). Confirm with `ip route get 8.8.8.8`.

## 4. Bridge, privileges and USB

```yaml
# Standalone deploy/docker/docker-compose.bridge.yml
networks: [lte-uplink]
privileged: true
volumes: [/dev/bus/usb:/dev/bus/usb]
```

The integrated EPC/eNB creates SGi inside the container network namespace. Standalone bridge orchestration fixes the uplink to `eth0` and publishes only API TCP 8081. `network: "auto"` resolves that namespace's default route, independent of host interface names. Privileged mode and USB mapping remain for existing TUN, realtime and USRP/ACR1281U compatibility; least-privilege operation needs separate validation. Host networking is not a srsRAN requirement. Never run RF on the development machine.

## 5. Common Errors

| Phenomenon | Cause / Handling |
|---|---|
| `No UHD Devices Found` | USB2/power/cable issue; switch to USB3, confirm with `lsusb`, check the boot probe via `docker logs ltesystem` |
| `FPGA mismatch / failed to load` | Wrong image; restart after `select-uhd-fpga compat` (BlackSDR compatible board) or `stock` (genuine) |
| `bladeRF-cli: No devices` | USB not passed through / rbf missing; check the mapping, place the matching `hosted*.rbf` into [`firmware/bladerf`](../firmware/bladerf) |
| `pcsc_scan: No readers` | Missing `privileged`/USB mapping; `service pcscd start`, `lsusb \| grep ACR128` |
| `8081 connection refused` | Container down / port taken; `docker ps`, `docker logs --tail 200 ltesystem` |
| Phone finds no network | Check TX stability first (previous rows); then confirm the phone supports the band, antennas are on TX/RX, distance is within 1 m, and wait minutes on manual search |
| No signal / abnormal gain | `tx_gain/rx_gain` too high/low; start with 80/40, antennas on the TX/RX port |

---
**Navigation:** [Docs Index](README.md) · [QUICKSTART](QUICKSTART.md) · [RULES](RULES.md) · [API v1](API.md) · [DEPLOY](DEPLOY.md) · [SIM](SIM.md) · [SDR](SDR.md) · [MIGRATION](MIGRATION.md)
