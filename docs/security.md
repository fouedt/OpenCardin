# Security

- Use unique secrets per device, including a strong API encryption key and unique fallback AP password.
- Keep secrets.yaml, generated firmware binaries, logs and network identifiers out of the repository.
- Review the working device's reported ESPHome version: encrypted OTA features are version-specific. Do not assume compatibility with an arbitrary release.
- Never expose the ESPHome API or OTA interface directly to the public internet.
- A public issue should include only sanitized logs and data.
- A private repository does not replace secret management.

References:
- https://esphome.io/guides/yaml/
- https://esphome.io/components/ota/esphome/
- https://esphome.io/components/switch/gpio/
