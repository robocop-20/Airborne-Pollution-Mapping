# Troubleshooting Guide

## SEN55 not detected on I2C
- Check SDA/SCL wiring and shared ground.
- Ensure I2C is enabled (`raspi-config`).
- Run `i2cdetect -y 1`.

## No data in Mission Planner
- Verify Raspberry Pi telemetry script is running.
- Confirm Pixhawk SERIAL2 and SR2_* parameters.
- Confirm baud rate alignment across Pi/Pixhawk/radio.

## GPS fields empty
- Ensure Pixhawk has GPS lock before takeoff.
- Check antenna placement and sky visibility.

## Intermittent telemetry
- Inspect telemetry radio quality and antenna orientation.
- Reduce radio interference from power wiring.
- Check drone power stability under load.

## TLOG exists but CSV missing expected fields
- Validate custom message parsing workflow.
- Confirm exported columns map to environmental payload keys.
