# Industrial Motor Monitor

ESP32 prototype for monitoring and protecting three-phase pump motors. Built at Jahan Pump Co. for their three-phase pump products, as an extra protection layer alongside the existing DOL starter (Hyundai HGC 25 contactor and manual motor starter).

It measures current and voltage on all three phases, checks them against protection limits, and opens a relay in the contactor-coil control circuit on a fault. Trip cause goes to an OLED and the serial log. Reset is manual.

This is a prototype, not a certified protection device. See [Scope](#scope) for what the public records cover.

![Prototype boards](hardware/photos/01-components-boards.jpg)

## Hardware

| Component | Role |
|---|---|
| ESP32-WROOM-32 | Controller |
| 3 × SCT-013 100 A / 50 mA CT, 33 Ω burden, 2 × 10 kΩ bias divider | Phase current |
| ADS1115 16-bit ADC (AIN0-2) | Current channels |
| 3 × ZMPT101B on ESP32 ADC (GPIO35, 32, 33) | Phase voltage |
| SSD1306 0.96" OLED, I²C | Status and trip cause |
| Opto-isolated 5 V relay (GPIO25) | Contactor-coil control circuit |
| Reset button (GPIO26), red/yellow/green LEDs (GPIO27, 14, 12) | Operator interface |
| ATX 5 V rail, 1 A fuse | Power |

Current goes through the ADS1115 because it needs the better resolution and the ADS1115 has four inputs. Voltage uses the ESP32 ADC with software filtering. Pin map, sensing chains and BOM: [`docs/hardware.md`](docs/hardware.md).

![Monitor circuit](docs/schematics/monitor-circuit.svg)

Both schematics are drawn for this project, not company documents. Assumptions still to confirm against the build are marked `[A]`. [`panel-illustration.svg`](docs/schematics/panel-illustration.svg) shows a typical DOL panel with the monitor's connection points.

## Firmware

[`firmware/main.prototype/main.prototype.ino`](firmware/main.prototype/main.prototype.ino), Arduino core 3.x.

| Check | Rule |
|---|---|
| Overcurrent | Any phase above 150 % of `PUMP_FLA` for 500 ms (committed `PUMP_FLA` = 10 A, so 15 A) |
| Under/overvoltage | Any phase outside 150-280 V |
| Phase loss | A phase below 80 V while another is present |
| Imbalance | A phase current more than 25 % from the average, motor running |
| Startup window | 5 s after a detected start (> 0.5 A from off); inhibits overcurrent and imbalance only |

- RMS from sample variance with the DC bias removed, then a 3-pass median filter per channel.
- Relay held open until the OLED and ADC initialise, then an 8 s task watchdog is armed.
- Each trip latches, opens the relay, and logs cause plus all six readings with a timestamp.
- Limits are compile-time constants. A different pump means editing `PUMP_FLA` and re-flashing.

An earlier version timed the startup window from boot, which did not follow the real motor start.

## Build

Brought up in stages, each verified before the next: 5 V power, OLED, relay, voltage sensors, current sensors.

| Problem | What was done |
|---|---|
| ATX supply shut down after one session | Found the required jumper pins and wired them permanently |
| Current channels read noise in the 52 A range | Bias divider wiring was wrong; second attempt missed the return wire; third fixed it (bias now 1.56 V) |
| One faulty ESP32-side pin | Repaired by soldering |
| Welder EMI corrupted readings | About five days troubleshooting; shorter wiring and distance helped, but the welder test was abandoned |

![Wiring errors marked](hardware/photos/01-wiring-error.jpg)

Full write-up: [`docs/challenges/build-challenges-and-lessons.md`](docs/challenges/build-challenges-and-lessons.md). All 23 build photos with captions: [`hardware/photos/`](hardware/photos/).

## Test results

Retest on 27 October 2026 with the committed sketch on a BMSY 230 DG bandsaw (1.3 kW, 400 V nameplate). Values read from the OLED.

| State | L1 | L2 | L3 (A) |
|---|---:|---:|---:|
| CT unplugged | 0 | 0 | 0 |
| CT around nothing | 0.1 | 0.1 | 0.1 |
| Saw plugged in, switched off | 1.5 | 1.5 | 1.6 |
| Running, not cutting | 3.6 | 3.5 | 3.6 |
| Cutting wood | 7.1 | 7.1 | 7.1 |

A clamp meter was read only in the switched-off state, where it showed 0 A. The 1.5 A reading there is a measurement effect with an unresolved cause.

An earlier firmware build (different calibration) agreed with a clamp meter at about 3.5 A running and 7.5 A cutting, and with a multimeter at 235 V. Details and test scope: [`docs/assembly-notes.md`](docs/assembly-notes.md).

![Tripped state](hardware/photos/03-status-test-tripped.jpg)

## Known issues

| Issue | Effect |
|---|---|
| Phantom ~1.5 A with the load switched off | Motor-off resets below 0.15 A, so the startup window may not reopen on the next start |
| `VOLTAGE_SCALE` not calibrated for the committed sketch | Voltage thresholds are not trustworthy yet |
| Trip latch held in RAM | Power cycle or watchdog reboot re-arms the relay |
| Reset re-arms without checking the fault cleared | A persistent fault re-trips on the next pass |
| No confirmation time on voltage and imbalance trips | Only the 3-pass median filters short disturbances |
| 150 % FLA limit has no documented basis | Needs a stated rationale before any use |
| Events go to serial only | No fault history without a connected host |

Not yet measured: calibration across the operating range, controlled trip tests, end-to-end trip time, behaviour on loss of controller power.

## Scope

Jahan Pump Co. approved publishing the prototype hardware, wiring illustrations, photos, firmware and engineering documents here. Their commercial design and panel drawings are excluded, and public test material is limited to the initial bench tests above. Work on the pumps themselves is not covered by these records. No conclusion about unpublished testing should be drawn from their absence here.

## Safety

- Interrupts the contactor-coil control circuit only, never the main power path.
- Does not replace the starter's thermal overload.
- Isolate and lock out before working on mains wiring. Never open-circuit a CT secondary on a live conductor.

More in [`docs/safety.md`](docs/safety.md).

## Documents

| File | Content |
|---|---|
| [`requirements-specification.pdf`](docs/requirements-specification.pdf) | Requirements, per-requirement status, risk register |
| [`docs/Pump_Protection_*.pdf`](docs/) | Early planning and progress reports. Values in them (32 A, 180-250 V, 4 s) predate the current firmware |

## License

MIT, see [`LICENSE`](LICENSE).
