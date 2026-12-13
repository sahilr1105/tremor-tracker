# Verified MCU configuration

Source: recovered Embed_project.ioc and Core/Src/main.c. These are firmware pin labels, not physical wiring instructions.

| Interface | Configured pins |
|---|---|
| ADC input 1 | PC0 (ADC1 channel 10, selected in main.c) |
| Additional analog pin labels | PC1, PC2 (not sampled by main.c) |
| OLED | PC3 MOSI, PC7 SCK, PB0 reset, PB1 DC, PB2 CS |
| Stepper | PA1 STEP, PC6 DIR, PC8 RESET, PC9 ENABLE |
| DC motor 1 | PA8 TIM1_CH1 PWM, PB12/PB13 direction |
| DC motor 2 | PA9 TIM1_CH2 PWM, PB14/PB15 direction |

The exact sensor, board assembly, motor driver wiring, supply voltage, current ratings and mechanical configuration require the original schematic or hardware inspection. Do not infer these from pin labels alone.
