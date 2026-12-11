# Ga_Heal_Bot
Autonomous self-healing robot using ESP32, MPU6050, HC-SR04, L298N. Detects crack, stops, heals with Galinstan, resumes operation. Response time &lt;1 sec.

# GaHeal Bot - Autonomous Self-Healing Robot

## Problem
PCBs in drones, EVs, and industrial machines fail due to vibration and thermal stress. Manual repair is slow and costly.

## Solution
An autonomous robot that detects a crack, stops, heals it with Galinstan liquid metal, and resumes operation.

## Components
- ESP32 - Main Controller
- MPU6050 - Vibration / Tilt Detection (I2C)
- HC-SR04 - Obstacle Detection
- L298N - Motor Driver
- SG90 Servo + Syringe - Galinstan Dispensing
- BO Motors + Chassis

## Working Logic - State Machine
Crack Detected > Stop > Heal > Resume

1. Bot moves forward
2. If obstacle < 20cm, bot stops and turns
3. If tilt > 70°, buzzer ON, motor STOP
4. If crack detected (Resistance > 1000 Ohm), bot stops
5. Servo dispenses Galinstan, waits 5 sec
6. If resistance < 10 Ohm, healing confirmed, bot resumes

## Results
- Obstacle Stop: < 20 cm
- Fall Detection: Tilt > 70°
- Response Time: < 1 sec
- Validated in Wokwi Simulation + Hardware

## My Contribution
Designed circuit, wrote firmware, implemented state machine, tested and debugged hardware.

## How to Run
1. Open code/GaHeal_Bot.ino in Arduino IDE
2. Select Board: ESP32 Dev Module
3. Upload and open Serial Monitor at 115200 baud

  
