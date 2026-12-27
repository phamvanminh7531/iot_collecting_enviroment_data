<div align="center">

# 📡 IoT Environmental Data Collection via LoRa

**Arduino + ESP32 LoRa Environmental Sensor Telemetry System Sending Data to Firebase RTDB & ThingsBoard**

[![C++](https://img.shields.io/badge/C++-Arduino_%2F_ESP32-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://www.arduino.cc/)
[![LoRa](https://img.shields.io/badge/Wireless-LoRa_UART-1F2937?style=for-the-badge)](https://lora-alliance.org/)
[![Firebase](https://img.shields.io/badge/Cloud-Firebase_RTDB-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![ThingsBoard](https://img.shields.io/badge/IoT-ThingsBoard-305680?style=for-the-badge)](https://thingsboard.io/)

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>
  <a href="./README.md">Tiếng Việt</a> | <strong>English</strong>
</p>

</div>

---

## 📖 Overview

This IoT system pairs an **Arduino transmitter node** reading multiple environmental sensors with an **ESP32 receiver node** linked via **LoRa (`SoftwareSerial`)**. Every 6 seconds, JSON telemetry is transmitted wirelessly and forwarded over Wi-Fi to either **Firebase Realtime Database** or **ThingsBoard**.

```mermaid
flowchart LR
    S["Sensors<br/>DHT22, DS18B20, Air,<br/>UV, EC/pH"] --> TX["Transmitter (Arduino)<br/>Phat/Phat.ino"]
    TX -->|"JSON via SoftwareSerial<br/>(Pins 2/3) + LoRa (6s)"| RX["Receiver (ESP32)<br/>SoftwareSerial (Pins 2/4)"]
    RX -->|"Wi-Fi"| FB["Firebase RTDB<br/>(/Sensores/)"]
    RX -->|"Wi-Fi Telemetry"| TB["ThingsBoard Cloud<br/>(demo.thingsboard.io)"]
```

---

## 🔌 Hardware Pinout (`Phat/Phat.ino`)

| Measurement | Sensor / Input | Arduino Pin | JSON Key Sent |
| --- | --- | :-: | :-: |
| Air Quality | Analog Air Sensor | `A0` | `a` |
| Humidity & Air Temp | **DHT22** (`DHT.h`) | `A3` | `h`, `t` |
| Light & UV Index | Analog UV Sensor | `A5` | `l`, `u` |
| Water Temperature | **DS18B20** (`OneWire` + `DallasTemperature`) | `D7` | `wt` |
| pH / EC | Analog EC Meter | `A1` | `ph` |
| LoRa UART (TX/RX) | `SoftwareSerial` (`9600` baud) | `D2`, `D3` *(ESP32 RX: `D2`, `D4`)* | — |

---

## 📁 Project Structure

```text
iot_collecting_enviroment_data/
├── Phat/
│   └── Phat.ino                       # Arduino transmitter reading sensors & sending JSON via LoRa
└── Thu/
    ├── esp32_firebase/
    │   └── esp32_firebase.ino         # ESP32 receiver forwarding data to Firebase RTDB
    └── esp32_thingsboard/
        └── esp32_thingsboard.ino      # ESP32 receiver forwarding telemetry to ThingsBoard
```

---

## 🚀 Setup & Flashing

### 1. Required Arduino IDE Libraries
- **Transmitter (`Phat.ino`):** `ArduinoJson` (v5 `StaticJsonBuffer`), `OneWire`, `DallasTemperature`, `DHT sensor library`, `SoftwareSerial`.
- **Firebase Receiver:** `ArduinoJson` (v6 `StaticJsonDocument`), `FirebaseESP32`, `WiFi`, `SoftwareSerial`.
- **ThingsBoard Receiver:** `ThingsBoard`, `ArduinoJson` (v6), `WiFi`, `SoftwareSerial`.

### 2. Configure Your Own Credentials
Replace the placeholder Wi-Fi and cloud credentials before flashing your ESP32:
- `WIFI_SSID`, `WIFI_PASSWORD`
- **Firebase:** `FIREBASE_HOST`, `FIREBASE_AUTH`
- **ThingsBoard:** `TOKEN`, `THINGSBOARD_SERVER`

---

## ⚠️ Technical & Security Notes
- **JSON key alignment between TX and RX:**
  - `Phat.ino` emits short keys: `a`, `h`, `t`, `l`, `u`, `wt`, `ph`.
  - `esp32_thingsboard.ino` reads `a`, `h`, `t`, `l`, **`uv`**, `wt`, `ph` — align **`u` ↔ `uv`** to forward UV readings.
  - `esp32_firebase.ino` reads full keys (`air`, `humidity`, `temp`, `light`, `uv`, `watertemp`, `ph`) — update key names to match `Phat.ino` if using Firebase.
- **Security:** The legacy `.ino` sketches contain hardcoded Wi-Fi/token constants. Rotate any active tokens and move credentials into an untracked `secrets.h` file before deploying.

---

<div align="center">
  Made with ❤️ by <strong>Pham Van Minh</strong>
</div>
