# Firmware implementation review

## Acquisition
The main loop calls HAL_ADC_Start, polls for completion with a 5 ms timeout, reads the ADC count and stops the ADC. The count is displayed as a floating-point number, not converted into calibrated physical units. ADC1 selects channel 10; continuous conversion and DMA are disabled.

## Display
The SSD1331 driver provides OLED initialization, screen clearing and string rendering. SPI2 is configured as an 8-bit master. GPIO signals provide display reset, data/command and chip selection.

## Motor outputs
Stepper control generates 2,000 GPIO pulses with nominal 1 ms high and 1 ms low delays, followed by a pause and disable. DC motors are driven sequentially for 5 seconds each through TIM1 channels 1 and 2, with direction GPIO. Both PWM channels use compare 500 and period 1000 (approximately 50% duty). This is open-loop sequencing; the ADC reading does not govern motor speed or position.

## Reliability observations
- The main loop contains blocking delays and does not implement fixed-rate acquisition.
- The error handler disables interrupts and enters an infinite loop; it does not explicitly establish a safe actuator state.
- ADC calibration code is commented out. The code does not show a calibrated sensor conversion.
- No external ADS1115/I2C communication or tremor detection algorithm is present in this archive.

## Potential future improvements (not implemented)
- Replace blocking delays with a timer-driven state machine.
- Use fixed-rate timer-triggered ADC acquisition and DMA if appropriate.
- Document safe output states and fault recovery before actuator tests.
- Add calibrated signal conversion, timestamped samples and offline analysis only after defining the sensor and intended use.
- Add actual build and bench-test evidence.

These observations are static source review, not independently measured runtime behavior.
