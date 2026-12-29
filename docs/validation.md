# Validation and safety checklist

This is a bench-only experimental firmware, not a safety-certified control system.

## Reference environment

- Cardin SLX324 sliding gate operator (24 V DC motor); control PCB revision pending.
- ESPHome Device Builder 2026.12.2 observed on 2026-12-29. No claim is made that this version compiled the running firmware.
- To identify the running build without flashing or moving the gate, inspect the gateway's **ESPHome Version** diagnostic in Home Assistant. It is separate from **OpenCardin Version**. See [ESPHome version sensor](https://esphome.io/components/text_sensor/version/).
- Record the actual build version before pinning dependencies. This documentation revision does not change the firmware.

## Already observed
- ESPHome integration is available in Home Assistant.
- DI3 ON corresponds to confirmed closed position on the author's installation.
- Home Assistant template cover and binary sensor render the closed state.
- Notification routing and passive monitoring are configured on the author's system.

## Before testing on a motorized gate
- Record the exact Cardin control PCB and gateway revisions, running firmware build version, wiring and applicable manufacturer documentation.
- Review firmware and build with the actual supported toolchain. This archive was not compiled.
- Validate on an isolated bench with no motor movement possible: startup/reset behavior, relay idle states, open/close pulses, stop priority and overlapping/repeated commands.
- Verify behavior on network/API loss, power loss/restoration and expander fault. A software interlock and restore_mode are not hardware safety guarantees.
- Verify secure OTA configuration without uploading to an unattended live gate.

## On-site tests by a competent person
- Verify safe contact and signal compatibility with the controller and all original protection systems.
- Observe each movement and confirm correct command direction, stop behavior and repeated commands.
- Verify closed-position sensor across operating conditions.
- Confirm safe response to power and network faults and operation of original local controls.
- Verify that any old Shelly controller has no remaining role before qualified physical removal.

Do not use the project as an emergency stop, safety device or replacement for manufacturer-provided anti-entrapment protections. Do not operate an unvalidated gate without local supervision.
