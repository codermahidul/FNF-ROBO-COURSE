# FNF ROBO — PROJECT OVERVIEW

## Project 01: LED Blinking with Arduino

**Project ID:** FNFROBO_M06_P01  
**Module:** Module 06 — Robotics Projects  
**Project Name:** LED Blinking with Arduino  
**Difficulty Level:** Beginner  
**Category:** Electronics & Arduino Programming  
**Controller Board:** Arduino Uno R3  
**Programming Language:** C/C++  
**Project Status:** In Progress  
**Brand:** FNF ROBO  
**Tagline:** BUILD. CODE. CREATE.

---

## 1. Project Introduction

LED Blinking with Arduino is a beginner-level electronics and programming project designed to introduce students to microcontroller-based hardware control.

In this project, students will connect an LED to an Arduino Uno and write a program that repeatedly turns the LED ON and OFF at a defined time interval.

Through this simple experiment, students will understand how software instructions control physical electronic components.

This project establishes the foundation for understanding digital output, GPIO pins, basic circuit connections, and embedded programming.

## 2. Project Objectives

The primary objective is to help beginners understand the relationship between programming instructions and electronic hardware.

After completing this project, students should be able to:

1. Understand the basic working principle of an LED.
2. Identify LED Anode and Cathode.
3. Understand the purpose of a current-limiting resistor.
4. Understand Arduino Uno and its digital GPIO pins.
5. Understand Digital HIGH and LOW signals.
6. Configure an Arduino pin as OUTPUT.
7. Use `pinMode()` and `digitalWrite()`.
8. Understand the `setup()` and `loop()` functions.
9. Control LED blinking intervals using `delay()`.
10. Build and test a basic electronic circuit.
11. Upload a program using Arduino IDE.
12. Identify and troubleshoot common circuit and programming errors.

## 3. Project Description

The Arduino Uno controls an LED through one of its digital output pins.

When the Arduino sends a HIGH signal, current flows through the LED circuit and the LED illuminates.

When the Arduino sends a LOW signal, the LED turns OFF.

The program repeats this process continuously, producing a blinking effect.

Students will first test the project using an online simulator and then build the same circuit using physical hardware.

## 4. Working Principle

The project follows a simple sequence:

1. Arduino initializes the selected GPIO pin as OUTPUT.
2. Arduino sets the output pin to HIGH.
3. The LED turns ON.
4. Arduino waits for a specified duration.
5. Arduino sets the output pin to LOW.
6. The LED turns OFF.
7. Arduino waits again.
8. The process repeats continuously inside the `loop()` function.

**System Flow:**

Arduino Program → Digital Output → LED Circuit → Light ON/OFF

## 5. Required Components

| Component | Quantity |
|---|---:|
| Arduino Uno R3 | 1 |
| LED | 1 |
| 220Ω Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |

## 6. Hardware Configuration

**Controller:** Arduino Uno R3

**Output Pin:** Digital Pin 13

**Circuit Connection:**

- Arduino Digital Pin 13 → 220Ω Resistor → LED Anode
- LED Cathode → Arduino GND

A current-limiting resistor must be used to keep LED current within a safe operating range.

The Arduino Uno's built-in LED on Pin 13 may also be used for the initial demonstration.

## 7. Software Requirements

- Arduino IDE
- Arduino Uno Board Package
- USB Driver, if required
- Wokwi Simulator
- Tinkercad Circuits

## 8. Programming Concepts

This project introduces the following programming concepts:

- Preprocessor directives: `#define`
- Constants and pin definitions
- `setup()` function
- `loop()` function
- `pinMode()`
- `digitalWrite()`
- `HIGH` and `LOW`
- `delay()`
- Basic program execution flow

## 9. Project Experiments

**Experiment 01:** Basic LED Blinking

- ON: 1000 milliseconds
- OFF: 1000 milliseconds

**Experiment 02:** Fast LED Blinking

- ON: 100 milliseconds
- OFF: 100 milliseconds

**Experiment 03:** Slow LED Blinking

- ON: 2000 milliseconds
- OFF: 500 milliseconds

**Experiment 04:** Built-in LED vs External LED

Compare the Arduino's built-in LED with an externally connected LED.

## 10. Simulation and Hardware Testing

The project will be developed and tested in two environments.

**Simulation Testing:**
- Create the circuit in Wokwi.
- Upload the Arduino code.
- Run the simulation.
- Observe LED behavior.
- Modify timing values and compare results.

**Physical Hardware Testing:**
- Assemble the circuit.
- Verify LED polarity.
- Check resistor placement.
- Upload the program.
- Observe actual LED behavior.
- Compare simulation and physical results.

Simulation results and physical hardware results must be documented separately.

## 11. Expected Outcome

After successful completion:

- The LED should turn ON and OFF continuously.
- Blinking intervals should change according to programmed values.
- Students should understand basic digital output control.
- Students should be able to build the circuit independently.
- Students should be able to modify the program and create different blinking patterns.

## 12. Common Troubleshooting Areas

- Incorrect LED polarity.
- Missing or incorrectly connected resistor.
- Incorrect GPIO pin selection.
- Loose breadboard connections.
- Incorrect board or port selection.
- Programming or uploading errors.
- Incorrect delay values.

## 13. Learning Challenges

Students will complete the following challenges:

1. Create a blinking pattern with a 500ms ON and 2000ms OFF interval.
2. Create a fast blinking pattern.
3. Connect three LEDs and create a custom blinking sequence.
4. Explain why a resistor is required in the LED circuit.
5. Explain what happens when `HIGH` is changed to `LOW`.

## 14. Project Deliverables

The completed project should contain:

- Project Overview Document
- Learning Objectives
- Technical Research Notes
- Component List and Datasheets
- Circuit Diagram
- Wiring Guide
- Wokwi Simulation
- Tinkercad Simulation, where applicable
- Tested Arduino Source Code
- Physical Hardware Photos
- Testing and Debugging Report
- Video Lessons
- Project Manual PDF
- Student Resources
- Quiz and Assignments

## 15. Project Completion Criteria

The project will be considered complete only when:

- The circuit has been verified.
- The code has been tested successfully.
- Simulation has been documented.
- Physical hardware has been tested.
- Technical explanations have been reviewed.
- Video lessons have been recorded and checked.
- Project documentation is complete.
- Student resources are ready.
- Final technical approval has been granted.

---

**Prepared by:** FNF ROBO  
**Course:** Beginner Robotics Course  
**Project:** 01 — LED Blinking with Arduino  
**Tagline:** BUILD. CODE. CREATE.