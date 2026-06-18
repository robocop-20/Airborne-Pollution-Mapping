# Raspberry Pi Setup Guide

## 1) Base OS and updates
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3-pip python3-venv i2c-tools
```

## 2) Enable interfaces
Run:
```bash
sudo raspi-config
```
Enable:
- I2C
- Serial port hardware
- Disable serial login shell

Reboot:
```bash
sudo reboot
```

## 3) Project setup
```bash
git clone <your-repo-url>
cd Airborne-Pollution-Mapping
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 4) Sensor communication check
```bash
i2cdetect -y 1
```
Confirm SEN55 appears on the bus.

## 5) MAVLink script run template
```bash
python3 code/main.py
```

If your script name differs, use the equivalent telemetry sender file in `code/`.
