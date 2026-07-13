# 🚗 Line Tracking and Following Robot

<p align="center">
  <img src="robot.png" alt="Line Following Robot" width="850">
</p>

## 📌 Project Information

**Project Title:** Line Tracking and Following Robot

**Made By:** Sir Anwar Siraj DS & AI Robotics

📞 **Contact:** +92 315 8956255

---

# 📖 Project Description

The **Line Tracking and Following Robot** is an Arduino-based autonomous robot designed to detect and follow a black or white line using **two IR sensors**. The Arduino continuously reads the sensor values and controls the motors through an **L298N Motor Driver** to keep the robot on the track.

This project is suitable for:

- Robotics Beginners
- STEM Education
- Arduino Learning
- AI & Robotics Workshops
- School and College Projects

---

# ✨ Features

- Automatic Line Following
- Uses 2 IR Sensors
- L298N Motor Driver Control
- Differential Steering
- PWM Speed Control
- Easy Wiring
- Beginner Friendly
- Compatible with Arduino UNO

---

# 🛠 Components Required

| Component | Quantity |
|------------|----------|
| Arduino UNO | 1 |
| L298N Motor Driver | 1 |
| IR Sensors | 2 |
| TT DC Motors | 2 |
| Robot Chassis | 1 |
| Wheels | 2 |
| Caster Wheel | 1 |
| 7V–12V Battery | 1 |
| Jumper Wires | As Required |

---

# 🔌 Wiring Diagram

## IR Sensors

| IR Sensor | Arduino |
|-----------|----------|
| Left OUT | D12 |
| Right OUT | D11 |
| VCC | 5V |
| GND | GND |

---

## L298N Motor Driver

| Arduino | L298N |
|----------|--------|
| D5 | ENA |
| D6 | ENB |
| D7 | IN1 |
| D8 | IN2 |
| D9 | IN3 |
| D10 | IN4 |
| GND | GND |

---

## Motor Connections

### Right Motor

OUT1 → Motor +

OUT2 → Motor –

### Left Motor

OUT3 → Motor +

OUT4 → Motor –

---

## Power Connections

Battery (+) → +12V on L298N

Battery (–) → GND on L298N

Arduino GND → L298N GND

> **Important:** Arduino and L298N must share a common ground.

---

# ⚠ Important Hardware Instructions

### Step 1

Connect

Arduino GND → L298N GND

---

### Step 2

Remove the **ENA** and **ENB** jumpers from the L298N module.

This allows PWM speed control from Arduino.

---

### Step 3

Verify the following connections:

```
D5  → ENA
D6  → ENB

D7  → IN1
D8  → IN2

D9  → IN3
D10 → IN4

D11 → Right IR Sensor
D12 → Left IR Sensor
```

---

# ⚙ Working Principle

The robot continuously reads both IR sensors.

### Case 1

Left = LOW

Right = LOW

➡ Robot moves forward.

---

### Case 2

Right = HIGH

Left = LOW

➡ Robot turns right.

---

### Case 3

Left = HIGH

Right = LOW

➡ Robot turns left.

---

### Case 4

Left = HIGH

Right = HIGH

➡ Robot stops.

---

# 💻 Arduino Pin Configuration

| Function | Arduino Pin |
|-----------|-------------|
| Right IR Sensor | D11 |
| Left IR Sensor | D12 |
| Right Motor Enable | D6 |
| Right Motor IN1 | D7 |
| Right Motor IN2 | D8 |
| Left Motor Enable | D5 |
| Left Motor IN1 | D9 |
| Left Motor IN2 | D10 |

---

# 📂 Repository Structure

```
Line-Tracking-and-Following-Robot/
│
├── LineTrackingRobot.ino
├── robot.png
├── README.md
└── LICENSE
```

---

# 🚀 Getting Started

1. Clone the repository.

```
git clone https://github.com/yourusername/Line-Tracking-and-Following-Robot.git
```

2. Open the Arduino sketch.

3. Install the Arduino IDE.

4. Connect Arduino UNO.

5. Select the correct COM Port.

6. Upload the code.

7. Power the robot.

8. Place the robot on the track.

9. Enjoy autonomous line following!

---

# 📷 Project Preview

<p align="center">
<img src="robot.png" width="900">
</p>

---

# 🎯 Applications

- Robotics Competitions
- STEM Education
- Industrial Automation Basics
- Autonomous Navigation
- Engineering Projects
- Arduino Learning

---

# 🔧 Future Improvements

- PID Line Following
- 5 Sensor Array
- 6 Sensor Array
- Bluetooth Control
- Obstacle Avoidance
- WiFi Monitoring
- OLED Display
- Speed Calibration

---

# 👨‍💻 Author

**Sir Anwar Siraj**

DS & AI Robotics

Pakistan

📞 +92 315 8956255

---

# ⭐ Support

If you found this project useful, please consider giving this repository a **⭐ Star** on GitHub.

---

# 📜 License

This project is released under the **MIT License**.

Feel free to use, modify, and distribute it for educational purposes.

---

## ❤️ Made with Arduino, Robotics, and Innovation by Sir Anwar Siraj DS & AI Robotics
