# ECO-Chain: IoT + Blockchain Carbon Tracking

A system design for automated carbon emission tracking and ESG reporting. IoT sensors monitor Scope 1, 2 and 3 emissions in real time. A permissioned blockchain makes the records tamper-proof for ESG reports and carbon credit verification.

Internet of Things group project (concept and architecture design). 

The early target is mid-sized manufacturers in Malaysia.

## Architecture
![Architecture](architecture.png)

| Layer | Components |
|---|---|
| Edge devices | CO/CO₂ gas sensors, fuel-flow meters, smart energy meters, RFID and GPS trackers |
| Connectivity | Wi-Fi (WPA2-Enterprise), LTE / NB-IoT (private APN), MQTT, HTTPS |
| Edge computing | ESP32 / Arduino nodes, Raspberry Pi 4 gateway |
| Storage | AWS IoT Core, encrypted S3 backups |
| Data abstraction | AWS Timestream / DynamoDB, a CO₂e conversion engine and Scope 1/2/3 classification |
| Application | Emission dashboard, ESG / carbon-credit report API |
| Processes | ESG compliance, carbon credit validation, blockchain audit, auditor portal |

## Business Model
![Business Model Canvas](business_model_canvas.png)

- **Value:** automated Scope 1–3 tracking, tamper-proof ESG reporting, and readiness for carbon credits.
- **Revenue:** a one-time setup fee, an annual SaaS subscription, an optional blockchain module, and consulting.
