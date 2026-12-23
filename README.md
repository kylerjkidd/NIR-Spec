# NIR-Spec: near-infrared spectrophotometer

A battery-powered instrument that lights a sample at five near-infrared wavelengths and measures the response with an InGaAs image sensor. Built for a senior design project; all of the electronics are my design.

<!-- PHOTO: a picture of the real, assembled hardware belongs here, above the render. -->
![The four NIR-Spec boards](images/boards.png)
<sub>Unpopulated board layouts, rendered from the Altium files in this repo.</sub>

## How it works

![Block diagram](images/block-diagram.png)

The sensor sits on its own board to keep it cool and away from stray light.

| Board | What it does |
|---|---|
| **Motherboard** (65 × 50 mm, 4 layers) | Power, battery charging, analog front end, ADC, STM32G031, USB-C |
| **Sensor board** (40 × 13 mm) | Hamamatsu G8160-03 with its local references |
| **Light board** (40 × 13 mm) | LEDs at 1050, 1200, 1300, 1550, and 1650 nm |
| **Analog board** (23 × 15 mm) | Standalone front end and ADC for testing the signal chain |

**Signal chain:** the sensor's video output is buffered (LT6221), AC-coupled, converted to differential (AD8137), and digitized by a 12-bit ADC (LTC1402).

**Power:** the analog 5 V rail is boosted to 6 V, then cleaned up by a low-noise linear regulator (ADP7142). The digital 3.3 V rail has its own buck converter.

**Sensor gain:** firmware can select high gain (0.5 pF) or high dynamic range (10 pF).

## Schematics (PDF)

- [Motherboard](NIR%20Spec/Motherboard/REV%2002/NIR-Spec-Motherboard-SCH_%2802%29.pdf)
- [Sensor board](NIR%20Spec/Sensor%20Board/REV%2002/NIR-Spec-Sensor-Board-SCH_%2802%29.pdf)
- [Light board](NIR%20Spec/Light%20Board/REV%2002/SWIR-LED-Board-SCH_%2802%29.pdf)
- [Analog board](NIR%20Spec/Analog%20Board/REV%2001/NIR-Spec-Analog-SCH_%2801%29.pdf)

The Altium source is in the same folders.
