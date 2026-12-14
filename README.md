# RF-Sense — Intelligent Portable RF Environment Mapping System

<p align="center">
  <strong>A portable ESP32-based Wi-Fi environment monitoring, coverage analysis, and geographic mapping platform.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?logo=espressif" alt="ESP32">
  <img src="https://img.shields.io/badge/Firmware-Arduino%20C%2B%2B-00979D?logo=arduino" alt="Arduino C++">
  <img src="https://img.shields.io/badge/Communication-Wi--Fi-green" alt="Wi-Fi">
  <img src="https://img.shields.io/badge/Band-2.4%20GHz-orange" alt="2.4 GHz">
  <img src="https://img.shields.io/badge/Project-ESPION%202026-purple" alt="ESPION 2026">
</p>

---

## 1. Overview

**RF-Sense** is an intelligent, portable wireless environment monitoring and mapping system developed as part of the ESPION 2026 project.

The system is designed to observe wireless activity in the 2.4 GHz Wi-Fi environment, analyse signal strength and channel distribution, estimate network congestion, and associate collected observations with geographical coordinates.

RF-Sense combines an ESP32-based hardware node with GPS positioning, local data storage, a backend server, and a web-based monitoring dashboard.

The collected information can be used to understand wireless coverage variations, identify areas with relatively weak Wi-Fi signals, observe access-point density, and support wireless network planning.

The project aims to make wireless environment assessment more accessible through an affordable, portable, and expandable embedded monitoring platform.

## 2. Problem Statement

The increasing number of wireless devices, Wi-Fi access points, smartphones, and IoT systems has increased the complexity of modern wireless environments.

In densely populated environments such as educational institutions, offices, and commercial buildings, users may experience:

- Variations in Wi-Fi signal strength.
- Weak wireless coverage in certain locations.
- High access-point density.
- Channel overlap and potential congestion.
- Difficulty identifying areas with poor wireless connectivity.
- Limited access to affordable, location-based wireless monitoring tools.

Professional spectrum-analysis equipment can be expensive and may not be practical for routine field surveys.

RF-Sense addresses this problem by providing a portable system that collects wireless network observations, associates them with location and time information, and visualises the results through a web application.

## 3. Proposed Solution

RF-Sense uses an ESP32 microcontroller as its primary hardware processing and communication unit.

The current prototype uses the ESP32's integrated 2.4 GHz Wi-Fi radio to scan nearby Wi-Fi networks and obtain information such as:

- Received Signal Strength Indicator (RSSI).
- Nearby Wi-Fi access-point count.
- Detected network identifiers.
- Wi-Fi channel information.
- Target network signal strength.
- Estimated channel congestion.
- Recommended Wi-Fi channel.

A NEO-6M GPS module provides geographical coordinates and time information. The ESP32 combines these observations with environmental readings from a DHT11 sensor.

The collected data can be stored locally on a MicroSD card and transmitted through Wi-Fi to the backend server.

The web application processes and presents the incoming information through interactive dashboards, survey management, analytics, historical records, and map-based visualisation.

## 4. System Architecture

```text
       SURROUNDING WI-FI ENVIRONMENT
                    |
                    v
          ESP32 WI-FI SCANNING
                    |
                    v
       SIGNAL & NETWORK ANALYSIS
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
       RSSI       AP Count    Channels
        |           |           |
        +-----------+-----------+
                    |
                    v
          CONGESTION ESTIMATION
                    |
                    v
          GPS LOCATION TAGGING
                    |
                    v
          DATA COLLECTION NODE
                    |
          +---------+---------+
          |                   |
          v                   v
      MICROSD STORAGE     WI-FI DATA
                              |
                              v
                       BACKEND SERVER
                              |
                              v
                       WEB APPLICATION
                              |
          +-------------------+------------------+
          |                   |                  |
          v                   v                  v
     LIVE DASHBOARD       RF MAPS             ANALYTICS
```

## 5. Key Features

| Feature | Description |
|---|---|
| Wi-Fi Environment Scanning | Scans nearby 2.4 GHz Wi-Fi networks. |
| Signal Strength Monitoring | Collects RSSI values to assess Wi-Fi signal quality. |
| Access-Point Detection | Estimates the number of nearby detected access points. |
| Channel Analysis | Observes Wi-Fi channel distribution. |
| Congestion Estimation | Estimates channel congestion using detected network information. |
| GPS Integration | Associates measurements with geographical coordinates. |
| Live Dashboard | Displays current hardware and network telemetry. |
| RF Mapping | Visualises collected location-tagged observations. |
| Survey Management | Allows surveys to be started, stopped, and reviewed. |
| Local Data Logging | Stores survey records on a MicroSD card. |
| Environmental Monitoring | Collects temperature and humidity using DHT11. |
| Hardware Alerts | Uses LEDs to indicate system and signal conditions. |

