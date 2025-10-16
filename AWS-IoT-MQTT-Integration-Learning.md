# AWS IoT Core + MQTT + Python Gateway (Arduino Integration)

> Comprehensive documentation and learning notes for building an IoT pipeline:
> **[Arduino] → [Python Gateway (Serial → MQTT)] → [AWS IoT Core] → [AWS IoT Rule] → [Database + Dashboard]**

---

## Overview

**AWS IoT Core** enables secure, two-way communication between connected devices (like microcontrollers, sensors, or gateways) and AWS Cloud services.

It supports **multiple communication protocols**, optimized for IoT device constraints:

| Protocol          | Description                            | Use Case                          |
| ----------------- | -------------------------------------- | --------------------------------- |
| **MQTT**          | Lightweight pub/sub messaging protocol | Ideal for constrained IoT devices |
| **MQTT over WSS** | MQTT over WebSocket Secure             | Used for web-based clients        |
| **HTTP**          | REST-style communication               | One-way data send (not real-time) |

**Official Docs:**

* AWS IoT Developer Guide: [https://docs.aws.amazon.com/iot](https://docs.aws.amazon.com/iot)
* MQTT Protocol Reference: [https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk)
* AWS IoT Python SDK (v2): [https://github.com/aws/aws-iot-device-sdk-python-v2](https://github.com/aws/aws-iot-device-sdk-python-v2)

---

## Core Concepts

### MQTT — Message Queuing Telemetry Transport

MQTT is the **backbone** of most IoT systems due to its small data footprint and pub/sub model.

**Key Roles:**

* **Client:** Your device or script (e.g., Arduino or Python)
* **Broker:** Middleman (e.g., AWS IoT Core or Mosquitto)
* **Topic:** Named communication channel (`sensors/temp`, `arduino/buttons`)

### How Communication Works

1. Device **subscribes** to a topic (e.g. `arduino/buttons`)
2. Another device or script **publishes** to that topic
3. The **broker** routes messages to all subscribers
4. Each subscriber’s `on_message()` callback automatically executes

---

## MQTT Sessions & Clean Sessions

A **Session** keeps track of:

* Subscribed topics
* Undelivered (pending) messages
* QoS (Quality of Service) level per topic

```python
client.connect(broker, port, keepalive, clean_session=True)
```

| Option                | Behavior                                                      |
| --------------------- | ------------------------------------------------------------- |
| `clean_session=True`  | Starts fresh each time (no remembered subscriptions/messages) |
| `clean_session=False` | Broker keeps session even if disconnected                     |

*Note:* Paho MQTT doesn’t persist sessions across restarts — it only works per active connection.

---

## MQTT Callbacks

A **callback** is a function that runs automatically when an event occurs.

### Common MQTT Callbacks

| Callback          | Trigger Event                          | Description                            |
| ----------------- | -------------------------------------- | -------------------------------------- |
| `on_connect()`    | When the client connects to the broker | Used to subscribe or print status      |
| `on_message()`    | When a message arrives                 | Handles incoming topic messages        |
| `on_disconnect()` | When disconnected                      | Graceful cleanup or reconnection logic |

**Example:**

```python
def on_connect(client, userdata, flags, reason_code, properties=None):
    print(f"Connected with result code {reason_code}")
    client.subscribe("sensors/temperature")
```

---

## AWS IoT Architecture Flow

```
[Arduino] → [Python Gateway (Serial → MQTT)] → [AWS IoT Core]
                                           ↓
                                 [IoT Rules Engine]
                                           ↓
                              [AWS Lambda / DynamoDB / Dashboard]
```

* **Arduino**: Reads sensor/button data → sends JSON over Serial
* **Python Gateway**: Reads from Serial, publishes to AWS IoT topic
* **AWS IoT Core**: Manages MQTT broker + device security
* **IoT Rules**: Route incoming data to AWS services (Lambda, DynamoDB, SNS, etc.)

---

## AWS IoT Device Setup (One-Time Configuration)

1. **Create a Thing** in the AWS IoT Console

   * Go to **AWS IoT Core → Manage → Things → Create Thing**

2. **Download Credentials:**

   * `AmazonRootCA1.pem`
   * Device certificate: `certificate.pem.crt`
   * Private key: `private.pem.key`

3. **Create and Attach Policy**
   Allow connect, publish, subscribe to your topics:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Action": [
         "iot:Connect",
         "iot:Publish",
         "iot:Subscribe",
         "iot:Receive"
       ],
       "Resource": "*"
     }]
   }
   ```

4. **Attach Policy + Certificate** to your Thing

---

## Python Gateway — Serial → MQTT (AWS IoT)

### Purpose:

Acts as a bridge between **Arduino** (via Serial) and **AWS IoT Core** (via MQTT/TLS).

---

### Requirements

Install dependencies:

```bash
pip install paho-mqtt pyserial
```

---

### Full Script

```python
import serial
import time
import json
import ssl
from paho.mqtt import client as mqtt

