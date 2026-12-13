# Proposed validation plan

All tests below are proposed and have not been rerun. Record environment, setup, observations and results. Verify the hardware and electrical limits before any motor test.

| Test | Expected observation | Status |
|---|---|---|
| Build in STM32CubeIDE | Firmware builds with original dependencies | Not run |
| ADC acquisition | Known safe analog input yields expected raw 12-bit count | Not run |
| OLED startup and display | Startup message and ADC reading are visible | Not run |
| Stepper output | 2,000 pulses per sequence verified with motor disconnected | Not run |
| PWM outputs | TIM1 channels operate sequentially with configured compare value | Not run |
| Fault handling | ADC timeout path is documented and safe output state reviewed | Not run |
| Cycle timing | Blocking delays and actual elapsed duration are measured | Not run |

This is an educational prototype validation plan, not clinical validation.
