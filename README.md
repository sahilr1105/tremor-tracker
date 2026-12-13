# Tremor Tracker — Real-Time Embedded Monitoring Prototype

**Author:** Sahil Ramteke  
**Status:** Existing project; documentation starter. Original firmware and hardware evidence have not yet been added to this repository.

## Overview
Tremor Tracker is an embedded monitoring prototype designed to acquire and process signals in real time. The project used an STM32 microcontroller and an ADS1115 analog-to-digital converter communicating over I2C. Its design focused on timely processing, fault tolerance and accurate telemetry reporting.

This is an engineering prototype, not a validated medical device or a diagnostic tool for clinical use.

## Confirmed technology
| Component | Role |
|---|---|
| STM32 | Embedded processing |
| ADS1115 | Analog-to-digital conversion |
| I2C | Communication between ADC and microcontroller |
| Real-time processing | Timely handling of acquired data |

## Conceptual architecture
The following is a high-level representation based on the existing project description, not a verified wiring diagram.

```mermaid
flowchart LR
    A[Analog signal input] --> B[ADS1115 ADC]
    B -->|I2C| C[STM32]
    C --> D[Real-time processing]
    D --> E[Telemetry output]
```

## Engineering focus
- Embedded hardware/software integration and I2C communication.
- Real-time signal handling and telemetry reliability.
- Latency and fault-tolerance considerations.

## Repository layout
- `firmware/` — add original source and project configuration.
- `hardware/` — add verified schematic, parts list and pin assignments.
- `docs/` — documentation and test plan.
- `media/` — add original prototype photos and demo footage.

## Reproduce the project
Build and flashing instructions will be added after the original source is recovered. The exact STM32 model, signal source, ADC settings, toolchain and output interface have not yet been verified. Do not use the conceptual diagram as a wiring guide.

## Validation
See [test plan](docs/test-plan.md) for proposed checks. No benchmark, clinical accuracy, latency or test-pass claim is made in this repository starter.

## Attribution
Confirm contributor roles and rights to publish coursework, firmware and images before making this repository public.
