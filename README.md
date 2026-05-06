# Head Support Exosuit (HSE)
**A motorized neck brace for patients with dropped head syndrome**

*ME571 Medical Robotics — Boston University | Prof. Sheila Russo*

---

![Prototype](IMG_2509%20(1).JPG)

---

## The Problem

Patients with ALS, muscular dystrophy, and spinal muscular atrophy progressively lose the ability to hold up their own head. Rigid cervical collars lock the head in place, and soft foam collars barely help. There's no good middle ground.

## Our Solution

The HSE is a cable-driven wearable that **actively supports the head while preserving natural movement**. Motors sit on a back-mounted vest — not on the head — and pull cables attached to a soft head band whenever the head droops too far forward.

---

## How It Works

1. An **MPU6050 IMU** on the head band measures head pitch at 50 Hz
2. An **ESP32-S3** applies a low-pass filter and estimates forward tilt
3. When pitch exceeds **105°**, both stepper motors wind the cables — lifting the head back up
4. When the head returns to a safe angle, the motors stop

---

## Hardware

| Component | Details |
|---|---|
| Microcontroller | ESP32-S3 |
| IMU | MPU6050 (accelerometer + gyroscope) |
| Actuators | 2× 28BYJ-48 stepper motors + ULN2003 drivers |
| Power | 5V portable battery pack |
| Structure | 3D-printed PLA housing, elastic fabric head band, adjustable vest |

---

## Results

| Metric | Value |
|---|---|
| Pitch estimation error | < 2° RMS |
| Response latency | ≤ 20 ms |
| NASA-TLX workload score | 40 / 100 (low) |

---

## Demo Video

[▶️ Watch the demo](ME%20571%20Final%20Project%20Demo%20Video%20(1).mp4)

---

## Files in This Repo

| File | Description |
|---|---|
| [`ME 571 Group 2 Final Report.pdf`](ME%20571%20Group%202%20Final%20Report.pdf) | Full project report |
| [`Medical Final.pptx`](Medical%20Final.pptx) | Final presentation slides |
| [`ME 571 Final Project Demo Video (1).mp4`](ME%20571%20Final%20Project%20Demo%20Video%20(1).mp4) | Prototype demo |
| [`IMG_2509 (1).JPG`](IMG_2509%20(1).JPG) | Prototype photo |

---

## Future Work

- Higher-torque actuators (NEMA 17) for clinical use
- Gyroscope fusion for drift-free pitch estimation
- sEMG integration for intent-based control
- Formal usability testing (QUEST 2.0)
