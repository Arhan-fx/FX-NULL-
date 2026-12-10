# FX-NULL (AI DISCLOSURE: 25% AI used)

### A custom multifunctional wireless hardware experimentation platform.

**FX-NULL** is an independent hardware development project focused on building a portable, multifunctional electronics and wireless experimentation device. Inspired by the capabilities of existing open-source hardware tools, the project aims to bring multiple wireless interfaces, embedded computing, and hardware interaction capabilities into a single custom-designed device.

The project is being developed from the ground up, with an emphasis on custom electronics, PCB design, embedded firmware, hardware integration, and modular architecture.

> **Development status: Prototype 1 — Hardware development and PCB design**

**This project is under active development. The current schematic and hardware architecture have not yet received final engineering approval or hardware validation.**

---

## Project Vision

The objective of FX-NULL is to develop an original portable hardware platform combining several commonly separate electronics and wireless interfaces.

The current architecture is built around an ESP32-S3 as the primary microcontroller, with dedicated ICs handling different wireless and peripheral functions.

Key design objectives:

- Custom-designed electronics rather than relying entirely on ready-made modules.
- Integrated Wi-Fi and Bluetooth Low Energy.
- Multiple wireless communication interfaces.
- Portable, rechargeable battery-powered operation.
- Custom PCB and enclosure design.
- Firmware that brings the hardware subsystems together.
- Room for future improvements and additional capabilities.

## Hardware Architecture

The current component selection is centred around the following architecture.

| Subsystem | Selected component | Purpose |
|---|---|---|
| Main MCU | ESP32-S3-WROOM-1-N8R8 | Main processing, Wi-Fi, BLE and peripheral control |
| Sub-GHz transceiver | TI CC1101 | Sub-GHz wireless communication |
| NFC controller | ST25R3916B | 13.56 MHz NFC interface |
| LF RFID front-end | EM4095HMSO16A+ | 125 kHz RFID interface |
| Display | HS24S010B | 2.4-inch, 320 × 240 colour display with ST7789 controller |
| Battery charger | BQ25895RTWR | Single-cell Li-ion charging and power-path management |
| 3.3 V regulator | TPS63802DLAR | Buck-boost power conversion |
| 5 V regulator | TPS61022RWUT | Boost power conversion |
| Logic level translator | TXS0104EDR | Logic-level interfacing |
| Audio amplifier | MAX98357A | I²S digital audio amplification |
| Speaker | GSPK2308P-8R0.5W | Audio output |

Component selection and circuit implementation remain subject to datasheet verification.

## Intended Functional Capabilities

The planned platform includes:

- Wi-Fi and Bluetooth Low Energy through the ESP32-S3.
- Sub-GHz radio communication through the CC1101.
- 13.56 MHz NFC through the ST25R3916B.
- 125 kHz LF RFID through the EM4095.
- Infrared transmission and reception.
- iButton / 1-Wire interface.
- Colour display and physical navigation controls.
- Audio output through an I²S amplifier.
- MicroSD storage.
- Rechargeable battery operation.
- USB-C connectivity for charging and development.

These are architectural objectives, not a claim that all features are currently functional.

## Power Architecture

The intended power architecture uses a single-cell Li-ion/LiPo battery.

**Planned power flow:**

- USB-C provides the charging input.
- BQ25895 manages battery charging and system power.
- TPS63802 generates the regulated 3.3 V rail.
- TPS61022 generates the regulated 5 V rail.

The target battery specification is approximately 3.7 V nominal, 4.2 V maximum and 3000 mAh capacity.

Final power integrity, thermal behaviour and regulator performance must be verified during engineering review and hardware testing.

## Development Progress

### Prototype 1

| Development area | Current status |
|---|---|
| Project architecture | Initial architecture established |
| Component selection | Major components selected |
| Main schematic | First-pass schematic developed |
| Power management | Initial circuit implementation |
| ESP32-S3 integration | Initial implementation |
| Sub-GHz section | Initial implementation |
| NFC section | Initial implementation |
| LF RFID section | Initial implementation |
| Display and audio | Initial implementation |
| Remaining peripherals | Integration and verification pending |
| Schematic audit | Pending final review |
| GPIO allocation | Requires complete verification |
| PCB design | Early design and stack-up planning |
| PCB fabrication | Not yet completed |
| Hardware bring-up | Not yet started |
| Firmware integration | Pending hardware validation |

### Current Engineering Priorities

1. Complete the schematic audit against manufacturer datasheets and reference designs.
2. Verify all ESP32-S3 GPIO assignments and peripheral interfaces.
3. Resolve any missing or incorrect supporting circuitry.
4. Finalize the power architecture.
5. Verify RF matching networks and antenna requirements.
6. Verify component footprints and mechanical constraints.
7. Finalize the PCB layout and manufacturing stack-up.
8. Fabricate and validate Prototype 1.
9. Begin firmware integration and subsystem testing.

## PCB Design

The current PCB direction is a four-layer design.

The proposed arrangement is:

| Layer | Intended purpose |
|---|---|
| L1 | Components and primary signals |
| L2 | Ground reference plane |
| L3 | Power distribution and secondary routing |
| L4 | Secondary signal routing |

The final stack-up, impedance requirements, antenna placement and routing rules will be determined during PCB design and manufacturer review.

Special attention will be given to RF routing, grounding, switching regulator layouts, NFC antenna integration and ESP32-S3 antenna clearance.

## Design Decisions

Some architectural decisions have already been made for Prototype 1:

- ESP32-S3 remains the primary MCU.
- An additional MCU is not currently planned.
- The GPIO expansion header has been omitted from Prototype 1 to reduce complexity.
- A single-speaker mono audio configuration has been selected for the MAX98357A.
- The power architecture uses dedicated 3.3 V and 5 V conversion stages.
- Major wireless subsystems use dedicated transceiver or front-end ICs.

These decisions may be revised if engineering verification identifies a technical reason to do so.

## Documentation and Engineering Approach

FX-NULL follows a component-first engineering workflow.

Manufacturer datasheets, official reference designs and application notes are the primary technical references.

The project follows this development sequence:

**Architecture → Component Selection → Schematic Design → Schematic Audit → PCB Design → Fabrication → Hardware Validation → Firmware Integration**

No circuit should be considered approved simply because it has been drawn or connected in the schematic.

## Project Limitations

FX-NULL is currently an experimental hardware development project.

- The hardware has not yet been validated on a fabricated PCB.
- Wireless performance and practical operating ranges are not established.
- Antenna performance requires physical measurement and tuning.
- Power consumption and battery runtime are not yet measured.
- Firmware functionality remains subject to development and testing.

## Intended Use

FX-NULL is intended for electronics experimentation, embedded systems development, wireless protocol learning, and authorized hardware research.

Users are responsible for ensuring that their use of the hardware complies with applicable radio regulations, privacy requirements and local laws.

## Project Status

**Prototype 1 is still under development.**

The current priority is to achieve a technically sound hardware design rather than rushing toward fabrication or adding unnecessary features.

The long-term objective is to build a reliable, independently designed portable hardware platform through iterative engineering and testing.

---

*FX-NULL is an independent project. It is inspired by the broader field of multifunctional wireless hardware tools and is not affiliated with or endorsed by Flipper Devices.*
