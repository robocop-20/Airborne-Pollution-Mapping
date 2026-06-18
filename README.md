# Argus-Airborne-AQI

Real-time airborne air quality monitoring using SEN55, Raspberry Pi, Pixhawk, MAVLink, and Mission Planner.

## Project Overview
Argus-Airborne-AQI is an open-source drone environmental sensing platform. A **Sensirion SEN55** connected to a **Raspberry Pi 5** captures particulate and gas metrics, then forwards sensor payloads through **MAVLink** to **Pixhawk 2.4.8** for transmission to a ground station running **Mission Planner**.

The system is designed for:
- Research and environmental surveys
- Pollution hotspot mapping
- Hackathons and engineering portfolios
- GPS-tagged flight data collection and export

## Objective
Build a drone-mounted monitoring platform that measures and transmits air quality + location telemetry in real time for logging, analysis, and pollution mapping.

## Hardware
- Raspberry Pi 5
- Pixhawk 2.4.8
- Sensirion SEN55
- GPS (via Pixhawk)
- Telemetry radio
- Drone platform (airframe + power distribution)

## Sensor Data Collected
- PM1.0
- PM2.5
- PM4.0
- PM10
- Temperature
- Humidity
- VOC Index
- NOx Index
- Latitude
- Longitude
- Altitude
- Timestamp

## Architecture
`SEN55 → Raspberry Pi → MAVLink → Pixhawk → Telemetry → Mission Planner → TLOG/CSV`

See detailed docs:
- [Architecture diagram](docs/architecture-diagram.md)
- [Data flow diagram](docs/data-flow-diagram.md)

## Software Stack
- Python
- `pymavlink`
- Sensirion I2C Python driver (`sensirion-i2c-sen5x`)
- ArduPilot (on Pixhawk)
- Mission Planner (ground station)

## Repository Structure
```text
README.md
requirements.txt
code/
docs/
images/
sample_data/
```

## Quick Start
1. Build hardware according to the [Hardware Wiring Guide](docs/hardware-wiring-guide.md).
2. Configure Raspberry Pi with the [Raspberry Pi Setup Guide](docs/raspberry-pi-setup-guide.md).
3. Configure Pixhawk MAVLink stream using the [Pixhawk Configuration Guide](docs/pixhawk-configuration-guide.md).
4. Configure ground station with the [Mission Planner Setup Guide](docs/mission-planner-setup-guide.md).
5. Run telemetry script from `code/` and verify values in Mission Planner.

## Features
- Real-time airborne AQI monitoring
- MAVLink telemetry integration
- Mission Planner compatibility
- GPS-tagged environmental data
- Flight log recording
- CSV export support
- Environmental survey capability

## Required Pixhawk Parameters
Set these in Mission Planner (**Config/Tuning → Full Parameter Tree**):

| Parameter | Value |
|---|---:|
| `SERIAL2_PROTOCOL` | `2` |
| `SERIAL2_BAUD` | `57` |
| `SR2_POSITION` | `5` |
| `SR2_EXTRA1` | `5` |
| `SR2_EXTRA2` | `5` |
| `SR2_EXTRA3` | `5` |
| `SR2_EXT_STAT` | `5` |

## Documentation Index
1. Complete README (this file)
2. [Hardware wiring guide](docs/hardware-wiring-guide.md)
3. [Raspberry Pi setup guide](docs/raspberry-pi-setup-guide.md)
4. [Pixhawk configuration guide](docs/pixhawk-configuration-guide.md)
5. [Mission Planner setup guide](docs/mission-planner-setup-guide.md)
6. [Architecture diagram](docs/architecture-diagram.md)
7. [Data flow diagram](docs/data-flow-diagram.md)
8. [Example output](docs/example-output.md)
9. [Troubleshooting guide](docs/troubleshooting-guide.md)
10. [Future roadmap](docs/future-roadmap.md)

## Example Output
See:
- [Example output reference](docs/example-output.md)
- [Sample CSV log](sample_data/example_flight_log.csv)

## Troubleshooting
See [Troubleshooting Guide](docs/troubleshooting-guide.md).

## Future Roadmap
See [Future Roadmap](docs/future-roadmap.md).
