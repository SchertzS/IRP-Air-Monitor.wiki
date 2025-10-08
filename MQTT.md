# Table of Contents

- [What is MQTT?](#what-is-mqtt)
    - [Key Benefits](#key-benefits)
    - [MQTT vs HTTP](#mqtt-vs-http)
- [The Three Main Roles](#the-three-main-roles)
    - [How it works in this network](#how-it-works-in-this-network)
    - [Visualization](#visualization)
- [Topics](#topics)
    - [Key Idea](#key-idea)
    - [How Home Assistant "listens" to Topics](#how-home-assistant-listens-to-topics)
    - [Where Are Topics "Stored"?](#where-are-topics-stored)
    - [Quality of Service (QoS)](#quality-of-service-qos)
    - [Retained Messages](#retained-messages)

- [MQTT Python Script(s):](#what-the-mqtt-python-scripts-do)
    - [Authentication and Security](#authentication-and-security)
    - [a. MQTT Client](#a-create-the-mqtt-client-one-hand-)
    - [b. Connect to Broker](#b-connect-to-the-broker-other-hand-)
    - [c. Publish Home Assistant "discovery" messages](#c-publish-home-assistant-discovery-messages)

- [Broker Configuration on Raspberry Pi Zero 2W](#the-broker-configuration-on-raspberry-pi-zero-2w)

- [Summary](#summary)
    - [The Big Picture](#the-big-picture)
- [Further Improvements](#further-improvements)

---

## What is MQTT?

**MQTT** stands for **Message Queuing Telemetry Transport**.
It is a **lightweight communication protocol** designed for **small devices** that send data over unreliable or
low-bandwidth networks (like IoT sensors).

It uses a **publish/subscribe** messaging pattern — rather than direct device-to-device communication.

### Key Benefits

✅ Low network overhead → works great on Wi-Fi and hotspots

✅ Reliable data delivery options

✅ Supports offline buffering (retain + QoS)

✅ Integrates natively with Home Assistant

✅ Easy to test from command line

### MQTT vs HTTP

| MQTT (Publish/Subscribe)                                      | HTTP (Request/Response)                         |
|---------------------------------------------------------------|-------------------------------------------------|
| Publish/Subscribe model                                       | Request/Response model                          |
| Asynchronous (clients don’t need to be online simultaneously) | Synchronous (client must send request and wait) |
| Lightweight packets (tiny overhead)                           | Larger overhead                                 |
| Designed for IoT and telemetry                                | Designed for web browsing                       |

That’s why MQTT is used for this **sensor network** and **real-time monitoring** — it minimizes bandwidth and power
consumption.

---

## The Three Main Roles

| Role           | Description                                                                                          | Example in your setup                                              |
|----------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| **Broker**     | The central “post office” that receives all messages and distributes them to clients that want them. | Your **Home Assistant Pi 5** running the **Mosquitto MQTT Broker** |
| **Publisher**  | A client that sends (publishes) data to a “topic”.                                                   | Your **Pi Zero 2 W sensor node** publishing PM2.5 readings         |
| **Subscriber** | A client that listens (subscribes) to topics it cares about.                                         | Home Assistant dashboards subscribing to `sensors/pm25`            |

### How it works in this network

1. **Broker (Pi 5 / Home Assistant)**

    * Runs Mosquitto service on IP `192.168.X.XXX`.

2. **Publisher (Pi Zero 2 W)**

    * Reads PM2.5 sensor via UART.
        * Publishes readings like:

    Received 4:31:07 PM
    QoS: 0
    Payload: {
      "timestamp": "2025-10-07 16:31:07",
      "cpu_temp_c": 44.008,
      "pm10_standard": 3,
      "pm25_standard": 6,
      "pm100_standard": 6,
      "temperature_f": 80.06,
      "humidity_percent": 45,
      "host": "host.local"
    }

3. **Subscriber (Home Assistant dashboard)**

    * Subscribes to the topic `aq/#`.
    * Displays values in real-time on Lovelace.

So, even if multiple Pi Zero sensors are deployed, each can publish to its own topic like:

```
aq/zero1/pm25
aq/zero2/pm25
```

and Home Assistant listens to all of them.

### Visualization

```          
          ┌──────────────────────────────────────────────┐
          │                Home Assistant                │
          │──────────────────────────────────────────────│
          │ MQTT Integration subscribes to:              │               Subscriber
          │  └─ homeassistant/sensor/.../config          │          ────────────────────
          │  └─ airquality/#                             │
          │ Displays entities in Lovelace UI             │
          └──────────────────────────────────────────────┘
                            ▲
                            │  (JSON messages)
                            │
                    ┌───────┴──────────────────────────────┐
                    │         Mosquitto Broker (Pi Zero)   │               Broker
                    │  - Authenticates clients             │        ────────────────────
                    │  - Stores retained messages          │
                    │  - Forwards pub/sub traffic          │
                    └───────▲─────────────┬────────────────┘
                            │             │
     ┌──────────────────────┘             │
     │                                    │
┌────┴──────────────────┐       ┌─────────┴───────────────┐
│  Pi Zero 2 W Node 1   │       │  (optional) Other Nodes │
│  Reads sensors        │       │  Publish to different   │              Publisher
│  Publishes JSON       │       │  topics like            │         ────────────────────
│  airquality/zero1/... │       │  airquality/zero2/...   │
└───────────────────────┘       └─────────────────────────┘



```

_Home assistant listening to pi zero(s) publishing to broker_

Each “file” here is just a *topic* + *last retained message* held by the broker, not a real file on disk.

### Key Idea

> MQTT in your setup acts as the *language* connecting Pi Zero sensor node and Home Assistant dashboard.
> The Python script is the **publisher**, Pi Zero is the **broker**, and Home Assistant is the **subscriber**.



---

## Topics

Topics are _like_ **channels** or **folders** where messages are categorized. Key word
here is **"like"**.

They look like hierarchical paths:

```
home/livingroom/pm25
home/outdoor/temperature
test/zero
```

```
Mosquitto Broker (RAM / mosquitto.db)
│
├── aq/
│   ├── zero1/
│   │   └── latest   → {JSON message, retained}
│   ├── zero2/
│   │   └── latest   → {JSON message, retained}
│
└── homeassistant/
    └── sensor/...
        └── config   → {Entity definitions, retained}
```

MQTT topics look like file paths, **but they’re not** actual files stored on disk.
They are labels or channels that exist only inside the broker’s memory.

* Pi Zero 2W (ex: client 1) **publish** data to a topic:

  ```bash
  mosquitto_pub -h 192.168.1.126 -t "home/livingroom/pm25" -m "12.5"
  ```
* And Pi 5  **subscribe (ex: client 2)** to it:

  ```bash
  mosquitto_sub -h 192.168.1.126 -t "home/livingroom/pm25"
  ```

If you subscribe to `home/#`, you receive **all** messages under `home/`.

---

| Concept        | MQTT Equivalent                             | Physical Storage                                                   |
|----------------|---------------------------------------------|--------------------------------------------------------------------|
| Folder path    | Topic hierarchy (`airquality/zero1/latest`) | None (in-memory only)                                              |
| File           | Retained message payload                    | Stored in broker memory (or `mosquitto.db` if persistence enabled) |
| Directory tree | Topic namespace                             | Dynamic index inside broker                                        |
| Subscriber     | “Process watching that folder”              | Network client maintaining a subscription                          |

---

### Key Idea

> MQTT **topics look like file paths**, but **they’re not actual files stored on disk.**
> They are **labels** or **channels** that exist *only inside the broker’s memory*.

Think of the broker (Mosquitto) as a **post office**:

* Topics = **mailboxes** or “folders” in the post office’s internal index.
* Messages = **letters** that go in and out of those mailboxes.
* But there are no physical “files” — everything lives in RAM unless specifically persisted by the broker.

---

### How Home Assistant “listens” to Topics

When HA is configured to connect to the broker:

* It subscribes to one or more topic filters, like `homeassistant/#` (for discovery) or `aq/#` (for sensor data).
* The broker keeps track of those **subscriptions** (also in memory or `mosquitto.db` if persistence is on).
* Whenever Pi Zero publishes to a matching topic, Mosquitto forwards that message to HA’s MQTT client.

So, HA isn’t reading from a file; it’s listening to **live network traffic** inside the broker’s publish/subscribe
system.

---

### Where Are Topics “Stored”?

Topics are stored in **memory** (default)

When Pi Zero publishes to for example:

```python
BASE_TOPIC = "airquality/zero1"
client.publish("airquality/zero1/latest", payload, qos=1, retain=True)
```

* Topic: `BASE_TOPIC/latest` → e.g., `airquality/zero1/latest`
* Payload: a JSON dictionary of all readings
* `qos=1` → ensures the broker will retry until HA confirms receipt
* `retain=True` → broker stores this message; new subscribers get the *latest* reading immediately

The Mosquitto broker:

* Keeps a record in **RAM** that says:

    * “Topic = `airquality/zero1/latest`”
    * “Last retained message = {JSON data sent}”
* Any client that later subscribes to `airquality/#` will immediately receive that retained payload.

If the broker restarts, those topics vanish **unless** persistence is turned on.
So, Home Assistant subscribes to `topic/` and decodes each `value_json.field` into its sensors.

---

### Quality of Service (QoS)

MQTT defines three levels of reliability for message delivery:

| QoS Level             | Meaning                                         | Use Case                        |
|-----------------------|-------------------------------------------------|---------------------------------|
| **0 – At most once**  | “Fire and forget.” No acknowledgment.           | Fast, frequent sensor readings  |
| **1 – At least once** | Guaranteed delivery but may deliver duplicates. | Important sensor updates        |
| **2 – Exactly once**  | Guaranteed and no duplicates (slower).          | Critical configuration messages |

---

### Retained Messages

Broker can **retain** the last message for a topic.
So if a new subscriber connects, it immediately receives the latest known value.

Example:

```
c.publish(cfg_topic, json.dumps(cfg), qos=1, retain=True)
```

---

# What the MQTT Python Script(s) Do:

### a. Authentication and Security

Brokers can be configured to require:

* Username & password (e.g., `mqttuser` / `mqttpassword`)
* TLS encryption for secure communication
* ACL (Access Control Lists) to restrict topics

### b. Create the MQTT client (one hand 🤝)

```python
def mqtt_client():
    c = mqtt.Client(client_id=f"{DEVICE_ID}-pub", protocol=mqtt.MQTTv311)
    c.username_pw_set(MQTT_USER, MQTT_PASS)
    return c
```

Here the **Paho-MQTT** library is being used.

1. `mqtt.Client(...)` → creates a *publisher* instance.

    * `client_id` uniquely identifies this sensor node so the broker can track it.
    * `protocol=mqtt.MQTTv311` specifies the protocol version.
2. `username_pw_set()` adds your broker credentials.
3. The function returns a configured client object you can later `.connect()` and `.publish()` with.

---

### c. Connect to the broker (other hand 🤝)

```python
client = mqtt_client()
client.connect(MQTT_HOST, MQTT_PORT, 60)
```

* This opens a TCP socket to `192.168.1.xxx:1883`.
* On success, the broker authenticates the username/password **completing the handshake 🤝** and logs the connection.

---

### d. Publish Home Assistant “discovery” messages

```python
def mqtt_publish_discovery(c):
    disc_base = f"homeassistant/sensor/{DEVICE_ID}"
    device = {"identifiers": [DEVICE_ID], "name": "Air Quality Node", "model": "Pi Zero 2 W", "manufacturer": "Custom"}
    ...
    for key, name, unit, field in sensors:
        cfg_topic = f"{disc_base}/{key}/config"
        cfg = {...}
        c.publish(cfg_topic, json.dumps(cfg), qos=1, retain=True)
```

This is how **Home Assistant auto-creates entities**:

* HA’s MQTT integration watches for messages under `homeassistant/sensor/.../config`.
* Each JSON payload tells HA:

    * what the entity’s name is,
    * which topic its live data will come from (`state_topic`),
    * the units, template, and metadata.
* Because these config messages are sent with `retain=True`, HA doesn’t need the Pi Zero to be online all the time; it
  always sees the last published configuration.

---

## The Broker Configuration on Raspberry Pi Zero 2W

Shell commands ran for configuration:

```bash
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
sudo mosquitto_passwd -c /etc/mosquitto/passwd mqttuser # set password
printf "allow_anonymous false\npassword_file /etc/mosquitto/passwd\nlistener 1883 0.0.0.0\n" | \
  sudo tee /etc/mosquitto/conf.d/local.conf >/dev/null
```

did four key things:

1. Installed the broker (`mosquitto`) and test clients (`mosquitto_pub`, `mosquitto_sub`).
2. Enabled the broker service at boot (`systemctl enable`).
3. Created a **password file** so only authenticated clients can connect.
4. Created a small config file to:

    * disable anonymous access,
    * point to that password file,
    * and listen on **port 1883** on all interfaces (`0.0.0.0`).

So now the Pi Zero became a secure **MQTT server** reachable by IP `192.168.1.xxx:1883`.

---

## Summary

### Message Flow Example

1. **Sensor reads** PM 2.5 = 12.3 µg/m³.
2. **Python script publishes**
   → Topic: `airquality/zero1/latest`
   → Payload: `{"pm25_standard": 12.3, "temperature_f": 74.5, ...}`
3. **Mosquitto broker** receives and stores the message (because retain = True).
4. **Home Assistant subscriber** already subscribed to `airquality/#`, receives the payload immediately.
5. HA parses `value_json.pm25_standard` according to its discovery config and updates the UI tile.
6. If no new message arrives within 15 min, HA marks that entity as “Unavailable.”

---

### The Big Picture

The working system looks like:

```
[Sensor Node: Pi Zero 2 W]                    [Home Assistant: Pi 5]
 ┌────────────────────────┐                   ┌────────────────────────┐
 │  PMS5003 + DHT Sensor  │                   │      MQTT Integration  │
 │  Python script         │                   │  (auto-discovers sensors) │
 │  Paho-MQTT client      │                   │  Subscribes to topics     │
 └────────────┬───────────┘                   └────────────┬───────────┘
              │                                           │
        Publishes JSON via MQTT                    Receives, parses JSON
              │                                           │
      ┌───────▼───────────────────────────────────────────▼───────┐
      │                 Mosquitto Broker (on Pi Zero)             │
      │      1883/tcp – manages all publish/subscribe traffic     │
      └───────────────────────────────────────────────────────────┘
```

### So:

* **Pi Zero** runs both the *publisher* (Python) **and** the *broker* (Mosquitto).
* **Home Assistant Pi 5** acts as a *subscriber* that connects to that broker.

The broker’s job is to be a **post office** — it doesn’t interpret the data; it just receives
JSON messages from publishers and delivers them to any subscribers that asked for those topics.

### Security Recap

* Username/password prevent random devices from publishing fake data.
* All traffic stays inside your LAN, so plaintext MQTT (1883) is fine.
* If you ever expose the broker to the Internet, integrate a VPN.

---

# Further Improvements

### 1. In **persistent storage** (optional)

If you enable persistence in Mosquitto’s config file `/etc/mosquitto/mosquitto.conf`:

```conf
persistence true
persistence_location /var/lib/mosquitto/
```

Then:

* Mosquitto will **write retained messages and session info** to a file such as:

  ```
  /var/lib/mosquitto/mosquitto.db
  ```
* On reboot, it reloads those topics and their last retained values.

So technically, the only “file” involved is Mosquitto’s internal database file — **not** one file per topic, just a
single data store containing all retained messages and sessions.

