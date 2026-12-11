# CAN-Based Automotive Dashboard System

## 📌 Project Overview

The CAN-Based Automotive Dashboard System is an embedded systems project that demonstrates communication between multiple Electronic Control Units (ECUs) using the Controller Area Network (CAN) protocol.

The system uses three PIC18F4580 microcontrollers to handle different automotive dashboard functionalities, including vehicle speed, gear selection, engine RPM, and turn indicators.

The ECUs communicate through the CAN bus, enabling data exchange between different modules.

## 🎯 Project Objectives

- Understand CAN protocol and inter-ECU communication.
- Implement data transmission and reception using CAN.
- Interface ADC, switches, CLCD, and SSD displays with PIC microcontrollers.
- Simulate essential automotive dashboard functionalities.

## 🛠️ Technologies & Tools

- **Microcontroller:** PIC18F4580
- **Programming Language:** Embedded C
- **Communication Protocol:** CAN (Controller Area Network)
- **IDE:** MPLAB X IDE
- **Compiler:** XC8
- **Peripherals:** ADC, CLCD, SSD, Matrix Keypad, Digital Keypad
- **Hardware:** PIC Development Boards

## 🏗️ System Architecture

The project consists of three ECUs:

### ECU 1 – Speed and Gear Control
- Reads analog input through ADC to calculate vehicle speed.
- Detects gear selection using matrix keypad switches.
- Transmits speed and gear information through CAN communication.

### ECU 2 – RPM and Indicator Control
- Reads analog input through ADC to calculate engine RPM.
- Controls left and right turn indicators using digital keypad switches.
- Displays RPM using a seven-segment display.
- Communicates dashboard information through the CAN protocol.

### ECU 3 – Dashboard Display
- Receives CAN messages from other ECUs.
- Identifies received messages using CAN message IDs.
- Displays gear, speed, RPM, and indicator information on the CLCD.

## 🔄 CAN Message IDs

| Message | CAN Message ID |
|---|---|
| Speed | 0x10 |
| Gear | 0x20 |
| RPM | 0x30 |
| Engine Temperature | 0x40 |
| Indicator | 0x50 |

## ⚙️ Working Principle

1. ECU 1 reads the analog input and calculates vehicle speed.
2. Gear selection is detected through keypad input.
3. ECU 2 calculates engine RPM using ADC values.
4. Turn indicator operations are controlled through digital switches.
5. CAN communication is used to exchange information between ECUs.
6. ECU 3 receives CAN messages and displays the corresponding dashboard information.

## 📂 Project Structure

```text
CAN-Based-Automotive-Dashboard/
│
├── dashboard_EC1.X/
│   ├── main.c
│   ├── can.c
│   ├── can.h
│   ├── adc.c
│   ├── adc.h
│   ├── clcd.c
│   ├── clcd.h
│   ├── matrix_keypad.c
│   └── msg_id.h
│
├── dashboard_ECU2.X/
│   ├── main.c
│   ├── can.c
│   ├── adc.c
│   ├── clcd.c
│   ├── matrix_keypad.c
│   ├── ssd_display.c
│   └── msg_id.h
│
└── dashboard_ECU3.X/
    ├── main_1.c
    ├── can_1.c
    ├── can_1.h
    ├── clcd.c
    └── msg_id_1.h
```

## 🚀 How to Run

1. Clone or download this repository.
2. Open the required ECU project in MPLAB X IDE.
3. Configure the PIC18F4580 microcontroller.
4. Build the project using the XC8 compiler.
5. Program the generated HEX file into the respective PIC microcontroller.
6. Connect the ECUs through the CAN communication network.
7. Power on the boards and observe the dashboard operations.

## 📚 Key Learnings

- Practical implementation of CAN communication.
- Understanding multi-ECU architecture.
- ADC interfacing and analog value conversion.
- Embedded C programming using PIC18F4580.
- Interfacing LCD, SSD, and keypad peripherals.
- CAN message transmission and reception.

## 👨‍💻 Author

**Shareef Sab**

Electronics and Communication Engineering

**Areas of Interest:** Embedded Systems | Automotive Electronics | Firmware Development
