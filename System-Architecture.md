SafeWing – System Architecture

1. System Overview

SafeWing uses sensors, a microcontroller and a Wi-Fi module to monitor and improve the shelter environment.

2. Block Diagram

flowchart TD
    A[Solar Panel] --> B[Charge Controller]
    B --> C[Battery]
    C --> D[Power Supply]
    D --> E[Arduino Uno]

    F[Temperature and Humidity Sensor] --> E
    G[Air Quality Sensor] --> E

    E --> H[Relay Module]
    H --> I[Ventilation Fan]

    E --> J[LCD Display]
    E <--> K[ESP8266 Wi-Fi]
    K <--> L[Mobile Dashboard]

    M[Air Filter] --> I
    N[Manual Switch] --> I

3. Main System Functions

- Sensors collect environmental information.
- Arduino processes the sensor readings.
- The relay controls the ventilation fan.
- The LCD displays environmental readings.
- ESP8266 provides Wi-Fi connectivity.
- The mobile dashboard displays sensor information.
- Solar energy is planned to power the system.

4. Project Status

This architecture represents the proposed system. Hardware connections and software implementation are yet to be completed.
