<html>
<body>
<hr>
<pre><code class="language-markdown"># AWS IoT Core - MQTT Integration (Complete Guide)

&gt; **Reference Version:** AWS IoT Core MQTT Integration using Paho MQTT and AWS IoT Device SDK  
&gt; **Last Updated:** October 2025  
&gt; **Main Documentation:** [AWS IoT Developer Guide - MQTT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk)

---

## Overview

**AWS IoT Core** provides managed cloud services that connect IoT devices to other devices and AWS services.  
It acts as a **secure MQTT broker** for your IoT network — handling message routing, authentication, and data integration with other AWS resources.

**Official Documentation:**  
- [AWS IoT Developer Guide](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)

---

## Supported Protocols

AWS IoT Core supports several IoT communication protocols optimized for low power and bandwidth.

| Protocol | Description | Typical Use Case |
|-----------|--------------|------------------|
| **MQTT** | Lightweight, publish/subscribe protocol | IoT telemetry and event messages |
| **MQTT over WSS** | MQTT tunneled over secure WebSockets | Browser or web-based clients |
| **HTTPS** | RESTful API interface | Command-based operations or infrequent updates |

**More Info:**  
- [MQTT Protocol - AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)  
- [MQTT over WebSocket](https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html#mqtt-wss)

---

## Authentication and Device SDKs

AWS IoT Core requires **mutual TLS (X.509 certificates)** for authentication.

**Important Notes:**
- Every device must have a unique **Client ID**
- Secure communication over **TLS (port 8883)** or **WebSocket (port 443)**
- Certificates managed via:  
  `AWS IoT Console → Security → Certificates`

**Documentation:**  
- [Authentication in AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/iot-security-identity.html)  
- [AWS IoT Device SDKs](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sdks.html)

---

## AWS IoT Device SDK vs Paho MQTT

| Library | Description | Ideal For |
|----------|--------------|-----------|
| **AWS IoT Device SDK (Python v2)** | Full-featured AWS SDK with MQTT5 support | Production applications |
| **Paho MQTT** | Lightweight MQTT client | Local testing and gateway scripts |

**References:**
- [AWS IoT Device SDK for Python v2 (GitHub)](https://github.com/aws/aws-iot-device-sdk-python-v2)  
- [Paho MQTT (PyPI)](https://pypi.org/project/paho-mqtt/#getting-started)  
- [Paho MQTT (GitHub)](https://github.com/eclipse/paho.mqtt.python)

---

## MQTT Basics

MQTT uses a **publish-subscribe** model:

| Term | Description |
|------|--------------|
| **Client** | Your device or app |
| **Broker** | Message router (AWS IoT Core) |
| **Topic** | A “channel” for messages |
| **QoS** | Quality of Service level (0, 1, or 2) |

[MQTT Concepts - AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-topics)

---

## Sessions in MQTT

A **session** tracks:
- Subscribed topics  
- Pending messages (if QoS &gt; 0)  
- Session state after disconnect  

### Clean Session
```python
client.connect(broker, port, keepalive, clean_session=True)
</code></pre>

Option | Description
-- | --
True | New session each time (no message persistence)
False | Attempt to retain subscriptions and QoS messages


<hr>
<h2>Additional References</h2>
<ul>
<li>
<p><a href="https://docs.aws.amazon.com/iot/latest/developerguide/index.html">AWS IoT Core Developer Guide</a></p>
</li>
<li>
<p><a href="https://aws.github.io/aws-iot-device-sdk-python-v2/">AWS IoT Python SDK API Reference</a></p>
</li>
<li>
<p><a href="https://mqtt.org/documentation">MQTT.org Documentation</a></p>
</li>
<li>
<p><a href="https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php">Eclipse Paho Python Client Docs</a></p>
</li>
</ul>
<hr>
<h3>License</h3>
<p>© 2025 — Educational use and documentation reference only.</p>
<pre><code>
---

Would you like me to clean this even further (like an official AWS-style **developer README**) — meaning: automatic table of contents, consistent formatting, and section numbering (e.g., `1. Overview`, `2. Setup`, `3. Example Code`)? That format is ideal if you plan to publish this in your GitHub repo or portfolio.
</code></pre></body></html><!--EndFragment-->
</body>
</html>Got it — you want this written in **normal GitHub README.md format (Markdown)**, **not wiki-style HTML or sidebar files**.
So: one clean, structured `README.md` file you can drop straight into a GitHub repo — formatted like official documentation, fully Markdown-based, with links and code blocks rendered correctly.

Here’s your final version 👇

---

````markdown
# AWS IoT Core - MQTT Integration (Complete Guide)

> **Reference Version:** AWS IoT Core MQTT Integration using Paho MQTT and AWS IoT Device SDK  
> **Last Updated:** October 2025  
> **Main Documentation:** [AWS IoT Developer Guide - MQTT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk)

---

## Overview

**AWS IoT Core** provides managed cloud services that connect IoT devices to other devices and AWS services.  
It acts as a **secure MQTT broker** for your IoT network — handling message routing, authentication, and data integration with other AWS resources.

**Official Documentation:**  
- [AWS IoT Developer Guide](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)

---

## Supported Protocols

AWS IoT Core supports several IoT communication protocols optimized for low power and bandwidth.

| Protocol | Description | Typical Use Case |
|-----------|--------------|------------------|
| **MQTT** | Lightweight, publish/subscribe protocol | IoT telemetry and event messages |
| **MQTT over WSS** | MQTT tunneled over secure WebSockets | Browser or web-based clients |
| **HTTPS** | RESTful API interface | Command-based operations or infrequent updates |

**More Info:**  
- [MQTT Protocol - AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)  
- [MQTT over WebSocket](https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html#mqtt-wss)

---

## Authentication and Device SDKs

AWS IoT Core requires **mutual TLS (X.509 certificates)** for authentication.

✅ **Important Notes:**
- Every device must have a unique **Client ID**
- Secure communication over **TLS (port 8883)** or **WebSocket (port 443)**
- Certificates managed via:  
  `AWS IoT Console → Security → Certificates`

📘 **Documentation:**  
- [Authentication in AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/iot-security-identity.html)  
- [AWS IoT Device SDKs](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sdks.html)

---

## AWS IoT Device SDK vs Paho MQTT

| Library | Description | Ideal For |
|----------|--------------|-----------|
| **AWS IoT Device SDK (Python v2)** | Full-featured AWS SDK with MQTT5 support | Production applications |
| **Paho MQTT** | Lightweight MQTT client | Local testing and gateway scripts |

📘 **References:**
- [AWS IoT Device SDK for Python v2 (GitHub)](https://github.com/aws/aws-iot-device-sdk-python-v2)  
- [Paho MQTT (PyPI)](https://pypi.org/project/paho-mqtt/#getting-started)  
- [Paho MQTT (GitHub)](https://github.com/eclipse/paho.mqtt.python)

---

## MQTT Basics

MQTT uses a **publish-subscribe** model:

| Term | Description |
|------|--------------|
| **Client** | Your device or app |
| **Broker** | Message router (AWS IoT Core) |
| **Topic** | A “channel” for messages |
| **QoS** | Quality of Service level (0, 1, or 2) |

📘 [MQTT Concepts - AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-topics)

---

## Sessions in MQTT

A **session** tracks:
- Subscribed topics  
- Pending messages (if QoS > 0)  
- Session state after disconnect  

### Clean Session
```python
client.connect(broker, port, keepalive, clean_session=True)
````

| Option  | Description                                      |
| ------- | ------------------------------------------------ |
| `True`  | New session each time (no message persistence)   |
| `False` | Attempt to retain subscriptions and QoS messages |

📘 [[MQTT Session Persistence](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-session-persistence)](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-session-persistence)

---

## Callbacks Explained

Callbacks are **functions triggered automatically** when specific MQTT events occur.

### Example:

```python
def on_connect(client, userdata, flags, rc):
    print(f"Connected with result code {rc}")
    client.subscribe("$SYS/#")

def on_message(client, userdata, msg):
    print(f"Received: {msg.topic} → {msg.payload.decode()}")
```

| Callback        | Trigger                       | Purpose             |
| --------------- | ----------------------------- | ------------------- |
| `on_connect`    | Broker connection established | Subscribe to topics |
| `on_message`    | Message received              | Process data        |
| `on_disconnect` | Connection lost               | Reconnect handling  |

📘 [[Paho MQTT Callbacks](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php#callbacks)](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php#callbacks)

---

## Publish and Subscribe Flow

1. Device subscribes to a topic
2. Another client publishes to that topic
3. Broker routes message to all subscribers
4. `on_message()` executes automatically

### Example:

```python
client.publish("arduino/buttons", json.dumps({"button": "pressed"}))
```

📘 [[AWS IoT Topics & Message Broker](https://docs.aws.amazon.com/iot/latest/developerguide/topics.html)](https://docs.aws.amazon.com/iot/latest/developerguide/topics.html)

---

## AWS IoT Setup Steps

1. **Create a Thing**
   → AWS IoT Console → *Manage → Things → Create Thing*
2. **Download Certificates**

   * Private key
   * Public key
   * Device certificate
   * Amazon Root CA 1
3. **Create and Attach a Policy**

   * Allow `iot:Connect`, `iot:Publish`, `iot:Subscribe`, `iot:Receive`
4. **Locate Your Endpoint**
   → *Settings → Device data endpoint*

📘 [[Register a Thing](https://docs.aws.amazon.com/iot/latest/developerguide/register-device.html)](https://docs.aws.amazon.com/iot/latest/developerguide/register-device.html)
📘 [[AWS IoT Policies](https://docs.aws.amazon.com/iot/latest/developerguide/iot-policies.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-policies.html)

---

## Python Serial-to-MQTT Gateway Example

This script reads serial data (e.g., from Arduino) and publishes it to AWS IoT Core using MQTT over TLS.

```python
import serial
import time
import json
import ssl
from paho.mqtt import client as mqtt

AWS_IOT_ENDPOINT = "your-endpoint.amazonaws.com"
THING_NAME = "ArduinoGateway"
PORT = 8883
TOPIC = "arduino/buttons"

CA_PATH = "AmazonRootCA1.pem"
CERT_PATH = "certificate.pem.crt"
KEY_PATH = "private.pem.key"

ser = serial.Serial('COM6', 9600, timeout=1)
time.sleep(2)

def on_connect(client, userdata, flags, rc, properties=None):
    print(f"Connected to AWS IoT with result code {rc}")
    client.subscribe(TOPIC)

def on_message(client, userdata, msg):
    print(f"Received: {msg.topic} -> {msg.payload.decode()}")

client = mqtt.Client(client_id=THING_NAME, protocol=mqtt.MQTTv311)
client.tls_set(ca_certs=CA_PATH, certfile=CERT_PATH, keyfile=KEY_PATH, tls_version=ssl.PROTOCOL_TLSv1_2)
client.on_connect = on_connect
client.on_message = on_message

print("Connecting to AWS IoT Core...")
client.connect(AWS_IOT_ENDPOINT, PORT, keepalive=60)
client.loop_start()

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

📘 **Official AWS Example:**
[[PubSub Sample - AWS IoT Device SDK for Python v2](https://github.com/aws/aws-iot-device-sdk-python-v2/blob/main/samples/pubsub.py)](https://github.com/aws/aws-iot-device-sdk-python-v2/blob/main/samples/pubsub.py)

---

## Typical Architecture Flow

```
[Arduino] → [Python Gateway (Serial → MQTT)] → [AWS IoT Core] → [IoT Rule] → [Database / Dashboard]
```

**Use Case:**

* Arduino collects sensor data
* Python gateway sends data to AWS IoT Core
* IoT Rules route data to DynamoDB, Lambda, S3, or visualization tools

📘 [[AWS IoT Rules Engine](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html)
📘 [[DynamoDB Integration](https://docs.aws.amazon.com/iot/latest/developerguide/iot-ddb-rule.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-ddb-rule.html)

---

## Local Testing (Paho MQTT)

Install dependencies:

```bash
pip install paho-mqtt pyserial
```

Connect to a public MQTT broker:

```python
from paho.mqtt import client as mqtt
client = mqtt.Client("TestClient")
client.connect("test.mosquitto.org", 1883, 60)
client.publish("test/topic", "Hello MQTT!")
```

📘 [[Paho MQTT - Getting Started](https://pypi.org/project/paho-mqtt/#getting-started)](https://pypi.org/project/paho-mqtt/#getting-started)

---

## Troubleshooting

| Issue                                | Common Cause                    | Solution                         |
| ------------------------------------ | ------------------------------- | -------------------------------- |
| `Connection Refused: not authorized` | Invalid credentials or endpoint | Re-check certs and policy        |
| `SSL handshake failed`               | Incorrect Root CA path          | Use official `AmazonRootCA1.pem` |
| No messages received                 | Topic mismatch                  | Verify topic names               |
| JSON decode error                    | Bad serial input                | Validate and clean serial data   |

---

## Additional References

* [[AWS IoT Core Developer Guide](https://docs.aws.amazon.com/iot/latest/developerguide/index.html)](https://docs.aws.amazon.com/iot/latest/developerguide/index.html)
* [[AWS IoT Python SDK API Reference](https://aws.github.io/aws-iot-device-sdk-python-v2/)](https://aws.github.io/aws-iot-device-sdk-python-v2/)
* [[MQTT.org Documentation](https://mqtt.org/documentation)](https://mqtt.org/documentation)
* [[Eclipse Paho Python Client Docs](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php)](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php)

---

### License

© 2025 — Educational use and documentation reference only.

```

---

Would you like me to clean this even further (like an official AWS-style **developer README**) — meaning: automatic table of contents, consistent formatting, and section numbering (e.g., `1. Overview`, `2. Setup`, `3. Example Code`)? That format is ideal if you plan to publish this in your GitHub repo or portfolio.
```