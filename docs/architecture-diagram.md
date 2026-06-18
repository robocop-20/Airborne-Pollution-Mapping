# Architecture Diagram

```mermaid
flowchart LR
    A[SEN55 Sensor] -->|I2C| B[Raspberry Pi 5]
    B -->|pymavlink telemetry stream| C[Pixhawk 2.4.8]
    C -->|MAVLink over telemetry radio| D[Ground Station]
    D --> E[Mission Planner]
    E --> F[TLOG]
    E --> G[CSV Export]
```

## Notes
- Raspberry Pi acquires environmental metrics from SEN55.
- Pixhawk provides GPS context and forwards telemetry to Mission Planner.
- Mission Planner logs and exports data for analysis and mapping.
