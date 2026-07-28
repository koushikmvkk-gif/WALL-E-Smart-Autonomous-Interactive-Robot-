# 🤖 WALL-E: Offline AI-Based Multi-MCU Intelligent Robotic Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205%20%7C%20ESP32%20%7C%20Arduino-blue.svg)](#system-architecture)
[![Domain](https://img.shields.io/badge/Domain-Mechatronics%20%26%20Edge%20AI-green.svg)](#project-overview)
[![IEEE Target](https://img.shields.io/badge/Publication-IEEE%20Conference%20Target-orange.svg)](#research--publication)

> **WALL-E** is a privacy-focused, low-latency, offline-first autonomous robotic assistant engineered with a **Distributed Multi-Microcontroller Architecture**. Designed for multi-domain service across home, college, and industrial environments, WALL-E integrates edge artificial intelligence, emotion simulation, 3D mapping, environmental hazard monitoring, and articulated dual-arm manipulation—operating **100% independent of cloud infrastructure**.

---

## 📑 Table of Contents
- [Project Overview](#project-overview)
- [The Problem Statement](#the-problem-statement)
- [Why WALL-E? Key Advantages](#why-wall-e-key-advantages)
- [System Architecture](#system-architecture)
- [Subsystem Breakdown](#subsystem-breakdown)
- [Hardware Interconnect & Pinout Matrix](#hardware-interconnect--pinout-matrix)
- [Repository Structure](#repository-structure)
- [Getting Started & Flashing](#getting-started--flashing)
- [Applications Across Domains](#applications-across-domains)
- [Research & IEEE Publication Justification](#research--ieee-publication-justification)
- [Authors & Acknowledgments](#authors--acknowledgments)

---

## 📸 Project Overview

Existing personal and industrial robotic assistants rely heavily on cloud APIs for vision, speech, and emotion processing. This creates severe security/privacy vulnerabilities, unacceptably high operational latency, and complete failure when network connectivity is lost.

**WALL-E** solves these limitations by implementing a **decentralized edge computing topology**:
* **Central Processor:** Raspberry Pi 5 handles context recognition, high-level computer vision, and master control.
* **Peripheral Nodes:** Dedicated microcontrollers (ESP32 DevKit, ESP32-CAM, Arduino Mega 2560, Arduino Nano/Uno) independently manage micro-tasks like real-time sensor polling, motor PWM generation, servo kinematics, and matrix screen animation.

---

## 🎯 The Problem Statement

> *"Existing AI-based robots and smart security systems rely heavily on cloud processing, which introduces high latency, privacy risks, and dependency on continuous internet connectivity, while also lacking natural human-like emotional interaction; therefore, there is a need to develop a privacy-focused, low-latency, offline intelligent social robot capable of real-time interaction and secure operation."*

---

## 💡 Why WALL-E? Key Advantages

| Issue in Cloud-Based Robots | WALL-E Edge AI Solution |
| :--- | :--- |
| **Cloud Dependency & Outages** | **100% Offline Edge Execution:** All vision, voice, and sensor models run locally on Raspberry Pi 5 and ESP32. |
| **Privacy Leakage & Cyber Attacks** | **Zero Cloud Streaming:** Camera and microphone feeds never leave the local buses. Local encrypted logging on SD storage. |
| **High Round-Trip API Latency** | **Sub-Second Real-Time Response:** Instant physical reaction, collision stops, and immediate facial expressions. |
| **Single Point Processor Crash** | **Distributed Multi-MCU Redundancy:** Microcontroller loops run deterministically. Sensor safety stops operate independently of OS states. |

---

## 🏗 System Architecture

```text
                               +----------------------------------+
                               |     RASPBERRY PI 5 (Master CCU)  |
                               |  - Vision Processing (Cam V3)   |
                               |  - Core Context & Behavior Engine|
                               +-----------------+----------------+
                                                 |
         +-----------------------+---------------+-----------------------+-----------------------+
         |                       |                                       |                       |
         v                       v                                       v                       v
+-----------------+    +-------------------+                   +-------------------+   +--------------------+
|  FACIAL & NECK  |    |  3D MAPPING UNIT  |                   | AUDIO / VOICE     |   | ENVIRONMENTAL UNIT |
| Arduino Nano    |    | ESP32 DevKit      |                   | INMP441 MEMS Mic  |   | Arduino Mega 2560  |
| - 4x 8x8 LED/TFT|    | - LiDAR / ToF     |                   | PAM8403 Amplifier |   | - DHT22 / Gas / Rain|
| - 4x MG995 Servos|   | - MPU6050 IMU     |                   | 8Ω 3W Speaker     |   | - 3.5" TFT Screen  |
+-----------------+    +-------------------+                   +-------------------+   +--------------------+
         |                                                                                       |
         +-----------------------+---------------+-----------------------+-----------------------+
                                 |               |                       |
                                 v               v                       v
                       +-------------------+   +-------------------+   +-------------------+
                       | ARM CONTROL UNIT  |   | MOTION & DRIVE    |   | OBSTACLE & SAFETY |
                       | Arduino Controller|   | BTS7960 Driver    |   | Arduino Nano      |
                       | - 12x MG995 Servos|   | Flysky FS-i6 RC   |   | - 4x Ultrasonic   |
                       | - Dual 6-DOF Arms |   | Johnson Motors    |   | - Interrupt Stop  |
                       +-------------------+   +-------------------+   +-------------------+
```

---

## 🔬 Subsystem Breakdown

### 1. Central Control Unit (CCU) — Master Processor
* **Hardware:** Raspberry Pi 5 + Raspberry Pi Camera Module v3.
* **Function:** Runs local OpenCV / Edge AI vision models, recognizes objects/faces, interprets surrounding context, and issues high-level state triggers to peripheral MCUs over UART/I2C.

### 2. Facial Expressions & Mechanical Neck
* **Hardware:** Arduino Nano, 4x 8x8 Matrix LCD Displays (or 3.5" TFT), 4x MG995 High-Torque Servos, Dual ESP32-CAMs.
* **Function:** Renders animated eyes/emotional states (Happy, Sad, Alert, Curious) while driving pan-tilt-roll mechanical neck tracking. ESP32-CAMs stream local POV video.

### 3. Spatial Perception & 3D Mapping
* **Hardware:** ESP32 DevKit, 360° LiDAR, VL53L1X / VL53L0X Time-of-Flight array, MPU6050/BNO055 9-DOF IMU, Rotary Wheel Encoders.
* **Function:** Computes local SLAM point-clouds and odometry for precise room mapping and obstacle-free navigation.

### 4. Audio & Offline Voice Control
* **Hardware:** INMP441 I2S MEMS Microphone, PAM8403 Class-D Amplifier, 8Ω 3W Speaker.
* **Function:** Offline wake-word detection and local keyword execution without external speech APIs.

### 5. Environmental Analysis & Hazard Telemetry
* **Hardware:** Arduino Mega 2560, DHT22 (Temp/Humidity), MQ-2 Gas/Smoke Sensor, Flame Sensor, Rain Sensor, Voltage Bus Diagnostic.
* **Function:** Continuously monitors environmental safety, displaying live readouts on a local 3.5" TFT screen and triggering alarms during gas/fire hazards.

### 6. Dual 6-DOF Arm Actuation Unit
* **Hardware:** Dedicated Arduino Controller, 12x MG995 Metal-Gear Servos (6 per arm), 5V/10A High-Current Step-Down Buck Converter.
* **Function:** Performs articulated shoulder, elbow, wrist, and 3-finger gripper movements for fetching, holding, and interactive gestures.

### 7. Locomotion & Drive Actuation
* **Hardware:** BTS7960 High-Power 43A Motor Drivers, 100 RPM Johnson Geared Motors, Flysky FS-i6 2.4GHz RC Receiver, Arduino Nano.
* **Function:** Differential multi-wheel drive supporting smooth transitions between autonomous Pi routing and manual RC remote override.

### 8. Tracking & Geofencing
* **Hardware:** NEO-6M GPS Module, ESP32 DevKit.
* **Function:** Tracks latitude, longitude, and UTC time, periodically logging coordinates for localized perimeter monitoring.

---

## 📊 Hardware Interconnect & Pinout Matrix

| Subsystem | Primary Controller | Key Components & Sensors | Bus / Protocol | Power Bus |
| :--- | :--- | :--- | :--- | :--- |
| **Central Control (CCU)** | Raspberry Pi 5 | Camera Module v3 | Master Bus / CSI | 5V 5A DC |
| **Expression & Neck** | Arduino Nano | 4x 8x8 LCDs, 4x Servos, ESP32-CAM | UART / GPIO / WiFi | 5V Servo Rail |
| **3D Mapping** | ESP32 DevKit | LiDAR, ToF Arrays, MPU6050, Encoders | I2C / SPI | 3.3V / 5V |
| **Environmental** | Arduino Mega 2560 | 3.5" TFT, DHT22, MQ-2 Gas, Rain | Analog / Digital / SPI | 5V Regulated |
| **Arm Kinematics** | Arduino Controller | 12x MG995 High-Torque Servos | PWM Array / UART | 5V / 10A Buck |
| **Motion Drive** | Arduino Nano | BTS7960 Driver, Flysky FS-i6 RC | PWM / RC Receiver | 12V Motor Rail |
| **Obstacle Avoidance** | Arduino Nano | 4x Ultrasonic Array (360° Echo) | GPIO Echo / Interrupt | 5V Regulated |
| **Tracking / GPS** | ESP32 DevKit | NEO-6M GPS Module | UART / Local Web | 3.3V / 5V |

---

## 📁 Repository Structure

```text
.
├── docs/
│   ├── WALL-E_System_Architecture.pdf
│   ├── Flowcharts_and_Schematics.png
│   └── VTU_Major_Project_Report.pdf
├── firmware/
│   ├── master_ccu_pi5/          # Python / C++ edge vision & context scripts
│   ├── esp32_3d_mapping/        # LiDAR & ToF spatial processing
│   ├── esp32_voice_audio/       # INMP441 I2S wake-word detection firmware
│   ├── arduino_mega_sensors/    # Environmental monitoring & TFT UI
│   ├── arduino_nano_neck_face/  # Facial expression matrices & neck servos
│   ├── arduino_arm_kinematics/  # 12-servo twin arm actuation driver
│   └── arduino_motion_drive/    # BTS7960 motor control & RC override logic
├── hardware/
│   ├── schematics/              # Wiring schematics & pinout diagrams
│   └── cad_models_3d/           # 3D printable files for chassis, neck, and arm joints
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started & Flashing

### Prerequisites
* **Development Workstation:** Arduino IDE 2.x, PlatformIO, VS Code.
* **Raspberry Pi OS (64-bit):** Python 3.11+, OpenCV, NumPy, PyTorch / TFLite Edge Runtime.
* **Microcontroller Toolchains:** ESP32 Board Manager, AVR Toolchain.

### Firmware Upload Sequence
1. **Peripheral Microcontrollers:** Flash individual MCU firmware located in `/firmware/` via USB using Arduino IDE / PlatformIO:
   * Upload `arduino_mega_sensors.ino` to Arduino Mega 2560.
   * Upload `arduino_nano_neck_face.ino` and `arduino_arm_kinematics.ino` to respective Arduino nodes.
   * Upload `esp32_3d_mapping.ino` to ESP32 DevKit.
2. **Central Control Unit (Raspberry Pi 5):**
   ```bash
   git clone https://github.com/KoushikNair/WALL-E-Robotic-Assistant.git
   cd WALL-E-Robotic-Assistant/firmware/master_ccu_pi5
   pip install -r requirements.txt
   python3 main_orchestrator.py
   ```

---

## 🌐 Applications Across Domains

* 🏫 **Academic Labs & Colleges:** Interactive research tool for studying distributed microcontrollers, edge AI, and mechatronic design.
* 🏠 **Homes & Smart Residences:** Private personal assistant, elderly companion, and indoor safety patrol bot with gas leak detection.
* 🏭 **Factories & Industrial Workshops:** Autonomous safety monitor for hazardous areas, ambient environment logging, and material handling assistance.

---

## 📝 Research & IEEE Publication Justification

This project offers key contributions suitable for academic peer review and publication in IEEE robotics conferences:

1. **Novel Architecture:** Demonstrates a modular, multi-controller edge topology that eliminates cloud dependency while maintaining deterministic real-time responsiveness.
2. **Deterministic Safety:** Low-level sensor hardware loops operate independently of high-level OS execution, ensuring fault-tolerant operation.
3. **Cost-Effective Design:** Achieves advanced social robotics capabilities using accessible, low-power embedded components.

---

## 👨‍💻 Authors & Acknowledgments

**Development Team (BE Mechatronics Engineering, The Oxford College of Engineering):**
* **Koushik M ** — Lead System Architect & Mechatronics Developer
* **Chandana S**

**Academic Guidance:**
* Department of Mechatronics Engineering, **The Oxford College of Engineering**, Bangalore (Affiliated with Visvesvaraya Technological University - VTU).

---
*⭐ If you find this project helpful for your research or builds, please consider giving this repository a star!*
