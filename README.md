# Industrial Motor Monitor

**ESP32-Based Prototype for Three-Phase Pump Motor Monitoring and Protection**

An ESP32 engineering project focused primarily on monitoring and protective control for Jahan Pump Co.'s three-phase pump products. This repository contains the prototype, development material, and initial test subjects permitted for public release. The design uses an ESP32, current and voltage sensing modules, a display, and a relay interface to detect selected electrical faults and signal a protective trip.

The project is intended to demonstrate embedded systems, sensor acquisition, fault-detection logic, and integration concepts relevant to industrial pump protection. It is **not a certified motor-protection device** and must not be relied upon as the sole means of protecting equipment or people.

## Project Overview

Three-phase pump motors can be affected by abnormal current and voltage conditions. Monitoring these conditions can help identify potentially damaging operation and provide an additional layer of protection.

This project explores a prototype that:

- Monitors current on three phases using SCT-013 current transformers.
- Measures phase voltages using ZMPT101B voltage-sensing modules.
- Uses an ESP32 to process sensor readings and evaluate implemented protection conditions.
- Displays operating and trip status on an OLED screen.
- Provides LED status indication and a manual reset input.
- Uses a relay interface intended to interrupt the motor starter's contactor-coil control circuit when a configured fault is detected.

The prototype is designed to complement conventional motor-protection equipment, not replace it.

## Scope and Permission

The main application target was Jahan Pump Co.'s pump products. Company restrictions limit the publicly shared test material to the initial test subjects. The bandsaw and attempted welder tests documented here belong to that initial development work.

Permission was granted to publish the prototype hardware and assembly material, monitoring and control concepts, wiring illustrations, photographs, and engineering documentation included here. The company's commercial design and other proprietary material are excluded.

Implementation details and limitations below refer to the published prototype and committed firmware. The public records do not describe the full extent or results of work on Jahan Pump products. No conclusion about unpublished testing should be drawn from their absence here. This repository is a personal engineering portfolio and does not represent an official or certified Jahan Pump product.

## Published Prototype: Implementation Status

The table describes the committed firmware and the verification evidence available in this repository.

| Condition or feature | Status |
|---|---|
| Three-phase current measurement | Implemented in the prototype. Reference-based calibration is not documented in the public records |
| Phase-voltage measurement | Implemented in the prototype. A one-point comparison is reported for an earlier firmware build; see Known Issues |
| Overcurrent detection | Implemented in code. Limit is 150% of a per-pump full-load current set in the source |
| Under/overvoltage detection | Implemented in code; verification is not documented publicly. Levels depend on the uncalibrated scale |
| OLED operating and trip indications | Implemented, including the trip cause |
| LED status indication | Implemented |
| Manual reset input | Implemented |
| Relay output for the contactor-coil control circuit | Prototype interface implemented. The relay is enabled after display/ADC initialization, before sensor conditions are evaluated; watchdog setup is included |
| Phase-loss detection | Implemented in code; validation is not documented publicly |
| Phase-imbalance detection | Implemented in code; threshold not validated |
| Measured end-to-end fault trip time | No timing result is included in the public records |
| Certified protection performance | Not established by this repository |

Implementation status describes the published prototype, not a guarantee of correct operation under all electrical or environmental conditions. Thresholds, sensor calibration, measurement accuracy, and response time require appropriate verification before any operational use.

## Hardware

The prototype uses the following main components:

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Main controller |
| ADS1115 16-bit ADC | External analog-to-digital conversion for current-sensing channels |
| 3 × SCT-013 current transformers | Three-phase current measurement |
| 3 × ZMPT101B voltage-sensing modules | Phase-voltage sensing |
| 0.96-inch SSD1306 OLED, I²C | Status display |
| 5 V opto-isolated relay module | Control-interface output |
| Momentary push button | Manual reset input |
| Status LEDs | Visual indication |

The exact measurement accuracy and suitability of each module depend on its configuration, calibration, electrical isolation, and operating conditions. Component specifications alone do not establish the safety or accuracy of the complete system.

See [`docs/hardware.md`](docs/hardware.md) for additional hardware information and [`docs/assembly-notes.md`](docs/assembly-notes.md) for the available assembly documentation.

## Firmware and Response Time

The firmware acquires sensor readings, evaluates the implemented protection conditions, updates status indications, and manages the prototype's trip and reset behavior.

The startup window is **5 seconds**. It opens when the firmware detects a motor start (a phase current above 0.5 A after the motor was off) and inhibits the overcurrent and imbalance checks only. It is a startup behavior, not a measured fault-response time.

The overcurrent limit is 150% of `PUMP_FLA`, the pump's full-load current, which is set in the source for each pump (the committed value is 10 A, so 15 A). The voltage window is 150 V to 280 V, phase loss is a phase below 80 V while another is present, and imbalance is a phase current more than 25% from the average. Voltage and current values pass through a median over three passes. An overcurrent condition must persist for 500 ms. The voltage scale factor is still marked "calibrate later" in the code. A comparison at one point (235 V) is reported for an earlier firmware build, whose calibration differs from the committed sketch. That observation does not validate the committed sketch or its voltage thresholds.

On every trip, the cause is shown on the OLED and written to the serial port with a timestamp. The relay is held open while the display and ADC initialise. The code then configures an 8-second watchdog and enables the relay before the first sensor-evaluation pass. These initialization steps do not verify that the measured electrical conditions are acceptable.

