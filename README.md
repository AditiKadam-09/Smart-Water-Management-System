# 💧 Smart Water Management System

An ESP32 controller that keeps a water tank filled automatically from two level sensors, and lets you switch three valves remotely through Firebase.

<!-- Add a photo of your circuit or a wiring diagram and save it as docs/circuit.jpg -->
![Circuit](circuit.png)

## Features
- **Automatic filling:** pump 1 turns off at HIGH level and runs at MID and LOW
- **Live status:** water level (`LOW` / `MID` / `HIGH`) and pump state are pushed to Firebase every second
- **Remote valves:** three valves are read from Firebase and switched on or off
- **Smart second pump:** pump 2 runs only while at least one valve is open

## How it works
```
Level sensors ──► ESP32 ──► Pump 1 (fills the tank)
                    │
                    ├──► Firebase Realtime Database  (/water/level, /water/pump_status)
                    │
                    └◄── Firebase  (/water/valves/valve1..3) ──► Valves 1-3 + Pump 2
```

## Hardware and pins
| Part | GPIO |
|---|---|
| Low-level sensor | 12 |
| High-level sensor | 13 |
| Pump 1 | 25 |
| Pump 2 | 26 |
| Valve 1 | 27 |
| Valve 2 | 14 |
| Valve 3 | 33 |

## Firebase data layout
| Path | Written by | Values |
|---|---|---|
| `/water/level` | ESP32 | `LOW`, `MID`, `HIGH` |
| `/water/pump_status` | ESP32 | `ON`, `OFF` |
| `/water/valves/valve1` to `valve3` | Your app or console | `ON`, `OFF` |

## Tech stack
ESP32 · Arduino (C++) · Firebase Realtime Database · Firebase_ESP_Client library

## Setup
1. Install the Arduino IDE and the ESP32 board package.
2. Install the **Firebase Arduino Client Library for ESP8266 and ESP32** (`Firebase_ESP_Client`) from the Library Manager.
3. Open `IoT_Project.ino` and fill in these values at the top of the file:
   ```cpp
   #define WIFI_SSID ""
   #define WIFI_PASSWORD ""
   #define API_KEY ""
   #define DATABASE_URL ""
   #define USER_EMAIL ""
   #define USER_PASSWORD ""
   ```
   Never commit your real credentials.
4. In Firebase, create a Realtime Database and an email/password user, then add the three valve paths.
5. Select your ESP32 board, upload, and open the Serial Monitor at 115200 baud.

## Docs
Poster, presentation and the 20-page report are in this repo (`project poster.pdf`, `project ppt.pptx`, `project report.pdf`).
