# Hardware Wiring Guide

## 1) SEN55 to Raspberry Pi 5 (I2C)

Use the Raspberry Pi 40-pin header:

| SEN55 Pin | Raspberry Pi 5 Pin | Notes |
|---|---|---|
| VCC | 5V (Pin 2 or 4) | Confirm SEN55 module supply range |
| GND | GND (Pin 6) | Common ground |
| SDA | GPIO2 / SDA1 (Pin 3) | I2C data |
| SCL | GPIO3 / SCL1 (Pin 5) | I2C clock |

## 2) Raspberry Pi to Pixhawk 2.4.8 (Telemetry/MAVLink)

Connect Raspberry Pi UART to Pixhawk TELEM2 (recommended):

| Raspberry Pi | Pixhawk TELEM2 | Notes |
|---|---|---|
| TXD (GPIO14, Pin 8) | RX | Cross TX→RX |
| RXD (GPIO15, Pin 10) | TX | Cross RX→TX |
| GND (Pin 6) | GND | Shared ground required |

> Use level-safe wiring and verify voltage compatibility.

## 3) Pixhawk to Ground Station

- Connect telemetry radio pair to Pixhawk telemetry port and ground station USB side.
- Keep GPS connected to Pixhawk so location is included in telemetry.

## 4) Power

- Power Raspberry Pi with a stable regulated supply.
- Ensure shared grounding between sensing and flight-controller telemetry links.

## Pre-Flight Wiring Checklist
- [ ] SEN55 detected on I2C bus (`i2cdetect -y 1`)
- [ ] UART enabled on Raspberry Pi
- [ ] Pixhawk TELEM port parameters configured
- [ ] Telemetry radio link verified
- [ ] GPS lock confirmed before flight
