# Tremor Tracker — STM32 Embedded Signal Acquisition & Motor Control

**Project contributor:** Sahil Ramteke  
**Status:** Original STM32CubeIDE archive recovered and inspected; source package prepared for import. Build and hardware testing have not been independently repeated.

## Overview
This academic embedded-systems prototype integrates analog signal acquisition, an OLED display and electromechanical actuation on an STM32F411RET6. The recovered firmware demonstrates ADC polling, SPI display control, GPIO stepper control and two timer-based PWM outputs. The exact sensor, mechanical assembly and clinical purpose are not established by the recovered source alone. This is not a validated medical device.

## Verified technology
| Component | Implementation |
|---|---|
| MCU | STM32F411RET6, Cortex-M4 |
| Toolchain | STM32CubeIDE, STM32CubeMX .ioc configuration |
| Firmware | Embedded C, STM32 HAL/CMSIS, STM32Cube FW_F4 V1.27.1 |
| ADC | ADC1, 12-bit, software-triggered single conversion, channel 10 |
| Display | SSD1331 OLED via SPI2 |
| Actuators | One stepper output and two DC motor outputs |
| PWM | TIM1 channels 1 and 2 |
| Control | GPIO and sequential blocking delays |

## Functional architecture
This diagram reflects firmware interfaces rather than a verified physical wiring schematic.

```mermaid
flowchart TD
    A[Analog input PC0] --> B[ADC1 channel 10]
    B --> C[STM32F411RET6]
    C -->|SPI2| D[SSD1331 OLED]
    C -->|GPIO step direction enable| E[Stepper motor control]
    C -->|TIM1 CH1 and direction GPIO| F[DC motor 1]
    C -->|TIM1 CH2 and direction GPIO| G[DC motor 2]
```

## Firmware sequence
1. Initialize HAL, system clock, GPIO, ADC1, SPI2 and TIM1.
2. Initialize OLED and display startup message.
3. Start ADC, poll for conversion, retrieve raw value and display it.
4. Generate 2,000 step pulses using GPIO and blocking delays.
5. Start and stop each DC motor in sequence using TIM1 PWM and direction GPIO.
6. Repeat.

The motor sequence is predefined rather than feedback-controlled. No implemented frequency estimation, tremor classification, external ADS1115/I2C path, clinical accuracy or continuous high-rate telemetry is demonstrated by this version. An earlier resume description mentioned ADS1115; the recovered archive instead configures ADC1 and SPI2.

## Source layout
The cleaned archive preserves the original files under `firmware/project_embed/`:
- `Core/Inc/`, `Core/Src/`, `Core/Startup/`
- `Drivers/` (HAL, CMSIS and their license notices)
- `Embed_project.ioc`, `.project`, `.cproject`, `.mxproject`
- STM32F411RETX linker scripts

See [firmware import notes](firmware/README.md), [firmware analysis](docs/firmware-analysis.md), [hardware interface notes](hardware/README.md), and [test plan](docs/test-plan.md).

## Build and validation
After source import, open the existing project in STM32CubeIDE using **File > Import > General > Existing Projects into Workspace** and select `firmware/project_embed`. Use the matching STM32Cube F4 package if required. Build before flashing. Confirm wiring, electrical ratings and motor driver behavior against actual hardware; do not energize actuators on the basis of this documentation alone.

No new build, flash, hardware test or performance benchmark has been completed.

## Attribution
The archive includes STMicroelectronics copyright notices, HAL/CMSIS license files, Waveshare SSD1331 driver notices and bitmap/font assets. Preserve all notices and confirm redistribution rights, including group-project contributors and image assets, before public release. No blanket license is asserted for the combined project.
