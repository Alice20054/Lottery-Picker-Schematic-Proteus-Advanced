Lottery Picker System (Advanced) — Proteus 8 Schematic
An electronic Lottery Picker System (Advanced) designed and simulated in Proteus 8 Professional. Built purely with discrete 5V TTL integrated circuits (no microcontroller required), this circuit uses high-frequency NE555 astable oscillators and human reaction timing to generate unbiased random numbers displayed on 7-segment LED displays, complete with mode selection (2D, 3D, 6D), a DRAW control, and an audible buzzer alert.

📋 Table of Contents
Features
System Architecture
How to Run the Simulation
Author

✨ Features
Pure Hardware Digital Logic: No programming or microcontroller needed—uses standard 74LS-series TTL ICs.
Multi-Digit Selection Modes: Supports 2D, 3D, and 6D lottery draw configurations (DS1–DS6).
High-Speed Randomization: Dedicated NE555 clock oscillators cycle digits faster than the human eye can track, ensuring unpredictable results upon release.
Buzzer Feedback: Integrated audio alert (BZ1) driven by a 2N3904 NPN transistor and 1N4148 switching diode.
Verified Simulation: Fully tested in Proteus 8 ISIS Schematic Capture at +5V DC.

⚙️ System Architecture
The core counting and display signal flow operates across modular stages:
Power Supply (+5V DC): Regulated TTL power rail feeding all ICs and common-anode displays.
Clock Generators (NE555 ×7): Generates continuous square-wave pulse trains for random digit cycling and timing control.
Control Logic (74LS08, 74LS32, 74LS74, 74LS04): Handles mode selection (2D / 3D / 6D), DRAW gating, and latching logic.
Decade Counters (74LS90 ×6): Counts incoming pulses in 4-bit BCD (0000–1001).
BCD-to-7-Segment Decoders (74LS47 ×6): Converts BCD outputs into active-low signals to drive six 7-segment displays (DS1–DS6) through 470 Ω current-limiting resistors.

🚀 How to Run the Simulation
1. Clone or download this repository to your computer.
2. Open Lottery-Picker (ADVANCED).pdsprj in Proteus 8 Professional.
3. Click the Play (Run Simulation) button at the bottom-left corner of the Schematic Capture workspace.
4. Select your desired mode (2D, 3D, or 6D).
5. Press and release the DRAW button to generate and latch random lottery numbers across the 7-segment displays.

👤 Author
Kenneth T. Parungao
Southern Leyte State University
GitHub: @Alice20054
