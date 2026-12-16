# Smart Blind Stick

An ATmega32-based smart walking stick for visually impaired people using ultrasonic distance detection and an audio alert system.

## Project Overview

The Smart Blind Stick is an assistive technology project designed to help visually impaired people detect nearby obstacles while walking.

The system uses an HC-SR04 ultrasonic sensor to measure the distance between the stick and surrounding obstacles. The ATmega32 microcontroller processes the distance measurements and controls a passive buzzer to generate audio alerts.

## Hardware Components

- ATmega32 Microcontroller
- HC-SR04 Ultrasonic Sensor
- Passive Buzzer (3-pin)
- 9V Battery
- 5V Voltage Regulator
- Resistors and Capacitors

## Features

- Real-time obstacle detection.
- Ultrasonic distance measurement.
- Distance-based audio alerts.
- Embedded C programming.
- ATmega32 microcontroller implementation.

## Working Principle

1. The ultrasonic sensor sends ultrasonic waves.
2. The sensor receives the reflected waves from obstacles.
3. The ATmega32 calculates the distance.
4. The buzzer generates alerts depending on the detected distance.

## Distance Detection Levels

| Distance | Buzzer Behavior |
|---|---|
| More than 100 cm | No alert |
| 51–100 cm | Slow alert |
| 21–50 cm | Medium alert |
| 1–20 cm | Fast alert |

## Source Code

The project source code is written in C using Microchip Studio / AVR-GCC.

## Project Images

Project photos and circuit connections will be added here.

## Author

**Mohamed Saied Ismail**

Communication and Electronics Engineering

## Disclaimer

This project is an educational prototype and is not a replacement for a traditional mobility cane or established mobility aids.