## 6. Hardware Components

The current prototype consists of the following components:

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main microcontroller and Wi-Fi scanning unit |
| NEO-6M GPS Module | Geographic positioning and timestamp information |
| MicroSD Card Module | Local survey data storage |
| DHT11 Sensor | Temperature and humidity monitoring |
| Push Button | Survey start/stop control |
| Green LED | System status indication |
| Red LED | Signal warning indication |
| USB Power Supply | Powers the prototype during development |

### Hardware Pin Configuration

| Component | ESP32 Pin |
|---|---|
| GPS TX → ESP32 RX | GPIO 16 |
| GPS RX ← ESP32 TX | GPIO 17 |
| MicroSD CS | GPIO 5 |
| MicroSD SCK | GPIO 18 |
| MicroSD MISO | GPIO 19 |
| MicroSD MOSI | GPIO 23 |
| DHT11 Data | GPIO 27 |
| Push Button | GPIO 14 |
| Green LED | GPIO 32 |
| Red LED | GPIO 33 |

**Important:** Connect the grounds of all modules together. Use appropriate voltage levels for each breakout board and never apply 5 V directly to ESP32 GPIO pins.

## 7. Software and Technology Stack

### Embedded Firmware
- Arduino IDE
- C/C++
- ESP32 Arduino Core
- Wi-Fi scanning and HTTP communication
- TinyGPSPlus
- DHT sensor library
- SPI and SD libraries

### Backend
- Python
- FastAPI / REST API
- HTTP-based device communication
- Backend data ingestion and device management

### Frontend
- React
- JavaScript
- Web-based dashboard
- Interactive RF maps and analytics

### Data and Communication
- Wi-Fi
- HTTP REST API
- JSON data exchange
- MicroSD CSV logging
- GPS-based location tagging

## 8. How the System Works

**Step 1 — Wi-Fi Environment Scanning**

The ESP32 scans the surrounding 2.4 GHz Wi-Fi environment and collects network information, including RSSI, channel, and detected access-point count.

**Step 2 — Signal Analysis**

The collected network information is processed to classify signal quality and estimate wireless channel congestion.

**Step 3 — GPS Positioning**

The NEO-6M GPS module provides latitude, longitude, and time information for location-tagged observations.

**Step 4 — Data Storage**

Survey records are stored locally using the MicroSD card when the storage module is available.

**Step 5 — Backend Communication**

The ESP32 connects to a configured Wi-Fi network and transmits data to the backend server through HTTP requests.

**Step 6 — Web Visualisation**

The frontend retrieves the processed information and displays live telemetry, survey records, network analytics, and geographic observations.

## 9. Repository Structure

The repository can be organised as follows:

```text
RF-Sense/
│
├── firmware/
│   └── rf_sense_esp32/
│       ├── rf_sense_esp32.ino
│       ├── secrets.example.h
│       └── secrets.h
│
├── backend/
│   └── Backend source code
│
├── frontend/
│   └── Frontend source code
│
├── hardware/
│   ├── circuit-diagram.png
│   └── hardware-details.md
│
├── docs/
│   ├── project-report.pdf
│   └── system-architecture.png
│
├── .gitignore
└── README.md
```

*This is a suggested structure. Adjust it to match the folders and files actually present in your repository.*

## 10. Installation and Setup

### Prerequisites

- Arduino IDE.
- ESP32 board package by Espressif Systems.
- ESP32 DevKit V1.
- Required hardware modules.
- Python environment for the backend.
- Node.js and npm for the frontend.

### Step 1 — Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/RF-Sense.git
cd RF-Sense
```

Replace `YOUR-USERNAME` with your GitHub username.

### Step 2 — Configure Arduino IDE

Install the ESP32 board package using the Arduino Boards Manager.

Select:

```text
Board: ESP32 Dev Module
```

Install these libraries through the Arduino Library Manager:

- TinyGPSPlus
- DHT sensor library by Adafruit
- Adafruit Unified Sensor (dependency for the DHT library)

The following libraries are normally provided by the ESP32 Arduino Core:

- WiFi.h
- HTTPClient.h
- HardwareSerial.h
- SPI.h
- SD.h

### Step 3 — Configure Device Credentials

Create a local file named `secrets.h` in the firmware sketch folder.

Use the following template:

```cpp
#pragma once

#define SECRET_WIFI_SSID "YOUR_WIFI_NAME"
#define SECRET_WIFI_PASS "YOUR_WIFI_PASSWORD"

#define SECRET_BACKEND_BASE_URL "http://YOUR_PC_IP:8000"

