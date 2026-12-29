# OpenCardin

An experimental ESPHome gateway for local control and closed-position feedback in Home Assistant. The reference installation uses a **Cardin SLX324 sliding gate operator** with a **24 V DC motor**.

**0.2.0-bench · Bench testing only · [MIT](LICENSE)**

This is not a validated installation guide. Do not deploy on an unattended gate. Read the [validation checklist](docs/validation.md) and [hardware notes](hardware/README.md) before considering any physical test.

## Reference installation

| Item | Recorded value | Evidence and limits |
| --- | --- | --- |
| Gate operator | Cardin SLX324 · 24 V DC motor | Reported by the installer. Exact control PCB revision and wiring are not verified. |
| Gateway | Waveshare ESP32-S3-ETH-8DI-8RO | Baseline YAML uses Wi-Fi, not Ethernet. |
| Device Builder | ESPHome 2026.12.2 | Installed builder shown on 2026-12-29; not a minimum or a tested build requirement. |
| Installed firmware toolchain | Not recorded | Check the device's ESPHome Version diagnostic. |
| Project version | 0.2.0-bench | OpenCardin version, independent of the ESPHome version. |

## What the gateway does

The firmware exposes three momentary commands (open, close, functional stop), eight filtered inputs, and diagnostics. The eight relay outputs remain internal. Open and close use a software interlock. A priority stop cancels the command script and requests a separate pulse. These features are not physical safety devices.

**DI3 ON confirms closure on the reference installation.** DI3 OFF means closure is not confirmed, not that the gate is fully open. No direction, position percentage or pedestrian state is inferred. Home Assistant integration and closed-state feedback have been observed. Motor commands and fault handling still require supervised validation.

## Files

- [Firmware](firmware/opencardin-gateway.yaml) and [example secret names](firmware/secrets.example.yaml).
- [Hardware and logical I/O](hardware/README.md) — not terminal wiring instructions.
- [Home Assistant example](home-assistant/README.md) — confirm entity IDs before use.
- [Safety and validation](docs/validation.md), [security](docs/security.md), [roadmap](docs/roadmap.md) and [changelog](CHANGELOG.md).

Keep a local copy of the secrets example as `firmware/secrets.yaml` and replace its placeholders privately. Do not publish credentials or built firmware. This archive has not been compiled, uploaded or tested on hardware as part of this documentation update.

## License

OpenCardin's original configuration and documentation are provided under the [MIT License](LICENSE). Third-party software and manufacturer documentation remain under their respective licenses.

Independent project; not an official product of Cardin, Waveshare, ESPHome or Home Assistant.
