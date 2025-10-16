<html>
<body>
<!--StartFragment--><h1 data-start="371" data-end="421">AWS IoT Core – MQTT Integration (Complete Guide)</h1>
<p data-start="423" data-end="671"><strong data-start="423" data-end="445">Reference Version:</strong> AWS IoT Core MQTT Integration using Paho MQTT and AWS IoT Device SDK<br data-start="514" data-end="517">
<strong data-start="517" data-end="534">Last Updated:</strong> October 2025<br data-start="547" data-end="550">
<strong data-start="550" data-end="564">Main Docs:</strong> <a data-start="565" data-end="671" class="decorated-link" rel="noopener" target="_new" href="https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk">AWS IoT Developer Guide – MQTT<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<hr data-start="673" data-end="676">
<h2 data-start="678" data-end="689">Overview</h2>
<p data-start="691" data-end="900">AWS IoT Core provides managed cloud services that connect IoT devices to other devices and AWS services.<br data-start="795" data-end="798">
It acts as a <strong data-start="811" data-end="833">secure MQTT broker</strong> that routes messages between your devices and AWS cloud resources.</p>
<p data-start="902" data-end="1013">📘 <strong data-start="905" data-end="914">Docs:</strong> <a data-start="915" data-end="1013" class="decorated-link cursor-pointer" rel="noopener" target="_new">What Is AWS IoT Core<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<hr data-start="1015" data-end="1018">
<h2 data-start="1020" data-end="1042">Supported Protocols</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Protocol | Description | Use Case
-- | -- | --
MQTT | Lightweight publish/subscribe protocol | Sensor telemetry
MQTT over WSS | MQTT over WebSockets | Browser or web apps
HTTPS | REST interface | Low-frequency commands

</div></div>
<hr data-start="6834" data-end="6837">
<h2 data-start="6839" data-end="6852">References</h2>
<ul data-start="6854" data-end="7209">
<li data-start="6854" data-end="6954">
<p data-start="6856" data-end="6954"><a data-start="6856" data-end="6952" class="decorated-link cursor-pointer" rel="noopener" target="_new">AWS IoT Core Developer Guide<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="6955" data-end="7046">
<p data-start="6957" data-end="7046"><a data-start="6957" data-end="7044" class="decorated-link cursor-pointer" rel="noopener" target="_new">AWS IoT Python SDK API Reference<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="7047" data-end="7098">
<p data-start="7049" data-end="7098"><a data-start="7049" data-end="7096" class="decorated-link cursor-pointer" rel="noopener" target="_new">MQTT.org Docs<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="7099" data-end="7209">
<p data-start="7101" data-end="7209"><a data-start="7101" data-end="7209" class="decorated-link cursor-pointer" rel="noopener" target="_new">Eclipse Paho Python Client Docs</a></p></li></ul><!--EndFragment-->
</body>
</html>AWS IoT Core – MQTT Integration (Complete Guide)

Reference Version: AWS IoT Core MQTT Integration using Paho MQTT and AWS IoT Device SDK
Last Updated: October 2025
Main Docs: [AWS IoT Developer Guide – MQTT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-sdk)

Overview

AWS IoT Core provides managed cloud services that connect IoT devices to other devices and AWS services.
It acts as a secure MQTT broker that routes messages between your devices and AWS cloud resources.

📘 Docs: What Is AWS IoT Core

Supported Protocols
Protocol	Description	Use Case
MQTT	Lightweight publish/subscribe protocol	Sensor telemetry
MQTT over WSS	MQTT over WebSockets	Browser or web apps
HTTPS	REST interface	Low-frequency commands

📘 Docs:

[MQTT Protocol – AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)

MQTT over WebSocket

Authentication & Device SDKs

Each device authenticates with X.509 certificates over TLS (8883) or WebSocket (443).
Certificates are created and managed in the AWS IoT Console → Security → Certificates.

📘 Docs:

IoT Authentication

AWS IoT Device SDKs

