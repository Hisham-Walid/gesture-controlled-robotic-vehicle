# 🤖 Gesture-Controlled Robotic Vehicle

A four-wheel robotic vehicle controlled using hand gestures, built with ESP32 microcontrollers, motion sensing, wireless communication, and obstacle detection.

> 🚧 **Project Status:** Under Development

## 🎯 Project Overview

The goal of this project is to build a robotic vehicle that can be controlled naturally using hand movements.

An MPU6050 motion sensor detects the orientation and movement of the user's hand. An ESP32 processes this data and wirelessly sends movement commands to another ESP32 mounted on the vehicle.

The vehicle interprets these commands to move forward, backward, left, right, or stop.

Obstacle detection and avoidance will also be integrated to improve safety and autonomy.

---

## ✨ Main Features

* 🎮 Hand-gesture vehicle control
* 📡 Wireless communication between controllers
* 🧭 Motion sensing using MPU6050
* 🚗 Four-wheel robotic platform
* ⚙️ Independent motor control
* 🚧 Obstacle detection
* 🤖 Obstacle avoidance
* 🔧 Modular hardware and software design

---

## 🧠 System Concept

```text
Hand Movement
      ↓
   MPU6050
      ↓
Transmitter ESP32
      ↓
Wireless Communication
      ↓
Receiver ESP32
      ↓
 Motor Drivers
      ↓
   DC Motors
      ↓
Robotic Vehicle
```

Obstacle sensors provide additional environmental information to the vehicle controller so that unsafe movement can be prevented.

---

## 🔩 Hardware

The project uses or is planned to use:

* ESP32 development boards
* MPU6050 motion sensor
* 4-wheel robotic chassis
* 4 DC geared motors
* L298N motor drivers
* Li-ion battery pack
* Obstacle detection sensors
* Breadboard
* Jumper wires
* Power connections and supporting electronics

---

## 💻 Software & Technologies

* **C++**
* **ESP32**
* **PlatformIO**
* **Visual Studio Code**
* **Git**
* **GitHub**

---

## 🎮 Gesture Commands

The target gesture-control system will map hand orientation to vehicle movement:

| Hand Gesture     | Vehicle Action |
| ---------------- | -------------- |
| Tilt Forward     | Move Forward   |
| Tilt Backward    | Move Backward  |
| Tilt Left        | Turn Left      |
| Tilt Right       | Turn Right     |
| Neutral Position | Stop           |

The exact gesture thresholds will be calibrated during testing.

---

## 🚧 Obstacle Detection & Avoidance

Obstacle detection is planned as an additional safety and autonomy layer.

When an obstacle is detected in the vehicle's path, the controller will be able to prevent unsafe forward movement and perform an avoidance response.

This feature will be developed and tested after the basic gesture-control and motor-control systems are working reliably.

---

## 📁 Project Structure

```text
gesture-controlled-robotic-vehicle/
│
├── include/
├── lib/
├── src/
├── test/
├── .gitignore
├── LICENSE
├── platformio.ini
└── README.md
```

---

## 🛠️ Development Roadmap

* [x] Create GitHub repository
* [x] Configure PlatformIO project
* [x] Set up ESP32 development environment
* [ ] Assemble four-wheel robotic chassis
* [ ] Interface MPU6050 with ESP32
* [ ] Implement gesture recognition
* [ ] Implement wireless communication
* [ ] Implement motor control
* [ ] Integrate obstacle detection
* [ ] Implement obstacle avoidance
* [ ] Perform full-system testing
* [ ] Add project photos and wiring diagram
* [ ] Record final demonstration video

---

## 📷 Project Media

Photos, wiring diagrams, and demonstration videos will be added as the hardware implementation progresses.

---

## 🚀 Future Improvements

Possible future extensions include:

* More advanced gesture recognition
* Improved autonomous obstacle avoidance
* Computer-vision integration
* Telemetry and sensor monitoring
* Mobile or web-based control interface
* Autonomous navigation

---

## 👨‍💻 Author

**Hisham Walid**

Third-year Artificial Intelligence student interested in AI, robotics, cybersecurity, and intelligent systems.

---

## 📄 License

This project is licensed under the MIT License.
