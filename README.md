# Project Overview
Modern vehicles use multiple Electronic Control Units (ECUs) connected through the CAN Bus for reliable and real-time communication.

This project demonstrates a simplified automotive dashboard system consisting of:
# ECU1 → Reads and transmits:
Vehicle Speed
Gear Position
# ECU2 → Reads and transmits:
Engine RPM
Indicator Status
# Dashboard Node → Receives CAN messages and displays:
Speed
Gear
RPM
Indicator Direction

# The project is implemented using:
PIC18F4580
Embedded C
MPLAB X IDE
XC8 Compiler

# System Architecture
                    ┌──────────────────────┐
                    │      ECU1 Node       │
                    │  (Speed + Gear ECU)  │
                    └──────────┬───────────┘
                               │
                               │ CAN BUS
                               ▼
 ┌────────────────────────────────────────────────────────┐
 │                                                        │
 │                CAN-Based Automotive Network            │
 │                                                        │
 └────────────────────────────────────────────────────────┘
                               ▲
                               │
                               │ CAN BUS
                    ┌──────────┴───────────┐
                    │      ECU2 Node       │
                    │  (RPM + Indicator)   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Dashboard Display  │
                    │     CLCD + LEDs      │
                    └──────────────────────┘

# Features
✅ Speed Monitoring
Reads ADC value from potentiometer
Converts ADC value into vehicle speed
Sends speed data through CAN bus
Displays speed on CLCD

✅ Gear Position Display
Gear selection using digital keypad
Supports:
Neutral
G1 to G5
Reverse
Collision Mode

Uses a 2D global array for gear strings:
      **const char gear_str[8][3] =
      {
          "GN","G1","G2","G3",
          "G4","G5","GR","_C"
      };**
      
✅ RPM Monitoring
Reads ADC value
Converts ADC into RPM value
Displays RPM on dashboard

✅ Indicator System
Supports:
Left Indicator
Right Indicator
Hazard Indicator
Indicator OFF
Includes:
LED blinking using Timer0 Interrupt
Direction symbols on CLCD

✅ CAN Bus Communication
Real-time ECU communication
Message-based data transfer
Standard 11-bit CAN Identifier

# Concepts Used
CAN Protocol
ECU communication protocol
ECAN Module

# PIC18F4580 CAN peripheral :
ADC
Analog to digital conversion
Digital Keypad
Gear & indicator input
CLCD
16×2 display interfacing
Timer Interrupt
Indicator blinking
Embedded C
Register-level programming

# Project Structure
CAN-Based-Automotive-Dashboard/
│
├── ECU1/
│   ├── ecu1_main.c
│   ├── ecu1_sensor.c
│   ├── adc.c
│   ├── can.c
│   └── digital_keypad.c
│
├── ECU2/
│   ├── ecu2_main.c
│   ├── ecu2_sensor.c
│   ├── adc.c
│   ├── can.c
│   └── digital_keypad.c
│
├── Dashboard/
│   ├── main.c
│   ├── message_handler.c
│   ├── clcd.c
│   ├── timer0.c
│   └── isr.c
│
├── include/
│   ├── adc.h
│   ├── can.h
│   ├── clcd.h
│   ├── msg_id.h
│   ├── ecu1_sensor.h
│   ├── ecu2_sensor.h
│   └── digital_keypad.h
│
└── README.md

# Hardware Components
PIC18F4580
Main Microcontroller
MCP2551
CAN Transceiver
16×2 CLCD
Display Module
Potentiometer
Speed/RPM Simulation
Digital Keypad
Gear & Indicator Input
LEDs
Indicator Blinking
Crystal Oscillato 20 MHz
Power Supply 5V

# CAN Message IDs
Data
Speed Data - 0x10 - 3 Bytes
Gear Data - 0x20 - 1 Byte
RPM Data - 0x30 - 4 Bytes
Indicator Data - 0x40 - 1 Byte

# Working Principle
ECU1
Reads speed from ADC
Reads gear position from keypad
Sends speed & gear via CAN

ECU2
Reads RPM from ADC
Reads indicator switch
Sends RPM & indicator data

Dashboard Node
Receives CAN messages
Identifies message ID
Displays corresponding data on CLCD
Controls indicator LEDs

# Build & Flash
Requirements
MPLAB X IDE
XC8 Compiler
PICkit Programmer
