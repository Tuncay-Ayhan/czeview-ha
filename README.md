# CZEview — Home Assistant integration

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Home Assistant custom integration for the **CZEview** app and its Wi-Fi
cameras (Android package `com.czeview.net`). Sign in with your CZEview account
and your cameras show up in Home Assistant. This integration is only for
CZEview: it is not meant for CloudEdge, Arenti or other camera apps, and it
has its own domain (`czeview`).

> ⚠️ **Unofficial.** Not affiliated with CZEview or any camera brand or
> reseller. Cloud APIs can change without notice.

## Status

Tested with a **ZY-BM6** camera: login and live stream work.
Other CZEview models are likely to work but are untested. The app identity
values (`141`, app version `6.2.2`, version code `622`) were derived from the
app's public information and not from the app itself, so please report
problems.

## Features

- Live video stream served by Home Assistant (video is copied, not transcoded)
- Idle stream for battery cameras, so Frigate / go2rtc keep a source while the
  camera sleeps
- Motion / person / pet / package alerts via MQTT
- Wake control for battery cameras
- Camera settings as Home Assistant entities (LED, PIR, siren, day/night, ...)
- PTZ via the `czeview.ptz` service for cameras that support it

## Installation

### Home Assistant Marketplace / HACS

1. Home Assistant 2026.11 or newer: **Settings → Marketplace**. Older versions:
   **HACS → Integrations**.
2. Three-dot menu → **Custom repositories**.
3. Add `https://github.com/Tuncay-Ayhan/czeview-ha`, category **Integration**.
4. Install **CZEview** and restart Home Assistant.

### Manual

Copy [`custom_components/czeview`](custom_components/czeview) to
`<config>/custom_components/czeview` and restart Home Assistant.

## Setup

1. **Settings → Devices & services → Add integration → CZEview**.
2. Enter email, password, country code (e.g. `NL`) and phone code (e.g. `31`).

> 💡 **Use a second account for Home Assistant.** Only one live stream (and one
> motion connection) per account is possible at the same time. Create a second
> CZEview account, share your camera(s) with it from the main account, accept
> the invitation, and use that second account in Home Assistant. Your phone
> keeps working with your main account.

For per-camera options and troubleshooting, see the documentation of the
original project, which applies here as well (the domain is `czeview` instead
of `cloudplus`).

## Background, credits and license

CZEview's cloud service is built on the Meari platform, which is why this
integration could be based on the open-source
[Ha-CloudEdge-Meari](https://github.com/ajeanney/Ha-CloudEdge-Meari) project by
Anthony Jeanney. That project supports several other apps; this repository
adds a CZEview profile, uses its own domain so both can be installed side by
side, and only ever talks to CZEview. Don't add the same camera to both.

MIT license, Copyright (c) 2026 Anthony Jeanney for the original work.
See [LICENSE](LICENSE).