#define SECRET_BACKEND_INGEST_URL \
"http://YOUR_PC_IP:8000/api/ingest-rf-data"

#define SECRET_DEVICE_AUTH_TOKEN "YOUR_DEVICE_TOKEN"

#define SECRET_DEVICE_ID "RF-SENSE-001"

#define SECRET_TARGET_SSID "YOUR_TARGET_WIFI"
```

Replace the example values with your actual network and backend configuration.

**Security:** Never upload your real `secrets.h`, Wi-Fi password, or device authentication token to GitHub. Commit only `secrets.example.h`.

### Step 4 — Upload Firmware

1. Connect the ESP32 to your computer using USB.
2. Select the correct ESP32 board.
3. Select the appropriate COM port.
4. Open `rf_sense_esp32.ino`.
5. Verify the code and upload it.
6. Open Serial Monitor at 115200 baud.
7. Check the Wi-Fi, GPS, and MicroSD initialization messages.

### Step 5 — Connect the Backend and Frontend

Configure the backend URL in `secrets.h` using your computer's local network IP address.

Start the backend server and frontend application according to their respective project configurations.

Ensure that the ESP32 and computer are connected to a network that allows communication between them.

## 11. Device-to-Backend API Communication

The current firmware uses HTTP requests for device communication.

The configured API routes include:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/ingest-rf-data` | POST | Transmits measurement data |
| `/api/devices/{device_id}/active-survey` | GET | Retrieves active survey information |
| `/api/devices/{device_id}/toggle-survey` | POST | Toggles survey state |

Device authentication is provided through the `X-Device-Token` request header.

The backend must implement compatible routes and response formats for successful communication.

## 12. Current Implementation and Limitations

RF-Sense is currently a Wi-Fi environment monitoring prototype.

The current firmware uses the ESP32's internal Wi-Fi radio to observe nearby Wi-Fi networks. Therefore, the measurements primarily describe detected Wi-Fi network conditions rather than broadband RF power.

Important limitations include:

- The current prototype does not perform full-spectrum RF analysis.
- RSSI measurements are specific to detected Wi-Fi networks.
- The system cannot reliably identify Bluetooth, Zigbee, or other non-Wi-Fi transmissions through ordinary Wi-Fi scanning.
- GPS accuracy may decrease indoors or in locations with obstructed satellite visibility.
- Congestion values are estimates based on observed network information, not direct measurements of channel utilisation.
- Heatmap quality depends on the number, accuracy, and geographic distribution of collected observations.

### Future RF-Sensing Expansion

The proposed next stage is to integrate a dedicated RF sensing front end consisting of:

- A 2.4 GHz antenna.
- A suitable 2.4 GHz band-pass filter.
- An RF power detector, such as AD8317 or an equivalent device.
- ESP32 ADC-based measurement acquisition.
- RF signal processing and noise-floor estimation.

This would extend the system beyond Wi-Fi network scanning toward direct RF energy measurement. It would still require calibration and suitable receiver hardware for meaningful measurements.

## 13. Future Improvements

Potential future development directions include:

- Dedicated RF power detection and calibrated RF measurements.
- Improved GPS-based spatial mapping.
- More detailed channel utilisation analysis.
- Advanced RF activity classification.
- Machine-learning-based anomaly detection.
- Historical RF trend analysis.
- Improved heatmap interpolation and spatial resolution.
- Battery-powered portable hardware enclosure.
- Support for additional RF frequency bands through suitable external receiver modules.

## 14. Applications

RF-Sense can be developed for applications such as:

- Campus Wi-Fi coverage assessment.
- Wireless network planning.
- Identification of weak-signal areas.
- Wireless environment surveys.
- Network congestion observation.
- IoT deployment planning.
- Location-based wireless data analysis.
- RF environment research and experimentation.

## 15. Project Information

| Detail | Information |
|---|---|
| Project Name | RF-Sense |
| Full Name | Intelligent Portable RF Environment Mapping System |
| Project Event | ESPION 2026 |
| Project Category | IoT / Embedded Systems / Wireless Monitoring |
| Controller | ESP32 DevKit V1 |
| Primary Band | 2.4 GHz Wi-Fi |
| Firmware | Arduino C/C++ |
| Communication | Wi-Fi and HTTP |
| Positioning | NEO-6M GPS |

## 16. Contributors

Developed as a collaborative engineering project for ESPION 2026.

- **Archisman Roy**
- **Anwesha Pal**
- **Raj Kiran Mishra**
- **Ritika Mahato**

---

<p align="center">
  <strong>RF-Sense — Sense. Analyse. Map.</strong><br>
  <em>Making wireless environments more understandable through embedded intelligence.</em>
</p>
