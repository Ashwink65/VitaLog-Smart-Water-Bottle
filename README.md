# VitaLog – Smart Water Bottle 💧

An IoT-enabled personal health and hydration monitoring system that tracks daily water intake and vital signs (Heart Rate, SpO₂, Body Temperature) seamlessly while drinking, syncing live data to a secure Firebase web dashboard.

## 🎯 Problem Statement
Traditional water bottles do not track hydration, and existing wearables require users to remember to wear and charge a separate device. VitaLog integrates hydration tracking and vital-sign monitoring into a single everyday object with motion-activated power saving.

## 🛠️ Tech Stack & Hardware
- **Microcontroller:** ESP32 WROOM
- **Sensors:**
  - **Load Cell + HX711 Amplifier** — Measures water weight variations for exact hydration tracking (ml)
  - **MLX90614** — Non-contact infrared body temperature sensor near the lid
  - **MAX30102** — Pulse oximeter & heart rate sensor (BPM & SpO₂)
  - **MPU6050** — Motion sensor for low-power wake-up trigger
- **Power:** 3.7V Li-ion Battery, TP4056 Charging Module, MT3608 5V Boost Converter
- **Backend & Auth:** Firebase Authentication & Firebase Realtime Database
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Three.js (3D background), Canvas API (live charts)

## ⚙️ How It Works
1. **Low-Power Sleep:** ESP32 stays in low-power sleep mode while the MPU6050 monitors for bottle movement.
2. **Wake-Up & Sensing:** When movement is detected, ESP32 wakes the I2C bus and sensors.
3. **Measurement:** Reads baseline vs. current weight (HX711) to compute water consumed, plus temperature (MLX90614) and Heart Rate / SpO₂ (MAX30102).
4. **Cloud Sync:** Transmits JSON telemetry over Wi-Fi to Firebase Realtime Database.
5. **Web Dashboard:** Authenticated users view live vitals, 8-hour trend charts, health alerts, and a medical profile.

## 📁 Repository Structure
```text
VitaLog-Smart-Water-Bottle/
├── README.md
├── .gitignore
└── website/
    ├── index.html          # Firebase Auth login & signup page
    ├── dashboard.html      # Live vitals & hydration dashboard
    └── config.example.js   # Firebase configuration template
```

## 🚀 Setup & Running Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/Ashwink65/VitaLog-Smart-Water-Bottle.git
   cd VitaLog-Smart-Water-Bottle
   ```
2. Create a Firebase project with **Email/Password Authentication** and **Realtime Database** enabled.
3. Copy `website/config.example.js` values into `website/index.html` and `website/dashboard.html` (replace `YOUR_FIREBASE_*` placeholders with your project credentials).
4. Open `website/index.html` in a browser or serve the `website/` folder with any static server (e.g., `npx serve website`).

## 👥 Team
- **Ashwin Kumar M** (ECE, SRM Institute of Science and Technology, Ramapuram)
- Jackson David, Abishek K, Nithin A V — Guided by Dr. Saravana Kumar
