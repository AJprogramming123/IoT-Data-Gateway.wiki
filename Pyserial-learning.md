
# Installation & Setup Guide

## Overview

This project demonstrates a **Python-based edge gateway** that reads real-time data from embedded devices (e.g., Arduino) over **serial communication**, parses it, and prepares it for secure cloud publishing (AWS IoT Core via MQTT over TLS).

---

## Prerequisites

Before you begin, make sure you have:

* **Python 3.8+** installed
* **Pip** (Python package manager)
* An **Arduino** or similar microcontroller connected via USB
* The correct **COM port** for your device (Windows) or `/dev/ttyUSBx` (Linux/macOS)

---

## Installation

Install the `pyserial` package, which allows Python to communicate with serial ports:

```bash
python -m pip install pyserial
```

Verify installation:

```bash
python -m serial.tools.list_ports
```

This command lists all available serial ports.
Use the correct port when configuring your Python script (e.g., `COM6` or `/dev/ttyUSB0`).

---

## Quick Start: Serial Communication Basics

**Example 1: Open and Write to Serial Port**

```python
import serial

# Open serial port at "9600,8,N,1", no timeout
ser = serial.Serial('/dev/ttyUSB0')

print(ser.name)        # Check which port was actually opened
ser.write(b'hello')    # Send a simple message
ser.close()            # Always close the port after use
```

**Example 2: Advanced Serial Configuration**

```python
import serial

# Open COM3 at 38400 baud, even parity, with RTS/CTS enabled
ser = serial.Serial('COM3', 38400, timeout=0, parity=serial.PARITY_EVEN, rtscts=True)

# Read all available lines from the buffer
s = ser.readlines()
```

**More Documentation:**
🔗 [[PySerial Short Introduction](https://pyserial.readthedocs.io/en/latest/shortintro.html)](https://pyserial.readthedocs.io/en/latest/shortintro.html)

### Recommended Functions to Explore

* `serial.Serial()` → Open a connection
* `readline()` → Read one line at a time
* `in_waiting` → Check available bytes in the buffer
* `timeout` → Set read timeout duration

---

## Project-Specific Implementation

This project uses `pyserial` and `json` to process structured sensor data from an Arduino device.
Each message from the Arduino is sent as a **JSON string** (e.g., `{"button":1,"state":"pressed"}`).

```python
import serial     # Library to talk to serial ports (USB, Arduino, etc.)
import time       # For timing delays
import json       # To parse JSON messages from Arduino

# --- Serial Setup ---
ser = serial.Serial('COM6', 9600, timeout=1)
# 'COM6' -> Replace with your Arduino's port
# 9600   -> Must match Serial.begin(9600) in your Arduino code
# timeout=1 -> Wait up to 1 second for incoming data

time.sleep(2)  # Give Arduino time to reset (critical on initial connection)

# --- Continuous Read Loop ---
while True:
    if ser.in_waiting > 0:  # Only read if data is available
        line = ser.readline().decode('utf-8').strip()
        # Reads one line (up to '\n'), converts from bytes → string, removes extra spaces/newlines

        if line:
            print(line)  # Display raw data for debugging
            try:
                data = json.loads(line)  # Parse JSON to Python dictionary
                print(f"Button {data['button']} is {data['state']}")
            except json.JSONDecodeError:
                print("Received malformed JSON:", line)
```

---

## Workflow Summary

1. **Arduino** sends structured JSON data via `Serial.println()`.
2. **Python (PySerial)** reads and decodes messages in real-time.
3. Data is parsed using **JSON** for machine-readability.
4. In future steps, parsed data is sent securely to **AWS IoT Core** via **MQTT over TLS**.

---

## 🔍 Next Steps

* Integrate with **AWS IoT Core** using `paho-mqtt`
* Implement **TLS encryption** for MQTT
* Build **bidirectional control** (AWS → Arduino)
