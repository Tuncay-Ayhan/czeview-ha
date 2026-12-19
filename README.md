# CZEview - Home Assistant integration

[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://github.com/hacs/integration)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Home Assistant custom integration for the **CZEview** app and its Wi-Fi
cameras (Android package `com.czeview.net`). Sign in with your CZEview account
and your cameras show up in Home Assistant.

**Good to know:** CZEview is built on the **Meari** cloud platform, the same
platform behind apps such as **CloudEdge**, CloudPlus, ANRAN, Arenti, ieGeek and
others. If your camera works with one of those apps, or you found this by
searching for Meari or CloudEdge, check which app you actually use: this
integration is for the **CZEview** app only and has its own domain (`czeview`).
For the other apps, see
[Ha-CloudEdge-Meari](https://github.com/ajeanney/Ha-CloudEdge-Meari).

> ⚠️ **Unofficial.** Not affiliated with CZEview, Meari or any reseller. Cloud APIs can change without notice.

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
- Sound alerts (for example baby cry or noise) are reported separately from
  motion, so motion automations do not fire on crying
- Camera settings as Home Assistant entities (LED, PIR, siren, day/night, ...)
- Settings such as Motion Timeout and Wake on Motion are remembered across restarts
- A camera's entities show as unavailable while the camera is offline
- Per-camera options: stream video password and status poll interval
- PTZ via the `czeview.ptz` service for cameras that support it
- If your password is rejected, Home Assistant asks you to sign in again
  (reauthentication) instead of retrying in the background

## Screenshots

Click any preview to open the full-size screenshot.

### Integration and devices

[![CZEview integration overview (click to enlarge)](https://raw.githubusercontent.com/Tuncay-Ayhan/czeview-ha/main/images/integration-overview-thumb.png)](https://raw.githubusercontent.com/Tuncay-Ayhan/czeview-ha/main/images/integration-overview.png)

### Camera controls and activity

[![Camera controls and recent activity (click to enlarge)](https://raw.githubusercontent.com/Tuncay-Ayhan/czeview-ha/main/images/camera-controls-activity-thumb.png)](https://raw.githubusercontent.com/Tuncay-Ayhan/czeview-ha/main/images/camera-controls-activity.png)

### Camera controls and sensors

[![Camera controls and sensors (click to enlarge)](https://raw.githubusercontent.com/Tuncay-Ayhan/czeview-ha/main/images/camera-controls-sensors-thumb.png)](https://raw.githubusercontent.com/Tuncay-Ayhan/czeview-ha/main/images/camera-controls-sensors.png)

## Installation

### HACS / Home Assistant Marketplace (recommended)

1. Home Assistant 2026.11 or newer: open **Settings → Marketplace**. Older
   versions: open **HACS → Integrations**.
2. Search for **CZEview**.
3. Install it and restart Home Assistant.

Requires Home Assistant 2024.11 or newer.

### HACS custom repository (fallback)

If CZEview does not show up in the search yet (for example right after a
release), add it by hand:

1. Open HACS (or the Marketplace) → three-dot menu → **Custom repositories**.
2. Add `https://github.com/Tuncay-Ayhan/czeview-ha`, category **Integration**.
3. Install **CZEview** and restart Home Assistant.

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

Open a camera's **Configure** to set its stream video password (only needed
when end-to-end encryption is on) and the status poll interval (15 to 3600
seconds, default 300).

If CZEview rejects your password, for example after you changed it in the app,
Home Assistant shows a "Reauthenticate" notice. Enter the new password there.

For per-camera options and troubleshooting, see the documentation of the
original project, which applies here as well (the domain is `czeview` instead
of `cloudplus`).

## Credits and license

Based on the open-source
[Ha-CloudEdge-Meari](https://github.com/ajeanney/Ha-CloudEdge-Meari) project by
Anthony Jeanney. That project supports several Meari-based apps; this repository
adds a CZEview profile and uses its own domain, so both can be installed side
by side. Don't add the same camera to both.

MIT license, Copyright (c) 2026 Anthony Jeanney for the original work.
See [LICENSE](LICENSE).
