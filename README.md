<div align="center">

# 📡 IoT Environmental Data Collection via LoRa

**Hệ thống thu thập dữ liệu môi trường (không khí, nhiệt độ, độ ẩm, UV, nhiệt độ nước, pH) và truyền nhận qua LoRa lên Firebase / ThingsBoard**

[![C++](https://img.shields.io/badge/C++-Arduino_%2F_ESP32-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://www.arduino.cc/)
[![LoRa](https://img.shields.io/badge/Wireless-LoRa_UART-1F2937?style=for-the-badge)](https://lora-alliance.org/)
[![Firebase](https://img.shields.io/badge/Cloud-Firebase_RTDB-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![ThingsBoard](https://img.shields.io/badge/IoT-ThingsBoard-305680?style=for-the-badge)](https://thingsboard.io/)

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>
  <strong>Tiếng Việt</strong> | <a href="./README.en.md">English</a>
</p>

</div>

---

## 📖 Giới thiệu

Dự án IoT gồm **node phát (Arduino + cụm cảm biến môi trường)** gửi gói dữ liệu JSON qua **module LoRa (`SoftwareSerial`)** mỗi 6 giây, và **node thu (ESP32)** kết nối Wi-Fi để đẩy dữ liệu lên nền tảng đám mây (**Firebase Realtime Database** hoặc **ThingsBoard**).

```mermaid
flowchart LR
    S["Cụm cảm biến<br/>DHT22, DS18B20, Air,<br/>UV, EC/pH"] --> TX["Node Phát (Arduino)<br/>Phat/Phat.ino"]
    TX -->|"JSON qua SoftwareSerial<br/>(Chân 2/3) + LoRa (6s/lần)"| RX["Node Thu (ESP32)<br/>SoftwareSerial (Chân 2/4)"]
    RX -->|"Wi-Fi"| FB["Firebase RTDB<br/>(/Sensores/)"]
    RX -->|"Wi-Fi Telemetry"| TB["ThingsBoard Cloud<br/>(demo.thingsboard.io)"]
```

---

## 🔌 Phần cứng & Sơ đồ chân (từ `Phat/Phat.ino`)

| Thông số đo | Cảm biến / Tín hiệu | Chân kết nối (Arduino) | Khóa JSON phát đi |
| --- | --- | :-: | :-: |
| Chất lượng không khí | Analog Air Sensor | `A0` | `a` |
| Độ ẩm & Nhiệt độ không khí | **DHT22** (`DHT.h`) | `A3` | `h`, `t` |
| Ánh sáng & Chỉ số UV | Analog UV Sensor | `A5` | `l`, `u` |
| Nhiệt độ nước | **DS18B20** (`OneWire` + `DallasTemperature`) | `D7` | `wt` |
| Độ pH / EC | Analog EC Meter | `A1` | `ph` |
| Giao tiếp LoRa (TX/RX) | `SoftwareSerial` (baud `9600`) | `D2`, `D3` *(ESP32 thu: `D2`, `D4`)* | — |

---

## 📁 Cấu trúc thư mục

```text
iot_collecting_enviroment_data/
├── Phat/
│   └── Phat.ino                       # Firmware Arduino node phát (đọc cảm biến & gửi JSON qua LoRa)
└── Thu/
    ├── esp32_firebase/
    │   └── esp32_firebase.ino         # Firmware ESP32 node thu đẩy dữ liệu lên Firebase RTDB
    └── esp32_thingsboard/
        └── esp32_thingsboard.ino      # Firmware ESP32 node thu gửi telemetry lên ThingsBoard
```

---

## 🚀 Hướng dẫn nạp & cấu hình

### 1. Thư viện cần cài trong Arduino IDE
- **Node phát (`Phat.ino`):** `ArduinoJson` (v5 `StaticJsonBuffer`), `OneWire`, `DallasTemperature`, `DHT sensor library`, `SoftwareSerial`.
- **Node thu Firebase:** `ArduinoJson` (v6 `StaticJsonDocument`), `FirebaseESP32`, `WiFi`, `SoftwareSerial`.
- **Node thu ThingsBoard:** `ThingsBoard`, `ArduinoJson` (v6), `WiFi`, `SoftwareSerial`.

### 2. Cấu hình thông tin kết nối
Thay thế các hằng số Wi-Fi và khóa truy cập bằng thông tin của riêng bạn trước khi nạp code lên ESP32:
- `WIFI_SSID`, `WIFI_PASSWORD`
- **Firebase:** `FIREBASE_HOST`, `FIREBASE_AUTH`
- **ThingsBoard:** `TOKEN`, `THINGSBOARD_SERVER`

---

## ⚠️ Lưu ý kỹ thuật & Bảo mật
- **Khớp khóa JSON giữa node phát và node thu:**
  - `Phat.ino` đang gửi khóa rút gọn: `a`, `h`, `t`, `l`, `u`, `wt`, `ph`.
  - `esp32_thingsboard.ino` đọc: `a`, `h`, `t`, `l`, **`uv`**, `wt`, `ph` → cần đồng bộ **`u` ↔ `uv`** để nhận được chỉ số UV.
  - `esp32_firebase.ino` đọc khóa đầy đủ: `air`, `humidity`, `temp`, `light`, `uv`, `watertemp`, `ph` → cần đồng bộ khóa với `Phat.ino` khi dùng chế độ Firebase.
- **Bảo mật:** Các file `.ino` gốc hiện chứa thông tin Wi-Fi / token hardcoded — nên thay thế bằng placeholder hoặc tách ra file `secrets.h` (thêm vào `.gitignore`) và **xoay vòng (rotate)** các token cũ trước khi sử dụng thực tế.

---

<div align="center">
  Made with ❤️ by <strong>Phạm Văn Minh</strong>
</div>
