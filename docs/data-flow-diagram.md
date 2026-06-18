# Data Flow Diagram

```mermaid
sequenceDiagram
    participant S as SEN55
    participant R as Raspberry Pi 5
    participant P as Pixhawk 2.4.8
    participant T as Telemetry Link
    participant M as Mission Planner
    participant L as Log Storage

    S->>R: PM1/PM2.5/PM4/PM10, Temp, RH, VOC, NOx
    R->>R: Timestamp + package payload
    R->>P: MAVLink message payload
    P->>P: Attach GPS (lat/lon/alt)
    P->>T: Stream telemetry
    T->>M: Live airborne AQI + location
    M->>L: Save TLOG
    M->>L: Export CSV
```
