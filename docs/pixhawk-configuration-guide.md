# Pixhawk Configuration Guide

Use Mission Planner to configure Pixhawk 2.4.8.

## 1) Connect Pixhawk
- Connect via USB
- Open Mission Planner
- Select COM port and connect

## 2) Set MAVLink telemetry parameters
Navigate to **Config/Tuning → Full Parameter Tree** and set:

| Parameter | Value |
|---|---:|
| SERIAL2_PROTOCOL | 2 |
| SERIAL2_BAUD | 57 |
| SR2_POSITION | 5 |
| SR2_EXTRA1 | 5 |
| SR2_EXTRA2 | 5 |
| SR2_EXTRA3 | 5 |
| SR2_EXT_STAT | 5 |

Click **Write Params**.

## 3) Reboot and verify
- Reboot Pixhawk.
- Reconnect Mission Planner.
- Verify telemetry updates (GPS position and status messages).

## 4) Validation checklist
- [ ] Pixhawk receives MAVLink on TELEM2
- [ ] GPS fix is available
- [ ] Mission Planner HUD updates continuously