# AWS IoT Core settings
AWS_IOT_ENDPOINT = "YOUR_ENDPOINT-ats.iot.YOUR_REGION.amazonaws.com"
THING_NAME = "ArduinoGateway"
PORT = 8883
TOPIC = "arduino/buttons"

CA_PATH = "path/to/AmazonRootCA1.pem"
CERT_PATH = "path/to/certificate.pem.crt"
KEY_PATH = "path/to/private.pem.key"

#----------------------------------------------------------#
# Create Serial connection
ser = serial.Serial('COM6', 9600, timeout=1)
time.sleep(2)

#----------------------------------------------------------#
# MQTT callbacks
def on_connect(client, userdata, flags, rc, properties=None):
    print(f"Connected to AWS IoT with result code {rc}")
    client.subscribe(TOPIC)

def on_message(client, userdata, msg):
    print(f"Received: {msg.topic} -> {msg.payload.decode()}")

#-----------------------------------------------------------#
# Configure MQTT client for TLS
client = mqtt.Client(client_id=THING_NAME, protocol=mqtt.MQTTv311)
client.tls_set(ca_certs=CA_PATH, certfile=CERT_PATH, keyfile=KEY_PATH, tls_version=ssl.PROTOCOL_TLSv1_2)

client.on_connect = on_connect
client.on_message = on_message

#-----------------------------------------------------------#
print("Connecting to AWS IoT Core...")
client.connect(AWS_IOT_ENDPOINT, PORT, keepalive=60)
client.loop_start()

#-----------------------------------------------------------#
# Main loop
while True:
    if ser.in_waiting > 0:
        line = ser.readline().decode('utf-8').strip()
        if line:
            try:
                data = json.loads(line)
                print("Publishing:", data)
                client.publish(TOPIC, json.dumps(data))
            except json.JSONDecodeError:
                print("Malformed JSON:", line)
```

---

## What Happens Behind the Scenes

1. **Serial data** arrives from Arduino (e.g., `{"button": 1, "state": "pressed"}`)
2. **Python Gateway** decodes JSON → publishes to AWS topic
3. **AWS IoT Core** authenticates via certificate (TLS 1.2)
4. **Message** is routed via AWS IoT Rules to other AWS services (database, dashboards, etc.)

---

## For Testing / Prototyping

If you’re not using AWS SDK yet, you can also test with **Paho MQTT** (same protocol).

* Docs: [https://pypi.org/project/paho-mqtt/#getting-started](https://pypi.org/project/paho-mqtt/#getting-started)
* Works great for **local brokers** like Mosquitto or **temporary tests** before AWS integration.

---

## 🔍 Next Steps (Future Expansion)

* [ ] Add **AWS IoT Rule** to forward messages → DynamoDB or Lambda
* [ ] Visualize in **AWS QuickSight** or **Grafana Cloud**
* [ ] Implement **QoS 1** for guaranteed delivery
* [ ] Add **offline buffer** (store messages if no Internet)
* [ ] Implement **AWS IoT Device Shadow** for device state persistence
* [ ] Expand with **multiple sensors** or **ESP32 Wi-Fi MQTT**

---

Would you like me to add an **“Arduino side code”** section next (showing how to send button JSON via Serial to this Python gateway)?
That would complete the end-to-end pipeline for your notes.
