```mermaid
graph TD
    %% TIER 1: THE EDGE
    subgraph Tier1 [TIER 1: THE EDGE - On-Premises]
        direction LR
        P1[Pressure Sensor] --- PLC[Industrial Controller / PLC]
        F1[Flow Meter] --- PLC
        PLC --- V1[Emergency Shut-off Valve]
    end

    %% TIER 2: THE GATEWAY
    subgraph Tier2 [TIER 2: THE GATEWAY - The Hub]
        direction TB
        GW[IoT Gateway / Edge Server]
        Firewall1{Security Layer: Firewall/Data Diode}
    end

    %% TIER 3: THE CLOUD
    subgraph Tier3 [TIER 3: THE CLOUD - Analysis]
        direction TB
        DB[(Cloud Database)]
        Dashboard[Maintenance & Analytics Dashboard]
        Alerts[SMS/Email Alerts]
    end

    %% CONNECTIVITY
    PLC <-->|Local Protocol: Modbus/EtherNetIP| GW
    GW --> Firewall1
    Firewall1 -->|Encrypted Outbound: MQTT/HTTPS| DB
    DB --> Dashboard
    DB --> Alerts

    %% STYLING
    style Tier1 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Tier2 fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Tier3 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    ```

