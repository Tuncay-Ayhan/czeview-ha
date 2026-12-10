# CZEview — Home Assistant integration

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

🇬🇧 English · [🇳🇱 Nederlands](#nederlands)

A Home Assistant custom integration for **CZEview** Wi-Fi cameras (Android package
`com.czeview.net`). CZEview cameras run on the Meari cloud platform, so this
integration is based on the excellent
[Ha-CloudEdge-Meari](https://github.com/ajeanney/Ha-CloudEdge-Meari) project by
Anthony Jeanney (MIT license), with a CZEview app profile added and its own
domain (`czeview`) so it can live next to the original integration.

> ⚠️ **Unofficial.** Not affiliated with CZEview, Meari or any reseller. Cloud
> APIs can change without notice.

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
3. Keep the app profile on **CZEview**.

> 💡 **Use a second account for Home Assistant.** Only one live stream (and one
> motion connection) per account is possible at the same time. Create a second
> CZEview account, share your camera(s) with it from the main account, accept
> the invitation, and use that second account in Home Assistant. Your phone
> keeps working with your main account.

For per-camera options and troubleshooting, see the documentation of the
original project, which applies here as well (the domain is `czeview` instead
of `cloudplus`).

## Next to the original integration

You can install this next to the original integration; they use different
domains. Don't add the same camera to both at the same time.

## Credits and license

MIT license. Based on
[ajeanney/Ha-CloudEdge-Meari](https://github.com/ajeanney/Ha-CloudEdge-Meari),
Copyright (c) 2026 Anthony Jeanney. See [LICENSE](LICENSE).

---

## Nederlands

Een Home Assistant-integratie voor **CZEview**-camera's (Android-pakket
`com.czeview.net`). CZEview draait op het Meari-cloudplatform, daarom is dit
gebaseerd op het project
[Ha-CloudEdge-Meari](https://github.com/ajeanney/Ha-CloudEdge-Meari) van
Anthony Jeanney (MIT-licentie), met een CZEview-profiel erbij en een eigen
domein (`czeview`), zodat het naast het origineel kan bestaan.

> ⚠️ **Onofficieel.** Niet verbonden aan CZEview of Meari. De cloud-API kan
> zonder waarschuwing veranderen.

### Status

Getest met een **ZY-BM6**: inloggen en live beeld werken.
Andere modellen zullen waarschijnlijk werken, maar zijn niet getest.

### Installatie via de Marketplace / HACS

1. Home Assistant 2026.11 of nieuwer: **Instellingen → Marketplace**. Oudere
   versies: **HACS → Integraties**.
2. Menu rechtsboven → **Aangepaste repositories**.
3. Voeg `https://github.com/Tuncay-Ayhan/czeview-ha` toe, categorie **Integratie**.
4. Installeer **CZEview** en herstart Home Assistant.

### Instellen

1. **Instellingen → Apparaten & diensten → Integratie toevoegen → CZEview**.
2. Vul e-mail, wachtwoord, landcode (`NL`) en telefooncode (`31`) in.
3. Laat het app-profiel op **CZEview** staan.

> 💡 **Gebruik een tweede account voor Home Assistant.** Per account kan maar één
> live stream tegelijk. Maak een tweede CZEview-account, deel je camera's
> vanuit je hoofdaccount met dat account, accepteer de uitnodiging en gebruik
> het tweede account in Home Assistant. Je telefoon blijft werken met je
> hoofdaccount.

### Licentie

MIT, gebaseerd op het werk van Anthony Jeanney. Zie [LICENSE](LICENSE).
