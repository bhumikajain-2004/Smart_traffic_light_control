# Smart Traffic Light Control System Using ESP32

## Internship Details

**Company:** CodTech IT Solutions
**Intern Name:** Bhumika Dipak Ijare
**Intern ID:** CITS3830
**Domain:** Embedded Systems

## Project Overview

This project demonstrates the implementation of a Smart Traffic Light Control System using an ESP32 microcontroller and three LEDs representing Red, Yellow, and Green traffic signals. The system automatically controls the sequence of traffic lights and simulates the operation of a real-world traffic signal.

The project was developed and simulated using the Wokwi Simulator and serves as a beginner-friendly embedded systems application for understanding GPIO control and timing operations in ESP32.

## Project Screenshot

**Project Screenshot**

![Project Screenshot](screenshot1.png)

## Components Required

* ESP32 DevKit V1
* Red LED
* Yellow LED
* Green LED
* 220Ω Resistors (3)
* Jumper Wires

## Circuit Connections

| LED        | ESP32 GPIO Pin |
| ---------- | -------------- |
| Red LED    | GPIO 25        |
| Yellow LED | GPIO 26        |
| Green LED  | GPIO 27        |

## Working Principle

The ESP32 controls three LEDs to simulate a traffic light system.

1. The Red LED turns ON for 5 seconds while the other LEDs remain OFF.
2. The Yellow LED turns ON for 2 seconds indicating a transition.
3. The Green LED turns ON for 5 seconds allowing traffic movement.
4. The Yellow LED turns ON again for 2 seconds before returning to the Red signal.
5. This sequence repeats continuously.

The timing is controlled using software delays programmed in the ESP32.

## Output Sequence

RED → YELLOW → GREEN → YELLOW → RED

### Example Timing

* Red Light: 5 Seconds
* Yellow Light: 2 Seconds
* Green Light: 5 Seconds
* Yellow Light: 2 Seconds

## Features

* Automatic Traffic Light Control
* ESP32-Based Implementation
* Simple and Cost-Effective Design
* Continuous Signal Operation
* Easy to Understand and Modify
* Wokwi Simulation Support

## Applications

* Traffic Signal Demonstration Systems
* Smart City Projects
* Embedded Systems Learning
* Educational Laboratory Experiments
* IoT and Automation Projects

## Software Used

* Arduino IDE
* Wokwi Simulator
* GitHub

## Source Code

The ESP32 program controls the Red, Yellow, and Green LEDs using GPIO pins and predefined timing delays to simulate a traffic signal system.

## Future Enhancements

* Vehicle Density Detection using Sensors
* Emergency Vehicle Priority System
* Pedestrian Crossing Control
* IoT-Based Remote Monitoring
* Adaptive Traffic Signal Timing
* Solar-Powered Traffic Signal System

## Repository Structure

Smart_Traffic_Light_System/

├── sketch.ino
├── diagram.json
├── README.md
└── screenshot.png

## Author

**Bhumika Dipak Ijare**
Electronics and Communication Engineering

## Acknowledgement

This project was completed as part of the CodTech IT Solutions Internship Program under the Embedded Systems domain.
