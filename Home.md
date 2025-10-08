# Welcome to the IRP-Air-Monitor wiki!

## Overview

The IRP-Air-Monitor is a DIY air quality monitoring system that uses a
Raspberry Pi Zero 2 W to collect data from a PMS5003 particulate matter sensor
and a DHT22 temperature/humidity sensor. The collected data is then sent via MQTT
to a Home Assistant instance Server running on a Raspberry Pi 5 for visualization and analysis.
MQTT is chef's choice for this **sensor network** and **real-time monitoring** — it minimizes bandwidth and power
consumption.

---

## Key Features

- **Low-Cost**: Utilizes affordable components to create an effective air quality monitor.
- **Real-Time Data**: Provides real-time air quality data through Home Assistant.
- **Customizable**: Open-source code allows for easy modifications and enhancements.
- **MQTT Protocol**: Uses MQTT for efficient data transmission between the sensor node and Home Assistant.
- **Home Assistant Integration**: Seamlessly integrates with Home Assistant for easy monitoring and automation.
- **Compact Design**: Small form factor suitable for various environments.
- **Easy Setup**: Step-by-step instructions for assembly and configuration.
- **Community Support**: Backed by a community of enthusiasts for troubleshooting and improvements.
- **Data Logging**: Option to log data for historical analysis.
- **Power Efficient**: Designed to operate with low power consumption.
- **Scalable**: Can be expanded with additional sensors or nodes as needed.

---

## System Architecture

```
Sensor Node: Pi Zero 2 W                    Home Assistant: Pi 5
 ┌────────────────────────┐                   ┌───────────────────────────┐
 │  PMS5003 + DHT Sensor  │                   │      MQTT Integration     │
 │  Python script         │                   │  (auto-discovers sensors) │
 │  Paho-MQTT client      │                   │  Subscribes to topics     │
 └────────────┬───────────┘                   └────────────┬──────────────┘
              │                                            │
    (Publishes JSON via MQTT)                    (Receives, parses JSON)
              │                                            │
      ┌───────▼────────────────────────────────────────────▼───────┐
      │                 Mosquitto Broker (on Pi Zero)              │
      │      1883/tcp – manages all publish/subscribe traffic      │
      └────────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

```

serial connect 
     |
     |
     V
wake_sensor()
     |
     |
     V
read_sensor() 
     |
     |
     V                                        if buffer !full
sleep_sensor() ---> load_buffer() ------------------------------->------->  save_buffer() 
                                     |                          |                            |
                      if buffer full |                          |                            |  
                                     -------> write_to_csv()----^                            |
                                                                                             | 
                                                                                             | 
      ----------------------------------------------------------------------------------- < -
     |
     |
     V
mqtt_connect() ---> mqtt_publish_discovery ---> mqtt_publish_reading
     
```

# Project Directory Structure
```
Project/
│
├── Scripts/                                # Scripts Directory
│   ├── sensor_management/                  # Sensor Subdirectory
│   │     └── read_sensor.py                #  
│   │     └── wake_sensor.py                #  
│   │     └── sleep_sensor.py               #  
│   │     └── cpu_temp_c.py                 #  
│   │
│   ├── mqtt_management/                    # MQTT Subdirectory
│   │     └── mqtt_client.py                #
│   │     └── mqtt_connect.py               #
│   │     └── mqtt_publish_discovery.py     #
│   │     └── mqtt_publish_reading.py       #
│   │
│   ├── buffer_management/                  # Buffer Subdirectory
│   │     └── load_buffer.py                #
│   │     └── save_buffer.py                #
│   │
│   ├── LED_management/                     # LED Subdirectory
│   │     └── blink_builtin_led.py          #
│   │     └── flash_builtin_led.py          #
│   │
│   ├── data_management/                    # Data Subdirectory
│   │     └── write_to_csv.py               #
│   │
│   ├── log.py                              # Main Cron Job Script
│   └── main.py                             # Main Cron Job Script
```
