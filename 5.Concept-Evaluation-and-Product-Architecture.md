# 5. Concept Evaluation and Product Architecture

## 5.1. Concept Evaluation (Pugh Matrix Analysis)
To systematically select the optimal design from the generated morphological options, a Pugh Matrix was constructed. Concept 1 (Mechanical Clamps + BO Motor/Wheel + Sweeping Arm + Wall Adapter) was established as our design baseline (Datum). All other configurations were evaluated against it based on our problem definition constraints.

| Evaluation Criteria | Baseline (Concept 1) | Concept 2 (Vacuum/Suction) | Concept 3 (Elastic/Rollers) | Concept 4 (Pneumatic/Blowers) |
| :--- | :---: | :---: | :---: | :---: |
| **Portability & Weight** | **DATUM** | -1 (Heavy Pump) | 0 | -1 (Compressor/Tubes) |
| **Budget Cap (Rs. 5000)**| **DATUM** | -1 (Expensive Vane) | +1 (Simple Elastics) | -1 (High Component Cost) |
| **Page Flip Speed (3–5s)**| **DATUM** | 0 | -1 (Slippage Delays) | 0 |
| **Zero Page Damage** | **DATUM** | +1 (Gentle Suction) | -1 (High Friction Tear) | +1 (Air Cushioning) |
| **Continuous 3-Hour Duty**| **DATUM** | -1 (Thermal Cutoff) | 0 | -1 (High Power Drain) |
| **Volumetric Limit (1.5 ft³)**|**DATUM** | -1 (Bulky Assembly) | 0 | -1 (Tanks/Valves Required)|
| **Total Score** | **0** | **-3** | **-1** | **-4** |
| **Decision** | **RETAIN** | REJECT | REJECT | REJECT |

### Evaluation Summary:
* **Concept 1** provides the best balance of structural simplicity, budget compliance, and continuous runtime efficiency. 
* **Concept 2 & 4** were eliminated primarily due to the severe weight, cost, and power penalties associated with pneumatic compressors and industrial vacuum components, which would break our Rs. 5000 budget and volumetric limits.
* **Concept 3** failed on reliability because mechanical friction rollers present a high probability of double-sheet feeding or surface tearing.

---

## 5.2. Product Architecture & System Ecosystem
Our platform implements a modular product architecture split into four tightly integrated functional clusters:

### 1. User Interface & Command Input Layer
* Hand gesture tracking is handled by the **HC-SR04 Ultrasonic Sensor array**, continuously sampling physical proximity windows asynchronously. 
* Voice input protocols filter operational directives directly to the main control layer.

### 2. Central Control & Processing Unit (The Controller)
* An **ESP32 Dev Module** serves as the central processing core. It executes the core finite state machine, processes proximity data, runs hardware timers, manages counting metrics, and orchestrates device triggers.

### 3. Isolation & Actuation Layer (The Output)
* **Page Separation Module:** An optoisolated **1-Channel Relay Module** acts as a galvanic switch, allowing the low-power ESP32 to safely pulse a high-torque **DC BO Geared Motor** for exactly $300\text{ ms}$ to cleanly elevate the top page sheet.
* **Page Flipping Module:** An **SG90 Micro Servo Motor** takes over immediately after the initial lift, executing a smooth, controlled $180^\circ$ angular sweep via localized Pulse Width Modulation (PWM) steps.

### 4. Verification & Feedback Telemetry
* **Telemetry Audit Layer:** An **IR Obstacle Sensor** captures the dropping page's flight path. The firmware validates this physical movement to increment the page counter on a **16x2 I2C LCD Panel**, ensuring absolute data tracking precision and preventing false counts.
<img width="342" height="501" alt="Screenshot 2026-06-11 213650" src="https://github.com/user-attachments/assets/0087569f-900d-4d37-966b-1ad004e7e203" />
<img width="1091" height="1600" alt="WhatsApp Image 2026-03-12 at 3 54 14 PM (1)" src="https://github.com/user-attachments/assets/056ef35d-5a13-4365-861d-2b7d15856752" />
<img width="998" height="1600" alt="WhatsApp Image 2026-03-12 at 3 54 14 PM" src="https://github.com/user-attachments/assets/f6c019ca-6c08-42af-be31-632c7cb98fe9" />
<img width="1033" height="1599" alt="WhatsApp Image 2026-03-12 at 3 54 29 PM" src="https://github.com/user-attachments/assets/2c866da7-9218-4366-9756-2060044108ac" />
