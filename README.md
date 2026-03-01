# Lab 3: Buttons and Switches - STM32 Microcontroller
---

## 1. Objectives
* Learn how to organize STM32 projects by adding new `.c` source and `.h` header files.
* Interface with digital inputs and display values to LEDs using timer interrupts.
* Implement software-based debouncing techniques for mechanical buttons.
* Design and implement a Finite State Machine (FSM) within a microcontroller environment.

## 2. Technical Overview

### 2.1. Pull-up Resistors
* **Function:** Used to ensure a reliable logic level when a switch is open.
* **Logic:** For active-low buttons, an internal or external resistor "pulls up" the pin to the supply voltage (typically 3.3V), reading logic '1' when released and '0' when pressed.

### 2.2. Software Debouncing
* **The Problem:** Mechanical contacts bounce repeatedly for a short period (typically < 10ms) when toggled.
* **The Solution:** Establish a minimum time criterion ($N$) for a valid press.
* **Timing Requirements:** The sampling rate $N$ should satisfy $10ms < N \le 50ms$ to ignore bounces while maintaining a responsive user interface.

### 2.3. Input-Output Processing Pattern
* The system utilizes a **Driver-Buffer** architecture.
* **Input Driver:** Reads hardware status and stores it in an input buffer.
* **Processing:** The main logic (FSM) processes buffer data and updates an output buffer.
* **Output Driver:** Transfers data from the output buffer to the hardware (LEDs/LCD).

## 3. Practical Project: Traffic Light System
The lab requires building a crossroad traffic light application with the following specifications:
* **Hardware:** 12 LEDs (4 Red, 4 Amber, 4 Green) and 4 seven-segment displays.
* **Control:** 3 buttons used for mode selection, time modification, and setting values.
* **Operating Modes:**
    * **Mode 1:** Normal traffic light operation.
    * **Mode 2:** Modify Red LED duration (1–99s); Red LEDs blink at 2Hz.
    * **Mode 3:** Modify Amber LED duration; Amber LEDs blink at 2Hz.
    * **Mode 4:** Modify Green LED duration; Green LEDs blink at 2Hz.

## 4. Exercise List
* **Ex 1:** Sketch the FSM logic.
* **Ex 2:** Design the Proteus schematic.
* **Ex 3:** Create the STM32 project with a 10ms timer interrupt.
* **Ex 4:** Optimize timer parameters for independent LED blinking.
* **Ex 5 - 9:** Implement debouncing, mode switching, seven-segment display logic, and time adjustment for each color.
* **Ex 10:** Final integration, video demonstration, and report submission.
