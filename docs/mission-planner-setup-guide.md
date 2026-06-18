# Mission Planner Setup Guide

## 1) Install Mission Planner
Install latest Mission Planner on the ground station laptop.

## 2) Telemetry connection
- Connect telemetry radio dongle to USB.
- Select radio COM port in Mission Planner.
- Match baud rate to radio/Pixhawk setup.

## 3) Verify incoming data
After connecting:
- Confirm HUD and map update with GPS coordinates.
- Open MAVLink Inspector for message flow.
- Confirm custom/status messages from Raspberry Pi pipeline.

## 4) Logging and export
- Mission Planner stores telemetry as `.tlog`.
- Use Mission Planner tools to export logs into CSV for analysis.
- Correlate exported rows with environmental fields and GPS/time tags.

## 5) Ground test before flight
- Run with props removed.
- Confirm stable live values for PM, temp, humidity, VOC, NOx.
- Confirm timestamp progression and location fields.
