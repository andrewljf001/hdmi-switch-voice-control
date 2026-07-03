# HDMI Switch Voice Control

**Goal: say *"Alexa, switch to PS5"* — and your HDMI switch changes input. Or *"turn off the TV"* — and it does.**

This repo is the community build site for bringing Mrocioa HDMI switches into **Home Assistant** (and through it: Alexa, Google Home, Apple HomeKit) using a cheap ESP32 as a BLE↔Wi-Fi bridge.

**Status: 🚧 early stage / contributors wanted.** The manufacturer has published the [full BLE protocol](https://github.com/andrewljf001/hdmi-switch-ble-protocol) and a draft ESPHome config (below). What's missing is hands-on validation and polish — that's where you come in.

## Why this is a fun weekend project

- The protocol is **plain text over BLE** (`AT+CCC = 3` switches to input 3). No reverse engineering needed — it's [fully documented](https://github.com/andrewljf001/hdmi-switch-ble-protocol).
- The switch reports **what's plugged into each port** (it can tell a PS5 from an Xbox from a Fire TV) and can send **CEC commands to your TV** — including power. That's the "voice controls the TV" part: it's one `AT+CEC = O` away.
- Total hardware: the switch + any ESP32 dev board (~$5). Everything else is software.

## Architecture

```
"Alexa, switch to PS5"
        │
   Alexa / Google / Siri
        │  (Home Assistant's built-in bridges)
   Home Assistant
        │  (native API / Wi-Fi)
   ESP32 running ESPHome        ← this repo
        │  (BLE, protocol: AT commands)
   Mrocioa HDMI switch
        │  (HDMI-CEC)
   TV + PS5/Xbox/Apple TV/...
```

## Hardware you need

| Part | Where |
|---|---|
| Mrocioa 5×1 HDMI 2.1 switch ($79.99) **or** 3×1 ($59.99) | [5×1 on Amazon](https://www.amazon.com/dp/B0FQ2Z6HP7) · [3×1 on Amazon](https://www.amazon.com/dp/B0FMY4NTTK) |
| Any ESP32 / ESP32-S3 dev board | ~$5 anywhere |
| A machine running Home Assistant | Pi, NAS, old laptop, Docker |

*(Disclosure: this is the manufacturer's repo; the Amazon links are our own listings. The protocol is open and MIT-licensed either way.)*

## Current state

- ✅ Protocol fully documented → [hdmi-switch-ble-protocol](https://github.com/andrewljf001/hdmi-switch-ble-protocol)
- ✅ Draft ESPHome bridge config → [`esphome/hdmi-switch-bridge.yaml`](esphome/hdmi-switch-bridge.yaml) — implements input `select`, auto-switch `switch`, CEC `button`s, per-port device sensors, and the protocol's fragment-reassembly quirk
- ⚠️ **The draft config is untested on real hardware.** The two characteristic UUIDs (`FFF1`/`FFF2`) are educated guesses for this module family and need confirmation with a BLE scanner
- ⬜ Validation on a real switch (3-port and 5-port)
- ⬜ Wi-Fi/BLE coexistence tuning on ESP32-S3
- ⬜ Polished docs: flashing guide, HA screenshots, Alexa/Google setup walkthrough
- ⬜ Stretch: a native Home Assistant integration (no ESP32 needed, using HA's Bluetooth stack)

## How to contribute

1. Grab the hardware, flash the draft config, and open an issue with your logs — working or not, both are gold
2. Confirm the characteristic UUIDs with nRF Connect and PR the fix
3. Improve the YAML (reconnect handling, MTU negotiation, 3-port variant)
4. Or skip ESP32 entirely and start a native HA integration — the protocol doc has everything you need

Every contributor gets credited here and in the protocol repo. Manufacturer support: we answer protocol questions in issues and escalate firmware questions to our engineers — see the open issues for current unknowns.

## License

MIT. Questions: support@mrocioa.com · Product demo: [mrocioa.com/s5pro-landing](https://mrocioa.com/s5pro-landing)
