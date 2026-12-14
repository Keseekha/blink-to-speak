# Blink-to-Speak
### Wearable Infrared Eye-Blink Assistive Communication and Environmental Control System

## 1. Project Overview

Blink-to-Speak is a low-cost wearable assistive communication system designed for individuals with speech and motor impairments.

The system detects intentional eye-blink patterns using an Infrared (IR) reflective sensor mounted on an eyeglass frame. An ESP32 microcontroller processes these signals and converts them into communication commands and environmental control actions.

## 2. Objectives

- Develop an affordable wearable communication device.
- Detect intentional eye-blink patterns using infrared sensing.
- Enable wireless communication between patients and caregivers.
- Provide control over basic room appliances.
- Implement an emergency alert mechanism.

## 3. Key Features

- Eye-blink-based communication.
- Infrared sensing technology.
- ESP32-based processing.
- Wireless caregiver notification dashboard.
- Browser-based voice alerts using Text-to-Speech.
- LED and DC fan control.
- Emergency buzzer notification.

## 4. Blink Command Mapping

| Blink Pattern | Function |
|---|---|
| 2 Quick Blinks | Request Water |
| 3 Quick Blinks | Request Food / Assistance |
| 4 Quick Blinks | Switch Off Lights |
| 5 Quick Blinks | Switch Off Fan |
| Prolonged Eye Closure | Emergency Alert |

## 5. Hardware Components

- ESP32 DevKit V1
- IR Reflective Sensor
- Plastic Eyeglass Frame
- LED Indicator
- DC Fan
- Piezo Buzzer
- Breadboard and Jumper Wires

## 6. Software and Technologies

- Arduino IDE
- Embedded C/C++
- HTML
- CSS
- JavaScript
- Wi-Fi Communication
- Web Speech Synthesis API

## 7. Working Principle

1. The IR sensor detects changes in reflected infrared light caused by eyelid movement.
2. The ESP32 processes the sensor signals.
3. Blink sequences are classified into predefined commands.
4. Commands are transmitted through a local Wi-Fi network.
5. The caregiver dashboard displays notifications and provides voice alerts.
6. Specific commands activate the LED, fan and emergency buzzer.

## 8. Applications

- Intensive Care Units
- Neurological Rehabilitation Centres
- Post-operative Patient Care
- Home Healthcare
- Assistive Communication Systems

## 9. Future Enhancements

- Vibration-based feedback.
- Rechargeable battery integration.
- Adaptive blink detection.
- Improved appliance control and safety.

## 10. Project Team

**Team Xenia – Fusion Hardware Hackathon**

KPR Institute of Engineering and Technology  
Coimbatore, Tamil Nadu, India

---

*Note: This repository documents an academic prototype and is not a clinically validated medical device.*