Current acquisition, voltage acquisition, filtering, and the overcurrent confirmation timer all contribute to response time. The 500 ms overcurrent timer is not an end-to-end trip-time measurement. No measured trip-time result is included in the public records.

Manual reset clears the trip and enables the relay without checking that the fault has cleared first; a continuing fault is evaluated again on the next processing pass. A power cycle or watchdog reboot also clears the RAM-held trip latch.

## Requirements Specification

The requirements specification documents the intended requirements and scope of the prototype.

- [Requirements Specification (PDF)](docs/requirements-specification.pdf)

The document should be read alongside the implementation and safety notes. A requirement's presence in the specification does not, by itself, demonstrate that the current prototype satisfies it.

## Repository Structure

```text
industrial-motor-monitor/
├── README.md
├── LICENSE
├── docs/
│   ├── README.md
│   ├── hardware.md
│   ├── assembly-notes.md
│   ├── safety.md
│   ├── requirements-specification.pdf
│   ├── challenges/
│   ├── Pump_Protection_Assembly_Integration_Report.pdf
│   ├── Pump_Protection_Progress_Report.pdf
│   ├── Pump_Protection_Project_Status.pdf
│   ├── Pump_Protection_Shopping_List.pdf
│   └── schematics/
│       ├── monitor-circuit.svg
│       └── panel-illustration.svg
├── firmware/
│   └── main.prototype/
│       └── main.prototype.ino
└── hardware/
    └── photos/
        └── README.md
```

The repository includes firmware, hardware documentation, photographs, schematics and illustrations, a requirements specification, and early project reports. The bill of materials is in [`docs/hardware.md`](docs/hardware.md).

## Schematics

![Monitor circuit](docs/schematics/monitor-circuit.svg)

`docs/schematics/monitor-circuit.svg` is the schematic source and is shown above. Both schematics in this repository are illustrations drawn for the project, not company documents. Assumptions that still need confirming against the build are marked `[A]` in the drawing. `panel-illustration.svg` shows a typical DOL starter panel with the monitor's connection points.

## Known Issues and Limitations

Based on the committed firmware, `firmware/main.prototype/main.prototype.ino`.

| Issue | Effect |
|---|---|
| The only reported voltage comparison (235 V against a multimeter) used an earlier firmware build | It does not establish the accuracy or thresholds of the committed sketch |
| The trip latch is held in RAM | A power cycle or watchdog reboot clears it and re-arms the relay |
| Manual reset enables the relay without first checking whether the fault has cleared | A persistent fault is evaluated again on the next processing pass |
| Limits are compile-time constants, including the pump's full-load current | A different pump needs the constant changed and the board re-flashed |
| Voltage and imbalance trips have no explicit confirmation time | Only the median over three passes filters short disturbances |
| Events go to the serial port only | Faults cannot be reviewed without a connected host |
| With a saw plugged in but switched off, the monitor reads about 1.5 A per phase while a clamp meter reads 0 A | A measurement effect of unknown cause. Motor-off detection resets only below 0.15 A, so the startup window may not reopen on a later start |
| The watchdog call is written for ESP32 Arduino core 2.x | A build on core 3.x may not compile |
| The 150 % limit has no documented basis | The limit needs a stated rationale before any use |

Limits of the public evidence:

- The records do not establish current and voltage measurement accuracy across the operating range.
- Experimental validation of all protection thresholds is not included.
- No measured end-to-end fault detection and trip response time is included.
- This repository provides no certification of the published firmware or hardware as a motor-protection system.

This repository documents the publicly shareable prototype and its development records. It does not establish certified protective performance or suitability for deployment in an industrial installation.

## Testing

The publicly shareable observations are recorded in [`docs/assembly-notes.md`](docs/assembly-notes.md):

- **27 October 2026 retest:** OLED current readings in six states using a BMSY 230 DG bandsaw and the committed sketch. A clamp meter was read only with the saw plugged in and switched off.
- **Earlier firmware build:** Reported current comparisons with a clamp meter and a voltage comparison at one point with a multimeter. Its calibration differs from the committed sketch.
- **Welder test:** Abandoned because of excessive noise.

With the saw plugged in but switched off, the monitor read about 1.5 A per phase while the clamp meter read 0 A. The cause of this discrepancy remains unresolved in the published prototype. There are no recorded reference-current comparisons for the other five retest states.

No controlled trip test, trip-time measurement, or fail-safe test is included in the public test records. A photograph showing a tripped display is a build record, not a documented verification of the protection behavior.

Jahan Pump products were the main project target, but company restrictions limit the test subjects shared here to the initial development tests. These records do not establish performance on a Jahan Pump installation or describe unpublished company work.

## Safety notes

- This system is an additional protection layer. It does not replace the existing motor starter's protection or thermal overload.
- The relay must only interrupt the contactor-coil control circuit, never the main power path.
- Isolate and verify dead before working on mains wiring, and use lock-out / tag-out.
- Never leave a CT secondary open while clamped on a live conductor.
- Do not connect the prototype to a live panel without approval from the equipment owner and review by qualified personnel.
- This is a prototype, not a certified protection device.

See also [`docs/safety.md`](docs/safety.md).

## License

MIT, see [`LICENSE`](LICENSE).
