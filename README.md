# Arduino Digital Weighing Scale (4x 50 kg Load Cells + HX711 + I2C LCD)

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Platform: Arduino](https://img.shields.io/badge/Platform-Arduino%20Nano%20%2F%20Uno-00979D.svg)
![Language: C++](https://img.shields.io/badge/Language-C%2B%2B-orange.svg)

A high-capacity (up to **200 kg**) standalone digital weighing scale built with an **Arduino Nano / Uno (ATmega328P)**, four **50 kg 3-wire half-bridge strain-gauge load cells** wired in a full Wheatstone bridge, an **HX711 24-bit precision ADC**, and a **16x2 I2C LCD** display.

Developed by **Halis Mustafa Saltan** (Student ID: `220103089`), Department of Electrical and Electronics Engineering, Adana Alparslan Türkeş Science and Technology University (ATÜ).

---

## Features

- **200 kg Total Capacity:** Four 50 kg half-bridge load cells combined in a symmetric full Wheatstone bridge topology.
- **Real-Time Display (200 ms Refresh):** Smooth updates every `0.2 s` on both the 16x2 I2C LCD and Serial Monitor (`9600 baud`).
- **Noise & Drift Filtering:**
  - 10-sample moving average (`scale.get_units(10)`) to suppress mechanical vibration and electrical noise.
  - Non-blocking `scale.is_ready()` polling to eliminate false startup sensor errors.
  - `1.00 kg` zero dead-band threshold to clamp minor unloaded thermal/mechanical drift (`~0.07 kg`) to `0.00 kg`.
- **Automatic & Manual Tare:** Automatic zeroing on power-up plus manual Serial tare command (`'t'` or `'T'`).
- **Standalone Mains Operation:** Tested with a standard `5V 3A` USB wall adapter (`100–240V AC`).

---

## Hardware Components

| Component | Specification | Qty |
| :--- | :--- | :---: |
| **Microcontroller** | Arduino Nano / Uno (`ATmega328P`, `5V`, `16 MHz`) | 1 |
| **Load Cells** | `50 kg` 3-Wire Half-Bridge Strain Gauge (`~1 kΩ`) | 4 |
| **ADC Amplifier** | HX711 Dual-Channel 24-Bit Precision ADC | 1 |
| **Display** | 16x2 Character LCD with PCF8574 I2C Backpack (`0x27`) | 1 |
| **Power Supply** | `5V 3A` Regulated USB Power Adapter (`100–240V AC`) | 1 |

---

## Wiring & Pinout

### 1. Full Wheatstone Bridge (Load Cells A, B, C, D)
Arrange the sensors clockwise at the corners of the weighing platform: **A (Front-Left)**, **B (Front-Right)**, **C (Rear-Right)**, **D (Rear-Left)**.

**Outer Loop (White & Black Wires):**
- `A (White)` ↔ `B (White)`
- `B (Black)` ↔ `C (Black)`
- `C (White)` ↔ `D (White)`
- `D (Black)` ↔ `A (Black)`

**Center-Tap Red Wires → HX711:**
| Load Cell | Corner Position | Red Wire → HX711 Pin |
| :---: | :--- | :---: |
| **A** | Front-Left | `E+` |
| **B** | Front-Right | `A-` |
| **C** | Rear-Right | `E-` |
| **D** | Rear-Left | `A+` |

### 2. HX711 & I2C LCD → Arduino Nano / Uno
| Module | Module Pin | Arduino Pin | Notes |
| :--- | :---: | :---: | :--- |
| **HX711** | `VCC` / `GND` | `5V` / `GND` | Regulated `5V` rail (do not use `VIN`) |
| **HX711** | `DT (DOUT)` | `D2` | 24-bit serial data |
| **HX711** | `SCK` | `D3` | Serial clock |
| **I2C LCD** | `VCC` / `GND` | `5V` / `GND` | Shared `5V` rail |
| **I2C LCD** | `SDA` / `SCL` | `A4` / `A5` | Hardware I2C (`A6`/`A7` on Nano are analog-only) |

---

## Required Arduino Libraries

Install the following libraries via **Arduino IDE → Sketch → Include Library → Manage Libraries**:
1. **HX711 Arduino Library** by Bogdan Necula (`HX711.h`)
2. **LiquidCrystal I2C** by Frank de Brabander (`LiquidCrystal_I2C.h`)

---

## Calibration

The experimentally calibrated factor in `firmware/Digital_Weighing_Scale/Digital_Weighing_Scale.ino` is set to:
```cpp
float calibration_factor = 24570.0;
```
To recalibrate for a different mechanical platform:
1. Upload the sketch and open the Serial Monitor at `9600 baud`.
2. Place a known reference mass $W_{	ext{actual}}$ on the unloaded scale and note the displayed reading $W_{	ext{measured}}$.
3. Update `calibration_factor` using:
   $$	ext{New Factor} = 	ext{Current Factor} 	imes rac{W_{	ext{measured}}}{W_{	ext{actual}}}$$

---

## Repository Structure

```text
Arduino-Digital-Weighing-Scale/
├── firmware/
│   └── Digital_Weighing_Scale/
│       └── Digital_Weighing_Scale.ino   # Main Arduino sketch (200 ms refresh)
├── docs/
│   └── Digital_Weighing_Scale_Project_Report.docx
├── .gitignore
├── LICENSE
└── README.md
```

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
