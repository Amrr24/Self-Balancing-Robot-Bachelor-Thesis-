# Self-Balancing Robot (Arduino + MATLAB/Simulink)

A two-wheeled self-balancing robot using an **MPU-6050** IMU, **Arduino Nano**, **NEMA-17** stepper motors with **A4988** drivers, and a **Bluetooth** remote app. Balance is maintained with a **PID controller** running at a fixed 4 ms loop time and stepper pulses are generated via a Timer2 ISR at 20 µs cadence. Data acquisition and modeling were also performed in **MATLAB/Simulink**.

---

## Table of Contents
- [Demo](#demo)
- [Features](#features)
- [Project Structure](#project-structure)
- [Hardware](#hardware)
- [Electronics & Wiring Overview](#electronics--wiring-overview)
- [Control Architecture](#control-architecture)
- [Build & Run](#build--run)
- [Bluetooth Remote](#bluetooth-remote)
- [MATLAB/Simulink DAQ & Modeling](#matlabsimulink-daq--modeling)
- [Tuning Tips](#tuning-tips)
- [Troubleshooting](#troubleshooting)
- [Cost (Summary)](#cost-summary)
- [Credits](#credits)
- [License](#license)

---

## Demo
> _Add a short video / GIF here once you upload it to your repo or an external host._

---

## Features
- **Real-time balancing** with PID (4 ms loop, gyro+accel sensor fusion).  
- **Stepper control via A4988** drivers with microstepping (¼-step used).  
- **Timer-driven step pulses** (20 µs ISR) for smooth, linearized speed mapping.  
- **Bluetooth control** (HC-05) with forward/back/left/right/stop commands from a custom Android app.  
- **MATLAB/Simulink** data acquisition & identification to derive a 2nd-order plant model and analyze response.  
- **Custom PCB** (double-layer) integrating power, drivers, IMU, and comms.  
- **3D-printed chassis & wheels** (PLA) optimized for weight and traction.  

---

## Project Structure
```
self-balancing-robot/
├─ Arduino_Code/
│  └─ Balancing_robot.ino
├─ MATLAB_Code/
│  ├─ DAQ_scripts/           # Serial logging, preprocessing
│  └─ Simulink_models/       # Plant model, PID tuning, IDENT sessions
├─ Hardware/
│  ├─ PCB/                   # Schematic, layout, BOM
│  └─ CAD/                   # STL/STEP for body & wheels
├─ Docs/
│  ├─ Report.pdf             # Your graduation report
│  └─ Images/                # Photos, diagrams, wiring
└─ README.md
```

---

## Hardware
- **MCU**: Arduino Nano (ATmega328P, 16 MHz).  
- **IMU**: MPU-6050 (3-axis accel + 3-axis gyro) over I²C.  
- **Motors**: NEMA-17 hybrid steppers (1.8°/step).  
- **Drivers**: A4988 (current-limited, ¼-step microstepping used).  
- **Comms**: HC-05 Bluetooth module (UART).  
- **Power**: 3× 3.7 V cells (≈ 11.1–11.7 V pack) for motors + 5 V logic rail.  
- **Optional**: HC-SR04 ultrasonic sensor (obstacle slow-down/stop).  
- **Mechanics**: PLA 3D-printed triple-deck chassis + custom narrow-contact wheels with rubber coating.  

---

## Electronics & Wiring Overview
- **MPU-6050** on I²C (`SCL→A5`, `SDA→A4`), configured to ±250 dps gyro and ±4 g accel with ~43 Hz DLPF.  
- **A4988**: `STEP` and `DIR` from Arduino digital pins (two drivers). `MS1..MS3` set for ¼-step; `RESET` tied to `SLEEP` to manage power. **Limit coil current** with the trimpot and use heatsinks.  
- **HC-05**: `TX↔RX`, `RX↔TX` (level-shift if needed), 5 V supply.  
- **Power**: Separate motor supply (≈ 12 V) and 5 V logic rail with adequate bulk/decoupling capacitors and a fuse on motor path.  
- **Safety**: Verify motor phases (A1/A2, B1/B2) are not cross-wired; miswiring caused aggressive behavior during development.  

> See `Hardware/PCB/` for the schematic & layout.

---

## Control Architecture
- **Sensor fusion**: Accelerometer angle (`asin(acc/8200)`) blended with integrated gyro angle to reduce drift:  
  `angle = 0.9996*angle_gyro + 0.0004*angle_acc`.  
- **PID** (angle-driven): error = `angle - (self_balance_pid_setpoint + pid_setpoint)`; dead-band ±5 to stop motors when balanced.  
- **Loop timing**: 4 ms main loop (angle, PID, mapping), **20 µs** Timer2 ISR for stepper pulses.  
- **Speed linearization**: Non-linear mapping compensates stepper behavior; left/right targets converted to pulse periods.  
- **Typical gains**: `Kp ≈ 12`, `Ki ≈ 0.9`, `Kd ≈ 20` (tune for your hardware).  

---

## Build & Run

### 1) Arduino
1. Open `Arduino_Code/Balancing_robot.ino` in Arduino IDE.  
2. Board: **Arduino Nano** (ATmega328P, Old/New bootloader as appropriate).  
3. Libraries: **Wire.h** (built-in).  
4. Upload.

### 2) Hardware prep
- Set A4988 microstepping (¼-step).  
- **Current limit** each A4988 to your motor’s rated current; heatsinks recommended.  
- Verify motor directions; swap a phase pair if reversed.  
- Secure the **MPU-6050** rigidly (vibration isolation improved readings).  

### 3) First power-on
- Power logic first, then motors.  
- With the robot held upright, the code performs gyro biasing (~500 loops). LED 13 blinks during calibration.  
- Place on the ground; if it oscillates or shoots off, reduce `Kp` or `Ki`, and confirm wiring & microstepping.

---

## Bluetooth Remote
Android app (MIT App Inventor) sends **bit-coded** commands over serial:  
- **Bit 0**: Turn Left  
- **Bit 1**: Turn Right  
- **Bit 2**: Forward (leans forward)  
- **Bit 3**: Backward (leans back)  
- **All released**: sends `0` (stop/hold balance)  
Buttons send the action while pressed (TouchDown), and `0` on release (TouchUp).  

---

## MATLAB/Simulink DAQ & Modeling
- **DAQ**: Stream `angle_gyro` and `PID_output` via `Serial.print`, log to CSV/Excel, and import into MATLAB.  
- **IDENT**: Use System Identification Toolbox to fit a **2nd-order** model (best fit found with 2 poles, 1 zero). Analyze with SISOtool.  
- **Simscape model**: Robot mass/inertia modeled from measured component masses and dimensions; STL attempt noted limitations in mass distribution.  

---

## Tuning Tips
- Start with `Kd` small, raise `Kp` until quick correction without overshoot, then add `Ki` to remove steady bias; finally increase `Kd` to damp.  
- Keep loop at **4 ms**; timing jitter degrades stability.  
- The code adds a “brake” term (`pid_output*0.015`) when speeds are large; leave it on unless you fully retune.

---

## Troubleshooting
- **Drifts / jittery angle** → Rigidly mount MPU-6050; check DLPF setting; inspect vibration sources.  
- **Runs in circles** → Small yaw-rate compensation is included (−3e−7 factor); adjust sign/magnitude slightly.  
- **Overheating drivers** → Add dual heatsinks, improve current limit and airflow.  
- **Unequal motor effort** → Re-adjust each A4988 current limit; verify identical microstep settings.  
- **Regulator browns out** → Ensure adequate input headroom or bypass faulty 12→5 V regulator if needed.  
- **No response over BT** → Replace damaged HC-05 (susceptible to shock), confirm baud and wiring.  

---

## Cost (Summary)
A complete BOM and vendor list (Cairo, Egypt) is in the report’s appendix; total project cost ≈ **LE 3598** at the time of build.

---

## Credits
- **Team**: Amr Medhat Mohamed Ahmed, Omar Mohamed Ragheb Abdel Hady, Omar Emad Hamdy Abdel Ghany.  
- **Supervisor**: Prof. Abdel Latif Elshafei — Faculty of Engineering, Cairo University (EPE Dept.).  

---

## License
Choose a license (e.g., MIT) and add it here. If you don’t add one, GitHub treats the code as “all rights reserved”.
