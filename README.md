# Lottery Picker System (Advanced) — Proteus 8 Schematic

An electronic **Lottery Picker System (Advanced)** designed and simulated in **Proteus 8 Professional**. Built purely with discrete **5V TTL integrated circuits** (no microcontroller required), this circuit uses high-frequency **NE555** astable oscillators and human reaction timing to generate unbiased random numbers displayed on **7-segment LED displays**, complete with mode selection (**2D**, **3D**, **6D**), a **DRAW** control, and an audible buzzer alert.

![Proteus 8 Professional](https://img.shields.io/badge/Simulation-Proteus%208%20Professional-blue)
![Logic Family](https://img.shields.io/badge/Logic-+5V%20Standard%20TTL-green)
![Modes](https://img.shields.io/badge/Modes-2D%20%7C%203D%20%7C%206D-orange)

---

## 📋 Table of Contents
- [Features](#-features)
- [System Architecture](#️-system-architecture)
- [How to Run the Simulation](#-how-to-run-the-simulation)
- [Author](#-author)

---

## ✨ Features
- **Pure Hardware Digital Logic:** No programming or microcontroller needed—uses standard **74LS-series TTL ICs**.
- **Multi-Digit Selection Modes:** Supports **2D**, **3D**, and **6D** lottery draw configurations (`DS1–DS6`).
- **High-Speed Randomization:** Dedicated **NE555** clock oscillators cycle digits faster than the human eye can track, ensuring unpredictable results upon release.
- **Buzzer Feedback:** Integrated audio alert (`BZ1`) driven by a **2N3904** NPN transistor and **1N4148** switching diode.
- **Verified Simulation:** Fully tested in **Proteus 8 ISIS Schematic Capture** at **+5V DC**.

---

## ⚙️ System Architecture
The core counting and display signal flow operates across modular stages:

- **Power Supply (+5V DC):** Regulated TTL power rail feeding all ICs and common-anode displays.
- **Clock Generators (`NE555` ×7):** Generates continuous square-wave pulse trains for random digit cycling and timing control.
- **Control Logic (`74LS08`, `74LS32`, `74LS74`, `74LS04`):** Handles mode selection (`2D` / `3D` / `6D`), `DRAW` gating, and latching logic.
- **Decade Counters (`74LS90` ×6):** Counts incoming pulses in 4-bit BCD (`0000–1001`).
- **BCD-to-7-Segment Decoders (`74LS47` ×6):** Converts BCD outputs into active-low signals to drive six 7-segment displays (`DS1–DS6`) through **470 Ω** current-limiting resistors.

---

## 🚀 How to Run the Simulation
1. Clone or download this repository to your computer:
   ```bash
   git clone [https://github.com/Alice20054/Lottery-Picker-Schematic-Proteus.git](https://github.com/Alice20054/Lottery-Picker-Schematic-Proteus.git)


## 👤 Author
**Kenneth T. Parungao**  
- **Institution:** Southern Leyte State University  
- **Program:** Bachelor of Science in Computer Engineering (BSCpE)  
- **GitHub:** [@Alice20054](https://github.com/Alice20054)  
- **Repository:** [Lottery-Picker-Schematic-Proteus](https://github.com/Alice20054/Lottery-Picker-Schematic-Proteus)
