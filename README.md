# mct-423-two-arduino-push-button-led-control
# Two Arduino Push Button and LED Control System

## Project Overview

This project focuses on the design and implementation of a two-Arduino communication system using two Arduino Uno boards, four push buttons and four LEDs.

The system uses serial communication to establish communication between the two Arduino boards. The first Arduino serves as the input controller, receiving signals from four push buttons and transmitting corresponding commands to the second Arduino. The second Arduino processes the received commands and controls the four LEDs according to a predefined truth table.

## Project Functionality

The system has four push buttons, each assigned a specific function:

- **Button 1:** Turns ON all four LEDs simultaneously.
- **Button 2:** Turns ON only the red and blue LEDs.
- **Button 3:** Turns ON only the green and yellow LEDs.
- **Button 4:** Turns OFF all four LEDs.

## Components Used

- 2 × Arduino Uno boards
- 4 × Push buttons
- 4 × LEDs (Green, Red, Yellow and Blue)
- 4 × Current-limiting resistors
- Jumper wires
- Breadboard
- USB cables

## Technologies Used

- Arduino C/C++ programming
- Arduino IDE
- Serial Communication (UART)
- Digital Input and Output
- Wokwi Simulator

## Learning Objectives

This project demonstrates practical applications of:

1. Arduino microcontroller programming.
2. Communication between two microcontrollers.
3. Serial data transmission and reception.
4. Push button interfacing.
5. LED control using digital output pins.
6. Implementation of digital logic using a truth table.

## Expected Outcome

The expected result is a functional electronic control system in which four push buttons send commands from one Arduino Uno to another, allowing the receiving Arduino to control four LEDs according to the specified truth table.

## Project Purpose

This project was developed as an academic practical exercise to improve understanding of embedded systems, microcontroller communication, electronic circuit interfacing and digital logic implementation.

Implemented UART serial communication between two Arduino Uno microcontrollers simulated in Tinkercad:

- Added transmitter firmware (pins 10–13) using INPUT_PULLUP to read 4 pushbuttons and transmit ASCII control commands ('1'–'4', '0') at 9600 baud.
- Added receiver firmware (pins 10–13) to decode incoming serial bytes and trigger distinct LED combinations across Red, Blue, Yellow, and Green LEDs.
- Configured cross-wired TX/RX lines with a shared common ground (GND).
- Included the technical lab report documentation.
