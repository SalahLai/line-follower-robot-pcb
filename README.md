# Line Following Robot

PID-based line-following robot with an analog IR sensor array, built around an ESP32-S3.

## Overview

The core focus of this project is the control system: reading raw ADC values from an 8-channel analog IR array and turning them into fast, responsive motor output via a PID loop.

## Hardware

- **MCU:** ESP32-S3-DevKitC-1-N32R16V
- **Motor drivers:** 2× DRV8833 (custom KiCad symbol)
- **Motors:** 3 total — 2× N20 (driver 1, both channels) + 1 motor (driver 2, channel A)
- **Line sensor:** QTR-8A style analog IR array (8 sensors), AliExpress clone
- **Power:** single-cell 3.7V Li-ion battery
  - Drives DRV8833 `VM` directly (within 10.8V abs max)
  - Feeds ESP32 through a buck/boost regulator (raw battery voltage is unsafe to feed directly into `3V3` or `5V` — see Power Notes below)

## Power Notes

A single Li-ion cell swings ~3.0–4.2V across its discharge curve. Feeding it straight into the ESP32-S3's `3V3` pin risks exceeding the chip's ~3.6V absolute max when freshly charged. A buck-boost regulator (e.g. TPS63000/AP62200-based) sits between the battery and the ESP32's `3V3` or `5V` pin to keep the rail in spec across the full charge range.

## Pin Assignments

| Signal | ESP32-S3 GPIO |
|---|---|
| DRV1 IN1 / IN2 (N20 #1) | GPIO35 / GPIO36 |
| DRV1 IN3 / IN4 (N20 #2) | GPIO37 / GPIO38 |
| DRV2 IN1 / IN2 (Motor #3) | GPIO39 / GPIO40 |
| Both DRV `nSLEEP` (tied) | GPIO45 |
| QTR sensors 1–8 | GPIO1–GPIO8 (ADC1 only) |

## Status

- [x] Schematic wiring defined (motor drivers, sensor array, power tree)
- [ ] Power regulator selection finalized
- [ ] PCB layout
- [ ] PID tuning

## Repo Structure

```
/schematic     KiCad schematic + symbols
/pcb           KiCad PCB files (once laid out)
/firmware      ESP32-S3 control code (PID loop, sensor reading)
```
