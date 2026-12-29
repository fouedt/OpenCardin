# Hardware and logical mapping

## Reference installation

The reported gate operator is a **Cardin SLX324** sliding gate operator with a **24 V DC motor**. The operator model is not a control PCB revision. The motor rating is not a specification for the gateway supply or the controller signal terminals. The PCB revision and field wiring remain unverified.

Manual reference: [Cardin SLX324, ZVL538.00, 12 June 2013 (archived copy)](https://www.allotelecommande.com/wp-content/uploads/2020/12/NOTICE-SLX324.pdf). Check the applicable revision on site.

## Gateway

Board: Waveshare ESP32-S3-ETH-8DI-8RO. ESP32-S3, 16 MB flash, octal PSRAM; Arduino framework. The firmware uses I2C GPIO42 (SDA) and GPIO41 (SCL), relay expander address 0x20 and Wi-Fi. Ethernet is not configured.

| Input | GPIO | Status in this project |
|---|---:|---|
| DI1 | 4 | Unassigned |
| DI2 | 5 | Reserved |
| DI3 | 6 | Closed confirmation, ON = closed (observed) |
| DI4 | 7 | Intended open position, not validated |
| DI5 | 8 | Intended pedestrian position, not validated |
| DI6 | 9 | Unassigned |
| DI7 | 10 | Unassigned |
| DI8 | 11 | Unassigned |

Input polarity is inverted in the supplied firmware and inputs use 10 ms debounce.

| Logical relay | Expander index | Firmware role |
|---|---:|---|
| CH1 | 0 | Open |
| CH2 | 1 | Close |
| CH3 | 2 | Reserved pedestrian command |
| CH4 | 3 | Functional stop |
| CH5–CH8 | 4–7 | Reserved |

The logical assignment is **not a validated electrical wiring diagram**. Verify the exact control PCB revision, input/output electrical levels, contact semantics, isolation and all protective devices against manufacturer documentation and the actual installation. Functional stop is not emergency stop. Do not bypass the Cardin controller's physical safety chain. No mains or backup-battery work should be performed by an unqualified person.

Board reference: https://www.waveshare.com/wiki/ESP32-S3-ETH-8DI-8RO
