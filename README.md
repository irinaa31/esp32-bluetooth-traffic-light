# Bluetooth Controlled Traffic Light – ESP32

## Overview
This project simulates a traffic light system controlled via Bluetooth communication using an ESP32 microcontroller.

## Features
- Bluetooth command control
- LED-based traffic light simulation
- 2-digit 7-segment display multiplexing
- Real-time hardware control

## Technologies Used
- ESP32
- Embedded C / Arduino
- BluetoothSerial
- GPIO control

## How It Works
The system receives commands via Bluetooth. When the "VERDE" command is received, the traffic light changes state and the 7-segment display activates to simulate a countdown.

## Team Project
This project was developed as part of a university team assignment.
My contribution focused on:
- Bluetooth communication logic
- Command parsing implementation
- LED state management
