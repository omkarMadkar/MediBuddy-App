---

````markdown
# 🩺 MediBuddy – Health Monitoring App

A modern **Flutter application** for **real-time health monitoring** using an **ESP32-based IoT health sensor**.  
MediBuddy connects seamlessly via Bluetooth to capture vitals like **Heart Rate (BPM)** and **SpO₂**, providing live data visualization, risk analysis, and a sleek glassmorphism UI.

---

## 🌟 Features

### 🧠 Core
- Real-time health monitoring from ESP32 sensors
- Bluetooth connectivity and auto-reconnect
- Disease risk assessment based on medical parameters
- Elegant UI with glassmorphism and animations

### ❤️ Health Monitoring
- Live BPM & SpO₂ display
- Real-time line charts for vitals
- Device connection status with battery level
- Responsive layout for phones and tablets

### 🔍 Risk Assessment
- Multi-step heart disease prediction form
- Inputs: age, gender, smoking, BP, cholesterol, diabetes, chest pain, HDL/LDL/TG, fasting glucose
- Instant risk score and recommendations

### 🎨 UI Design
- Splash screen with logo animation
- Dashboard with modular cards
- Bluetooth pairing/connection page
- Settings for preferences and device management

---

## 🧩 Tech Stack

### ⚙️ Flutter Dependencies
```yaml
dependencies:
  flutter_bluetooth_serial: ^0.4.0
  fl_chart: ^0.64.0
  font_awesome_flutter: ^10.4.0
  json_annotation: ^4.8.1
  shared_preferences: ^2.2.0
  permission_handler: ^11.0.0
````

### 🏗️ Architecture Overview

* **Models** → HealthData, PredictionData
* **Services** → Bluetooth communication layer
* **Components** → Reusable UI widgets (cards, charts, status)
* **Pages** → Splash, Dashboard, Bluetooth Connection, Disease Prediction
* **Theme** → Centralized color and typography setup

---

## 📁 App Structure

```bash
lib/
├─ main.dart
├─ models/
│  ├─ health_data.dart
│  └─ prediction_data.dart
├─ services/
│  └─ bluetooth_service.dart
├─ pages/
│  ├─ splash_screen.dart
│  ├─ bluetooth_connection_page.dart
│  ├─ dashboard.dart
│  ├─ heart_disease_form.dart
│  ├─ prediction_result_page.dart
│  └─ settings_page.dart
├─ components/
│  ├─ health_card.dart
│  ├─ health_line_chart.dart
│  └─ device_status_card.dart
└─ theme/
   └─ app_theme.dart
```

---

## 🔌 ESP32 Integration

### 🧠 Hardware Features

* **Sensor:** MAX30105 Heart Rate & SpO₂ sensor
* **Communication:** Bluetooth Classic (Serial)
* **Display:** 128×64 OLED screen
* **Data Format:** JSON packets sent to app

### 📡 Sample JSON Data

```json
{
  "timestamp": 1724567890,
  "heartRate": 78,
  "spo2": 97,
  "validHR": 1,
  "validSpO2": 1
}
```

### 🛠️ Supported Commands

| Command  | Description                     |
| -------- | ------------------------------- |
| `status` | Returns current sensor readings |
| `info`   | Returns device info JSON        |
| `reset`  | Reboots ESP32 device            |

### ⚙️ ESP32 Firmware Snippet

*(Full code is stored at `firmware/esp32/esp32_health_pro.ino`)*

```cpp
#include <Wire.h>
#include "MAX30105.h"
#include "heartRate.h"
#include "spo2_algorithm.h"
#include "BluetoothSerial.h"
#include <U8g2lib.h>

U8G2_SSD1306_128X64_NONAME_F_HW_I2C u8g2(U8G2_R0, U8X8_PIN_NONE);
MAX30105 particleSensor;
BluetoothSerial SerialBT;

// Initialization and data loop functions...
```

---

## 🚀 Getting Started

### 🔧 Prerequisites

* Flutter SDK 3.7.2+
* Android Studio / VS Code
* ESP32 with MAX30105 sensor
* Android device with Bluetooth

### 📦 Installation

```bash
flutter pub get
flutter packages pub run build_runner build
flutter run
```

### ⚙️ ESP32 Setup

1. Flash the ESP32 firmware (`firmware/esp32/esp32_health_pro.ino`)
2. Set Bluetooth name to **ESP32-Health-Pro**
3. Power on ESP32 → open MediBuddy → tap **Scan Devices**
4. Connect and start monitoring!

---

## 📱 App Usage

### 🩸 Health Monitoring

1. Connect to ESP32
2. Place finger on MAX30105 sensor
3. View live BPM & SpO₂ data with charts

### 🧮 Risk Assessment

1. Go to **Disease Prediction**
2. Complete the multi-step form
3. View personalized results instantly

### ⚙️ Settings

* Manage Bluetooth preferences
* Control auto-sync and data privacy

---

## 🎨 Design Highlights

* Glassmorphism card UI
* Gradient backgrounds
* Smooth transitions and shadows
* Adaptive layouts for all screen sizes

---

## 🔐 Privacy & Security

* All health data stored **locally**
* No external server usage
* Encrypted Bluetooth transmission
* Explicit user consent for every operation

---

## 🧰 Troubleshooting

| Issue                    | Possible Fix                                   |
| ------------------------ | ---------------------------------------------- |
| Bluetooth not connecting | Restart device & app, re-pair ESP32            |
| No readings              | Ensure proper finger placement & stable sensor |
| Build errors             | Run `flutter clean` and re-fetch dependencies  |

---

## 🗺️ Roadmap

* [ ] Cloud data sync
* [ ] Historical data analytics
* [ ] Multi-user support
* [ ] Wearable integration
* [ ] AI-based health anomaly detection

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m "Add amazing feature"`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request 🎉

---

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 💬 Support

* Open an issue on [GitHub Issues](https://github.com/omkarMadkar/MediBuddy-App/issues)
* Email the dev team
* Refer to the Troubleshooting section above

---

## 🧭 Credits

Developed with ❤️ by **Omkar Madkar**
👨‍💻 [GitHub Profile](https://github.com/omkarMadkar)

```
```
