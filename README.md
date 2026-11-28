<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:202323,55:303635,100:e7ac80&text=XMTG&fontColor=f1d6b4&fontSize=58&fontAlignY=38&desc=Xiaomi%20Mi%20scale%20MQTT%20To%20Garmin%20Connect&descSize=20&descColor=f1d6b4&descAlignY=60" width="100%" alt="" />

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.13-e7ac80?style=for-the-badge&logo=python&logoColor=e7ac80&labelColor=303635)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-multi--arch-e7ac80?style=for-the-badge&logo=docker&logoColor=e7ac80&labelColor=303635)](https://github.com/mirecekd/xmtg/pkgs/container/xmtg)
[![MQTT](https://img.shields.io/badge/MQTT-ESPHome-e7ac80?style=for-the-badge&logo=mqtt&logoColor=e7ac80&labelColor=303635)](https://esphome.io/)
[![Garmin Connect](https://img.shields.io/badge/Garmin-Connect-e7ac80?style=for-the-badge&logo=garmin&logoColor=e7ac80&labelColor=303635)](https://connect.garmin.com)
[![License MIT](https://img.shields.io/badge/License-MIT-e7ac80?style=for-the-badge&labelColor=303635)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/mirecekd/xmtg/docker-build.yml?branch=master&style=for-the-badge&label=BUILD&color=e7ac80&labelColor=303635)](https://github.com/mirecekd/xmtg/actions)

[![Buy Me a Beer](https://img.shields.io/badge/If%20you%20like%20my%20work%20you%20can-Buy%20Me%20a%20Beer%20%F0%9F%8D%BA-e7ac80?style=for-the-badge&labelColor=303635)](https://buymeacoffee.com/mirecekd) [![PayPal](https://img.shields.io/badge/or%20send%20me%20a%20tip%20via-PayPal-e7ac80?style=for-the-badge&logo=paypal&logoColor=e7ac80&labelColor=303635)](https://www.paypal.me/mirecekd)

</div>

## 🚀 What is XMTG?

A small Docker container that bridges body-composition measurements from a Xiaomi Mi Smart Scale (and other BLE-capable smart scales), read via ESPHome and published to MQTT, into [Garmin Connect](https://connect.garmin.com). Step on the scale and the measurement shows up in your Garmin account.

## 🧠 How it works?

### 1. Listen
- ESPHome reads the scale over BLE and publishes a JSON payload (`Weight`, `BMI`, `Body Fat`, `Water`, `Muscle Mass`, `Bone Mass`, `Visceral Fat`, `Basal Metabolism`, `Metabolic Age`, `TimeStamp`, ...) to an MQTT topic. `xmtg` subscribes to it.

### 2. Sign in once
- On startup `xmtg` logs in to Garmin Connect. The DI OAuth tokens are persisted to `/data/garminconnect`, so restarts and image upgrades reuse them and do not re-authenticate. This avoids Garmin rate-limits.

### 3. Upload
- Every message is parsed and uploaded with the `garminconnect` library (`add_body_composition`). Duplicate or unavailable readings are skipped. A transient connection error is retried with exponential backoff, and an expired token is refreshed once.

## ✨ Features

- Multi-arch image (`linux/amd64`, `linux/arm64`) published to GHCR by GitHub Actions.
- Token-first Garmin login with a persisted token store.
- Retry with exponential backoff and jitter on connection errors (`UPLOAD_RETRIES`, `UPLOAD_BACKOFF`).
- Deduplication of identical consecutive payloads; `unavailable` readings are ignored.
- One container per Garmin account, each with its own token volume.

## 🛠️ Technology Stack

Python 3.13, `paho-mqtt`, `python-garminconnect`, Docker (multi-arch), GitHub Actions, ESPHome on the scale side.

## 📦 Get the image

Pre-built multi-arch images are published to GitHub Container Registry:

```bash
docker pull ghcr.io/mirecekd/xmtg:latest
```

Available tags:

- `latest` - newest commit on `master`
- `vX.Y.Z` / `X.Y` - released versions
- `sha-<commit>` - exact commit

Build locally (optional):

```bash
git clone https://github.com/mirecekd/xmtg
cd xmtg
docker build -t mirecekd/xmtg .
```

## ⚙️ Run

Create a Docker volume for the persisted Garmin tokens (one-off):

```bash
docker volume create xmtg_garmin_tokens
```

Run the container (replace the values):

```bash
docker run -d \
  --name xmtg \
  --restart unless-stopped \
  -e MQTT_BROKER=127.0.0.1 \
  -e MQTT_PORT=1883 \
  -e MQTT_USER=xmtg \
  -e MQTT_PASS=xmtg_secret \
  -e MQTT_TOPIC=miscale/USER/weight \
  -e MQTT_TTL=60 \
  -e GARMIN_USER=yourmail@domain.com \
  -e GARMIN_PASS=t0p53cr3t \
  -v xmtg_garmin_tokens:/data/garminconnect \
  ghcr.io/mirecekd/xmtg:latest
```

On the first start the container performs a credential login to Garmin Connect and saves the OAuth tokens into the volume. Every later restart (or image upgrade) reuses them.

> **Note:** Garmin accounts with MFA enabled are not supported - the credential login is non-interactive.

### Multiple users on the same host

Run one container per Garmin account, each with its **own** named token volume so the tokens do not collide:

```bash
# Container 1 (Mirecek)
docker run -d --name xmtg-mirecek --restart unless-stopped \
  -e MQTT_BROKER=192.168.0.10 -e MQTT_PORT=1883 \
  -e MQTT_USER=... -e MQTT_PASS=... \
  -e MQTT_TOPIC=miscale/Mirecek/weight -e MQTT_TTL=60 \
  -e GARMIN_USER=... -e GARMIN_PASS=... \
  -v xmtg-mirecek_garmin_tokens:/data/garminconnect \
  ghcr.io/mirecekd/xmtg:latest

# Container 2 (Lucinka)
docker run -d --name xmtg-lucinka --restart unless-stopped \
  -e ... \
  -v xmtg-lucinka_garmin_tokens:/data/garminconnect \
  ghcr.io/mirecekd/xmtg:latest
```

### Synology

On a Synology NAS the same `docker run` command works over SSH. In Container Manager just create a named volume or a shared folder mount for `/data/garminconnect`.

## 🧭 Configuration

| Variable             | Required | Default                | Description                                      |
|----------------------|:--------:|------------------------|--------------------------------------------------|
| `MQTT_BROKER`        |    yes   | -                      | MQTT broker host                                 |
| `MQTT_PORT`          |    yes   | -                      | MQTT broker port                                 |
| `MQTT_USER`          |    yes   | -                      | MQTT username (also used as `client_id`)         |
| `MQTT_PASS`          |    yes   | -                      | MQTT password                                    |
| `MQTT_TOPIC`         |    yes   | -                      | Topic to subscribe                               |
| `MQTT_TTL`           |    yes   | -                      | MQTT keep-alive (seconds)                        |
| `GARMIN_USER`        |    yes   | -                      | Garmin Connect e-mail                            |
| `GARMIN_PASS`        |    yes   | -                      | Garmin Connect password                          |
| `GARMIN_TOKENSTORE`  |    no    | `/data/garminconnect`  | Directory used for persisted DI OAuth tokens     |
| `UPLOAD_RETRIES`     |    no    | `5`                    | Max Garmin upload attempts (exponential backoff) |
| `UPLOAD_BACKOFF`     |    no    | `2`                    | Initial retry delay in seconds, doubles each retry |
| `VERBOSE`            |    no    | `false`                | Set to `1`/`true` to enable DEBUG logging        |

With the defaults a failing upload is retried after about 2, 4, 8 and 16 seconds (each with +/-20 % jitter). The wait happens inside the MQTT callback, so keep the values small.

## 📨 Expected MQTT payload

```json
{
  "TimeStamp": "2025-01-01 08:30:00",
  "Weight": 78.4,
  "BMI": 24.1,
  "Body Fat": 18.7,
  "Water": 56.2,
  "Muscle Mass": 60.1,
  "Bone Mass": 3.2,
  "Visceral Fat": 8.0,
  "Visceral Fat Rating": 8,
  "Basal Metabolism": 1734,
  "Metabolic Age": 31,
  "Lean Body Mass": 63.7,
  "Protein": 17.2
}
```

If any of `Weight`/`BMI`/`Body Fat` is the literal string `"unavailable"`, the message is ignored. Identical consecutive payloads are deduplicated.

## 🙏 Credits

- **lolouk44** - original Xiaomi body-scale BLE reader: <https://github.com/lolouk44/xiaomi_mi_scale>
- **Jarek Hartman & Masayuki Hamasaki** - Garmin ANT+ FIT file work: <https://github.com/jaroslawhartman/withings-garmin-v2>, <https://github.com/jaroslawhartman/withings-sync>
- **Bastien Abadie** - original Garmin Connect uploader: <https://github.com/La0/garmin-uploader>
- **cyberjunky** - `python-garminconnect` library that powers the current upload path: <https://github.com/cyberjunky/python-garminconnect>

## ☕ Support

If this project saves you time, consider buying me a coffee or sending a tip, it helps keep things going.

<div align="center">

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/mirecekd) [!["PayPal.me"](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.me/mirecekd)

</div>

## 📄 License

MIT License - see the `LICENSE` file for details.

## 👤 Author

Miroslav Dvorak - mirecekd@gmail.com

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:e7ac80,55:303635,100:202323" width="100%" alt="" />
