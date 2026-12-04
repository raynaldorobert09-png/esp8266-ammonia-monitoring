# ESP8266-Based Ammonia Gas Monitoring System

An IoT-based ammonia monitoring system using
an ESP8266 microcontroller and MQ-137 gas sensor,
with MQTT communication for remote monitoring.

## Overview

This project focuses on developing an IoT-based ammonia
gas monitoring system using an ESP8266 microcontroller
and MQ-137 gas sensor.

The system collects ammonia sensor readings and transmits
the measured data through the MQTT communication protocol
to a monitoring platform.

The project is intended to support environmental monitoring
by providing accessible sensor readings and allowing users
to monitor ammonia levels remotely.

### Project Objectives
- Monitor ammonia sensor readings.
- Collect and process sensor data using ESP8266.
- Transmit sensor data through MQTT.
- Integrate sensor readings with Home Assistant.
- Support remote environmental monitoring.

## Hardware Components

<img width="2000" height="1606" alt="module-thu-phat-wifi-esp8266-nodemcu-lua-cp2102-md4d-4" src="https://github.com/user-attachments/assets/9bb97543-faf3-48c0-b8c8-087baa16664d" />

<img width="512" height="512" alt="mq137-ammonia-gas-sensor-2" src="https://github.com/user-attachments/assets/387b4693-df90-4212-b42b-00dc7ed9d221" />

<img width="487" height="368" alt="image" src="https://github.com/user-attachments/assets/66c7c206-274c-486d-9594-f3f29e922571" />

| Component | Function |
|---|---|
| ESP8266 NodeMCU | Main microcontroller for sensor data acquisition and communication |
| MQ-137 Sensor | Detects ammonia-related gas concentration |
| 47kΩ Resistor | Used in the sensor circuit configuration |
| Power Supply | Provides electrical power to the system |
| Connecting Wires | Connects the sensor and microcontroller |

### Hardware Description

The ESP8266 NodeMCU acts as the main controller.
It reads the sensor signal, processes the measurement
and sends the resulting data through a wireless network.

## Software & Technologies

| Technology | Application |
|---|---|
| Arduino IDE | Microcontroller programming |
| C/C++ | Embedded system programming |
| MQTT | Communication between IoT devices and monitoring platforms |
| Home Assistant | Sensor monitoring and dashboard integration |
| JSON | Structuring sensor data for transmission |

### Technology Description

The ESP8266 is programmed using Arduino IDE.
Sensor readings are processed by the microcontroller
and transmitted through MQTT.

Home Assistant is used to receive and display the
sensor information for remote monitoring.

## System Architecture

<img width="487" height="512" alt="image" src="https://github.com/user-attachments/assets/43a5c361-f0fd-4d5a-94a2-c2379a04c21d" />

The monitoring system consists of four main stages:

1. Sensor Measurement
   The MQ-137 sensor provides the gas sensor signal.

2. Data Processing
   The ESP8266 reads and processes the sensor measurement.

3. Data Transmission
   The processed data is transmitted through Wi-Fi
   using the MQTT communication protocol.

4. Data Monitoring
   Home Assistant receives and displays the sensor
   readings for monitoring purposes.

The architecture allows sensor data to be collected
and monitored through a connected IoT platform.

## Hardware Setup

The ESP8266 NodeMCU is connected to the MQ-137 sensor
to acquire the sensor output.

The hardware setup includes:
- ESP8266 NodeMCU development board.
- MQ-137 ammonia gas sensor.
- Supporting resistor and electronic components.
- Appropriate power supply.

### Connection Details

Document the actual sensor pin configuration,
power connections and signal connections here.

Include a wiring diagram to illustrate the
hardware configuration.

## Implementation

### 1. Microcontroller Configuration
The ESP8266 NodeMCU is configured to connect
to the wireless network.

### 2. Sensor Data Acquisition
The MQ-137 sensor signal is read by the ESP8266
through its analog input.

### 3. Sensor Data Processing
The collected sensor readings are processed
using the configured sensor calibration parameters.

### 4. MQTT Communication
The ESP8266 publishes the processed sensor
information to the configured MQTT topic.

### 5. Home Assistant Integration
Home Assistant receives the published MQTT
messages and displays the sensor information.

### 6. Monitoring
The sensor readings are made available through
the monitoring dashboard.

## Testing & Troubleshooting

### Testing Activities

- Verified ESP8266 wireless connectivity.
- Checked sensor readings through serial monitoring.
- Verified MQTT message transmission.
- Checked sensor data reception in Home Assistant.
- Monitored sensor readings for consistency.

### Troubleshooting

Document technical issues encountered during
development and the corrective actions taken.

| Issue | Investigation / Action |
|---|---|
| MQTT communication failure | Check Wi-Fi connectivity and broker configuration |
| <img width="756" height="85" alt="Screenshot 2026-12-04 090353" src="https://github.com/user-attachments/assets/2035a6c4-c1a0-4e77-89cc-d13b0a6fc6f8" /> |
| Activated Sensors Overlapping | Check ID registered on sensors |
| <img width="590" height="342" alt="Screenshot 2026-12-04 090110" src="https://github.com/user-attachments/assets/83582e58-f6b2-47a4-93f0-19a90ddf3e74" /> |
| Incorrect sensor readings | Review sensor wiring and calibration parameters |
| <img width="749" height="348" alt="Screenshot 2026-12-04 092338" src="https://github.com/user-attachments/assets/74fd8a84-c211-4511-9bac-aa937539c2ce" /> |
| Missing dashboard data | Verify MQTT topic and Home Assistant configuration |
| <img width="861" height="393" alt="image" src="https://github.com/user-attachments/assets/e4693ccb-1035-42e1-a0da-a0dba0f7edc1" /> |


### Results

By following the allowed threshold, the values should be bewteen 1.0ppm to 5.0ppm

<img width="532" height="302" alt="Screenshot 2026-12-04 090737" src="https://github.com/user-attachments/assets/ae9f8ff8-df59-497e-b1d6-85c8ca86505c" />


## Disclaimer

This repository is intended for educational and
professional portfolio purposes.

Project documentation and code are provided to
demonstrate technical knowledge and implementation
concepts.

No confidential company information, credentials,
private network configurations or restricted
workplace data should be included.


