<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect — you’re essentially asking for a <strong>GitHub Wiki-style documentation page</strong> that’s <strong>highly detailed</strong>, <strong>internally structured</strong>, and <strong>source-linked</strong> (with URLs to AWS Docs, SDKs, etc.) so you can later refer to it while developing or teaching others.</p>
<p>Here’s how I’ll format it:</p>
<ul>
<li>
<p>GitHub Wiki structure (Markdown-based)</p>
</li>
<li>
<p>Section headers with links</p>
</li>
<li>
<p>Code snippets formatted correctly</p>
</li>
<li>
<p>Commentary and inline explanation</p>
</li>
<li>
<p>Official doc and SDK URLs for every topic</p>
</li>
</ul>
<hr>
<h1><strong>AWS IoT Core - MQTT Integration (Full Wiki Notes)</strong></h1>
<blockquote>
<p><strong>Reference Version:</strong> AWS IoT Core MQTT Integration — using Paho MQTT and AWS IoT Device SDK<br>
<strong>Last Updated:</strong> October 2025<br>
<strong>Main Docs:</strong> <a href="https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk">AWS IoT Developer Guide - MQTT</a></p>
</blockquote>
<hr>
<h2><strong>Overview: What AWS IoT Core Does</strong></h2>
<p>AWS IoT Core provides <strong>managed cloud services</strong> that connect IoT devices to other devices and AWS services.<br>
It acts as a <strong>secure message broker</strong> between your hardware (Arduino, Raspberry Pi, etc.) and the AWS ecosystem.</p>
<p>📘 <strong>Official Doc:</strong></p>
<ul>
<li>
<p><a href="https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html">AWS IoT Developer Guide</a></p>
</li>
</ul>
<hr>
<h2><strong>Supported Protocols</strong></h2>
<p>AWS IoT Core supports multiple IoT-friendly communication protocols:</p>

Protocol | Description | Common Use
-- | -- | --
MQTT | Lightweight publish-subscribe protocol for constrained devices | Ideal for IoT telemetry data
MQTT over WSS | MQTT tunneled through WebSockets (secure, browser-compatible) | For browser or web-app connections
HTTPS | REST-based communication | Low-frequency or command-based actions


<hr>
<h2><strong>Additional References</strong></h2>
<ul>
<li>
<p><a href="https://docs.aws.amazon.com/iot/latest/developerguide/index.html">AWS IoT Core Developer Guide</a></p>
</li>
<li>
<p><a href="https://aws.github.io/aws-iot-device-sdk-python-v2/">AWS IoT Python SDK API Reference</a></p>
</li>
<li>
<p><a href="https://mqtt.org/documentation">MQTT.org - Official Specification</a></p>
</li>
<li>
<p><a href="https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php">Eclipse Paho Documentation</a></p>
</li>
</ul>
<hr>
<p>Would you like me to format this into a <strong>GitHub Wiki file structure</strong> (e.g., <code inline="">_Sidebar.md</code>, <code inline="">Home.md</code>, <code inline="">MQTT.md</code>, <code inline="">PythonGateway.md</code>) so you can directly upload it into your GitHub repo’s wiki folder? That’ll make it fully navigable like a documentation website.</p></body></html><!--EndFragment-->
</body>
</html>Perfect — you’re essentially asking for a **GitHub Wiki-style documentation page** that’s **highly detailed**, **internally structured**, and **source-linked** (with URLs to AWS Docs, SDKs, etc.) so you can later refer to it while developing or teaching others.

Here’s how I’ll format it:

* GitHub Wiki structure (Markdown-based)
* Section headers with links
* Code snippets formatted correctly
* Commentary and inline explanation
* Official doc and SDK URLs for every topic

---

# **AWS IoT Core - MQTT Integration (Full Wiki Notes)**

> **Reference Version:** AWS IoT Core MQTT Integration — using Paho MQTT and AWS IoT Device SDK
> **Last Updated:** October 2025
> **Main Docs:** [[AWS IoT Developer Guide - MQTT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk)](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk)

---

## **Overview: What AWS IoT Core Does**

AWS IoT Core provides **managed cloud services** that connect IoT devices to other devices and AWS services.
It acts as a **secure message broker** between your hardware (Arduino, Raspberry Pi, etc.) and the AWS ecosystem.

📘 **Official Doc:**