AWS IoT SDK vs Paho MQTT
Library	Description	Best For
AWS IoT Device SDK v2	Full AWS SDK with MQTT 5 support	Production
Paho MQTT	Lightweight client	Prototyping & gateways

📘 Refs:

[AWS IoT Device SDK Python v2 (GitHub)](https://github.com/aws/aws-iot-device-sdk-python-v2)

[Paho MQTT (PyPI)](https://pypi.org/project/paho-mqtt/#getting-started)

MQTT Basics
Term	Meaning
Client	Device or script
Broker	Message router (AWS IoT Core)
Topic	Channel for messages
QoS	Delivery guarantee (0, 1, 2)

📘 [MQTT Concepts](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-topics)

Sessions in MQTT
client.connect(broker, port, keepalive, clean_session=True)

clean_session	Effect
True	Fresh session each time
False	Persist subscriptions (limited support)

📘 [Session Persistence](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-session-persistence)

Callbacks
def on_connect(client, userdata, flags, rc):
    print(f"Connected: {rc}")
    client.subscribe("$SYS/#")

def on_message(client, userdata, msg):
    print(f"{msg.topic} → {msg.payload.decode()}")

Callback	Trigger	Purpose
on_connect	Connection established	Subscribe
on_message	Message received	Handle data
on_disconnect	Lost connection	Retry

📘 Paho Callbacks

Publish / Subscribe Flow

Device subscribes to a topic

Another device publishes

Broker routes

on_message() fires

client.publish("arduino/buttons", json.dumps({"button": "pressed"}))


📘 Topics & Broker

AWS IoT Setup Steps

Create Thing – Console → Manage → Things → Create thing

Download Certs – Private key, Public key, Device cert, Root CA 1

Create Policy – Allow iot:Connect, iot:Publish, iot:Subscribe, iot:Receive

Note Endpoint – Settings → Device data endpoint

📘 Register a Thing

📘 IoT Policies

Python Serial-to-MQTT Gateway Example
import serial, time, json, ssl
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
    print(f"Connected: {rc}")
    client.subscribe(TOPIC)

def on_message(client, userdata, msg):
    print(f"{msg.topic} → {msg.payload.decode()}")

client = mqtt.Client(client_id=THING_NAME, protocol=mqtt.MQTTv311)
client.tls_set(CA_PATH, CERT_PATH, KEY_PATH, tls_version=ssl.PROTOCOL_TLSv1_2)
client.on_connect = on_connect
client.on_message = on_message

client.connect(AWS_IOT_ENDPOINT, PORT, keepalive=60)
client.loop_start()

while True:
    if ser.in_waiting > 0:
        line = ser.readline().decode().strip()
        if line:
            try:
                data = json.loads(line)
                print("Publishing:", data)
                client.publish(TOPIC, json.dumps(data))
            except json.JSONDecodeError:
                print("Bad JSON:", line)


📘 [PubSub Sample – AWS SDK Python v2](https://github.com/aws/aws-iot-device-sdk-python-v2/blob/main/samples/pubsub.py)

Typical Architecture
[Arduino] → [Python Gateway (Serial → MQTT)] → [AWS IoT Core] → [IoT Rule] → [DB / Dashboard]


📘 Rules Engine

📘 DynamoDB Integration

Local Testing (Paho MQTT)
pip install paho-mqtt pyserial

from paho.mqtt import client as mqtt
client = mqtt.Client("TestClient")
client.connect("test.mosquitto.org", 1883, 60)
client.publish("test/topic", "Hello MQTT!")


[Paho MQTT Getting Started](https://pypi.org/project/paho-mqtt/#getting-started)

Troubleshooting
Issue	Cause	Fix
not authorized	Bad certs/policy	Re-create policy & certs
SSL handshake failed	Wrong Root CA	Use AmazonRootCA1.pem
No messages	Topic typo	Match topic names
JSON error	Bad serial data	Validate input
References

AWS IoT Core Developer Guide

AWS IoT Python SDK API Reference

MQTT.org Docs

Eclipse Paho Python Client Docs