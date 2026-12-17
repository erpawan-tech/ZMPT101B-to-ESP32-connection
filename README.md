# ZMPT101B to ESP32: ADC Input Protection

A protection and filter circuit between a **ZMPT101B** AC voltage sensor module and an **ESP32 ADC pin**, simulated in **LTspice**. The ESP32's ADC pins must stay between 0 and 3.3 V; this keeps them there even if the sensor output swings too far.

![LTspice](https://img.shields.io/badge/LTspice-1F4E79?style=flat)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)

![Schematic and simulation](image.png)

## Circuit

| Part | Value | Role |
| --- | --- | --- |
| R1 | 1 kΩ | Limits current into the clamp diodes and the ADC pin |
| D1 | BAT54 Schottky, to 3.3 V | Clamps the ADC node if the input rises above 3.3 V |
| D2 | BAT54 Schottky, to GND | Clamps the ADC node if the input goes below 0 V |
| C1 | 100 nF | Filters high-frequency noise; with R1 the corner is about 1.6 kHz, well above 50 Hz |

Schottky diodes are used because their low forward voltage starts clamping before the ESP32's own internal protection diodes conduct.

## Simulation

- **Source:** `SINE(2.5 0.5 50)`, a 50 Hz sine around 2.5 V, standing in for the ZMPT101B output (the module biases its output to mid-supply).
- **Run:** `.tran 100m`.
- **Result:** `V(adc)` is a clean 2.0–3.0 V sine, inside the ADC range, so the clamps stay idle in normal operation and only act on faults.

## Notes

- The ESP32 ADC is not linear near 0 V and 3.3 V; keep the normal signal in the middle, as here.
- Used with the [3-phase energy monitor dashboard](https://github.com/erpawan-tech/energy-monitor-dashboardv4).

## License

[MIT](LICENSE) (c) 2026 Pawan Singh.