* [[AWS IoT Developer Guide](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)

---

## **Supported Protocols**

AWS IoT Core supports multiple IoT-friendly communication protocols:

| Protocol          | Description                                                    | Common Use                             |
| ----------------- | -------------------------------------------------------------- | -------------------------------------- |
| **MQTT**          | Lightweight publish-subscribe protocol for constrained devices | Ideal for IoT telemetry data           |
| **MQTT over WSS** | MQTT tunneled through WebSockets (secure, browser-compatible)  | For browser or web-app connections     |
| **HTTPS**         | REST-based communication                                       | Low-frequency or command-based actions |

📗 **Docs:**

* [[MQTT Protocol - AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)
* [[MQTT over WebSocket](https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html#mqtt-wss)](https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html#mqtt-wss)

---

## **Device Authentication and SDKs**

AWS IoT Core requires secure connections — every device must authenticate with X.509 certificates.

✅ **Key Points**

* Each **device connection** uses a unique **client ID**
* Must connect over **TLS (port 8883)** or **WebSockets (port 443)**
* Uses **X.509 Certificates** for mutual authentication
* Managed through **AWS IoT Console → Security → Certificates**

📗 **Docs:**

* [[Authentication in AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/iot-security-identity.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-security-identity.html)
* [[AWS IoT Device SDKs](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sdks.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sdks.html)

---

## **AWS IoT Device SDK vs Paho MQTT**

| Library                            | Purpose                                                                | Use Case                                 |
| ---------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------- |
| **AWS IoT Device SDK (Python v2)** | Official AWS SDK with advanced MQTT5 support and connection management | Production / Scalable applications       |
| **Paho MQTT**                      | Lightweight MQTT client library                                        | Testing, prototyping, or gateway devices |

📘 **AWS IoT SDK GitHub:**

* [[AWS IoT Device SDK for Python v2](https://github.com/aws/aws-iot-device-sdk-python-v2)](https://github.com/aws/aws-iot-device-sdk-python-v2)
  📘 **Paho MQTT:**
* [[Paho MQTT PyPI Page](https://pypi.org/project/paho-mqtt/#getting-started)](https://pypi.org/project/paho-mqtt/#getting-started)
* [[Paho GitHub Repo](https://github.com/eclipse/paho.mqtt.python)](https://github.com/eclipse/paho.mqtt.python)

---

## **MQTT Basics**

MQTT is based on a **publish/subscribe model** with a **broker** managing message delivery.

| Term                         | Meaning                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------- |
| **Client**                   | Your device (Arduino, Raspberry Pi, Python app, etc.)                             |
| **Broker**                   | The message router (AWS IoT Core or Mosquitto)                                    |
| **Topic**                    | A “channel” for publishing/subscribing to messages                                |
| **QoS (Quality of Service)** | Guarantees delivery levels: 0 (At most once), 1 (At least once), 2 (Exactly once) |

📘 **Docs:** [[MQTT Concepts - AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-topics)](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-topics)

---

## **Session Management in MQTT**

When a device connects to a broker, it creates a **session** that stores:

* Subscribed topics
* Pending messages (if QoS > 0)
* QoS level per message

### **Session Options**

```python
client.connect(broker, port, keepalive, clean_session=True)
```

| Option                | Behavior                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------- |
| `clean_session=True`  | Starts a new session on each connection (forget old data)                                         |
| `clean_session=False` | Persist subscriptions and QoS messages after disconnect (not fully supported in Paho for AWS IoT) |

📘 **Docs:** [[MQTT Sessions Explained](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-session-persistence)](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-session-persistence)

---

## **Callbacks in MQTT**

Callbacks are event-driven functions automatically triggered by certain MQTT events.

### Example:

```python
def on_connect(client, userdata, flags, rc):
    print(f"Connected with result code {rc}")
    client.subscribe("$SYS/#")

def on_message(client, userdata, msg):
    print(f"Received: {msg.topic} → {msg.payload.decode()}")
```

| Callback        | Trigger                   | Purpose                      |
| --------------- | ------------------------- | ---------------------------- |
| `on_connect`    | Client connects to broker | Set up initial subscriptions |
| `on_message`    | Message received          | Process incoming data        |
| `on_disconnect` | Lost connection           | Handle reconnection logic    |

📘 **Docs:** [[Paho Callbacks](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php#callbacks)](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php#callbacks)

---

## **Publish and Subscribe Workflow**

1. Device subscribes to a topic
2. Another client publishes to that topic
3. Broker routes the message
4. `on_message()` is triggered on receiving clients

### Example:

```python
client.publish("arduino/buttons", json.dumps({"button": "pressed"}))
```

📘 **Docs:** [[AWS IoT Core MQTT Topics and Message Broker](https://docs.aws.amazon.com/iot/latest/developerguide/topics.html)](https://docs.aws.amazon.com/iot/latest/developerguide/topics.html)

---

## **AWS IoT Setup Steps**

1. **Create a Thing** → *AWS IoT Console → Manage → Things → Create thing*
2. **Attach Certificates** → Download private/public key + certificate + Amazon Root CA 1
3. **Create and Attach a Policy** → Allow `iot:Connect`, `iot:Publish`, `iot:Subscribe`, `iot:Receive`
4. **Note Your Endpoint** → Found under *Settings → Device data endpoint*

📗 **Docs:**

* [[Register a Thing in AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/register-device.html)](https://docs.aws.amazon.com/iot/latest/developerguide/register-device.html)
* [[AWS IoT Policies](https://docs.aws.amazon.com/iot/latest/developerguide/iot-policies.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-policies.html)

---

## **Python Serial-to-MQTT Gateway (Example)**

Used when connecting **Arduino → Python → AWS IoT Core**.

```python
import serial
import time
import json
import ssl
from paho.mqtt import client as mqtt

# AWS IoT Core settings
AWS_IOT_ENDPOINT = "your-endpoint.amazonaws.com"
THING_NAME = "ArduinoGateway"
PORT = 8883
TOPIC = "arduino/buttons"

CA_PATH = "AmazonRootCA1.pem"
CERT_PATH = "certificate.pem.crt"
KEY_PATH = "private.pem.key"

# Serial connection
ser = serial.Serial('COM6', 9600, timeout=1)
time.sleep(2)

def on_connect(client, userdata, flags, rc, properties=None):
    print(f"Connected to AWS IoT with result code {rc}")
    client.subscribe(TOPIC)

def on_message(client, userdata, msg):
    print(f"Received: {msg.topic} -> {msg.payload.decode()}")

# Configure MQTT client
client = mqtt.Client(client_id=THING_NAME, protocol=mqtt.MQTTv311)
client.tls_set(ca_certs=CA_PATH, certfile=CERT_PATH, keyfile=KEY_PATH, tls_version=ssl.PROTOCOL_TLSv1_2)

client.on_connect = on_connect
client.on_message = on_message

print("Connecting to AWS IoT Core...")
client.connect(AWS_IOT_ENDPOINT, PORT, keepalive=60)
client.loop_start()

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

📘 **Sample Reference:**

* [[AWS IoT SDK PubSub Example](https://github.com/aws/aws-iot-device-sdk-python-v2/blob/main/samples/pubsub.py)](https://github.com/aws/aws-iot-device-sdk-python-v2/blob/main/samples/pubsub.py)

---

## **Typical Architecture Flow**

```
[Arduino] → [Python Gateway (Serial → MQTT)] → [AWS IoT Core] → [IoT Rule] → [Database/Dashboard]
```

**Purpose:**

* Arduino collects sensor/button data
* Python Gateway translates serial → MQTT
* AWS IoT Core routes messages
* IoT Rules push data to DynamoDB, Lambda, S3, or Analytics services

📗 **Docs:**

* [[AWS IoT Rules Engine](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html)
* [[Integrating with DynamoDB](https://docs.aws.amazon.com/iot/latest/developerguide/iot-ddb-rule.html)](https://docs.aws.amazon.com/iot/latest/developerguide/iot-ddb-rule.html)

---

## **Testing with Paho MQTT (Local Prototype)**

Install dependencies:

```bash
pip install paho-mqtt pyserial
```

Start a local test broker (optional):

```bash
mosquitto -v
```

Example publish/subscribe test:

```python
from paho.mqtt import client as mqtt
client = mqtt.Client("TestClient")
client.connect("test.mosquitto.org", 1883, 60)
client.publish("test/topic", "Hello MQTT!")
```

📘 **Paho MQTT Docs:** [[Getting Started Guide](https://pypi.org/project/paho-mqtt/#getting-started)](https://pypi.org/project/paho-mqtt/#getting-started)

---

## **Troubleshooting**

| Issue                                | Common Cause              | Fix                                     |
| ------------------------------------ | ------------------------- | --------------------------------------- |
| `Connection Refused: not authorized` | Invalid certs or endpoint | Re-download device certs, verify policy |
| `SSL handshake failed`               | Wrong Root CA path        | Use `AmazonRootCA1.pem` from AWS        |
| No messages received                 | Topic mismatch            | Ensure topic name matches exactly       |
| JSON errors                          | Malformed serial data     | Validate data before publishing         |

---

## **Additional References**

* [[AWS IoT Core Developer Guide](https://docs.aws.amazon.com/iot/latest/developerguide/index.html)](https://docs.aws.amazon.com/iot/latest/developerguide/index.html)
* [[AWS IoT Python SDK API Reference](https://aws.github.io/aws-iot-device-sdk-python-v2/)](https://aws.github.io/aws-iot-device-sdk-python-v2/)
* [[MQTT.org - Official Specification](https://mqtt.org/documentation)](https://mqtt.org/documentation)
* [[Eclipse Paho Documentation](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php)](https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php)

---

Would you like me to format this into a **GitHub Wiki file structure** (e.g., `_Sidebar.md`, `Home.md`, `MQTT.md`, `PythonGateway.md`) so you can directly upload it into your GitHub repo’s wiki folder? That’ll make it fully navigable like a documentation website.