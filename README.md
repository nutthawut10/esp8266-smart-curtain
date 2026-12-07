<div align="center">

![ESP8266 Smart Curtain Hero Banner](docs/images/hero-banner.png)

# ESP8266 Smart Curtain / ม่านอัจฉริยะ ESP8266

**Automated ESP8266 Stepper Motor Roller-Blind & Curtain Controller with Home Assistant MQTT Auto-Discovery, WiFiManager, SPIFFS Persistence & ArduinoOTA**

*ระบบควบคุมม่านม้วน/ม่านอัตโนมัติด้วย ESP8266 และสเต็ปเปอร์มอเตอร์ 28BYJ-48 รองรับ Home Assistant MQTT Auto-Discovery, ตั้งค่าผ่าน WiFiManager, บันทึกตำแหน่งบน SPIFFS และอัปเดตเฟิร์มแวร์ไร้สายผ่าน ArduinoOTA*

<p>
  <img src="https://img.shields.io/badge/Platform-ESP8266-0284C7?style=flat-square&logo=espressif&logoColor=white" alt="ESP8266" />
  <img src="https://img.shields.io/badge/Language-Arduino%20C++-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino C++" />
  <img src="https://img.shields.io/badge/Protocol-MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT" />
  <img src="https://img.shields.io/badge/Smart%20Home-Home%20Assistant-41BDF5?style=flat-square&logo=homeassistant&logoColor=white" alt="Home Assistant" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="MIT License" />
</p>

</div>

---

## English Documentation

### Overview
**ESP8266 Smart Curtain** is a lightweight IoT firmware for motorized roller blinds and curtains built on the ESP8266 microcontroller and a `28BYJ-48` stepper motor (ULN2003 driver). On first boot, the device creates a captive-portal Wi-Fi Access Point via **WiFiManager** so you can enter your Wi-Fi credentials, MQTT broker settings, and device name without hardcoding secrets into the sketch. Configuration and calibrated open/close limits are persisted in **SPIFFS** (`/config.json`), and entities are published automatically to **Home Assistant** via MQTT Discovery.

### Key Features
- **Home Assistant MQTT Auto-Discovery**: Automatically registers the `cover` (blind) entity plus calibration/maintenance switches (`Set Open`, `Set Closed`, `Reset Limits`, `WiFi AP`, `Full Reset`).
- **Captive Portal Provisioning (`WiFiManager`)**: Configure Wi-Fi, device name, and MQTT broker IP/port/credentials from a browser on first boot—zero hardcoded network credentials.
- **Persistent Position & Limit Calibration (`SPIFFS`)**: Saves `currentPosition`, `minPosition`, and `maxPosition` in `/config.json` via `ConfigHelper` so limits survive power cycles.
- **Coil Power-Saving Cutoff**: Automatically de-energizes stepper motor coils (`D1`, `D2`, `D3`, `D5`) when stopped to prevent overheating and reduce standby power.
- **Over-The-Air Firmware Updates (`ArduinoOTA`)**: Update firmware wirelessly over your local network using the configured device hostname.

### Tech Stack & Architecture
| Component | Technology / Library | Purpose |
| :--- | :--- | :--- |
| **MCU** | ESP8266 (NodeMCU / Wemos D1 Mini) | Main Wi-Fi microcontroller |
| **Motor** | 28BYJ-48 Stepper + ULN2003 (`Stepper_28BYJ_48`) | Curtain/blind actuation on pins `D1, D3, D2, D5` |
| **Provisioning** | `WiFiManager` + `ESP8266WebServer` | First-boot AP setup portal (`Blinds-<ChipID>`) |
| **Messaging** | `PubSubClient` (MQTT, 2048-byte buffer) | Home Assistant discovery, state & commands |
| **Storage** | `FS.h` (SPIFFS) + `ArduinoJson` (v6) | Persistent `/config.json` state & broker config |
| **Updates** | `ArduinoOTA` | Wireless firmware flashing |

```text
Home Assistant  <──(MQTT Discovery / Commands)──>  MQTT Broker
                                                        │
                                                        ▼
Browser Setup ──(WiFiManager AP)──> ESP8266 (Curtain.ino + SPIFFS) ──> ULN2003 + 28BYJ-48 Stepper
```

### Project Structure
```text
esp8266-smart-curtain/
├── Curtain/
│   ├── Curtain.ino          # Main firmware: WiFiManager, MQTT HA discovery, stepper loop, OTA
│   ├── ConfigHelper.h       # Config struct & SPIFFS helper class declaration
│   ├── ConfigHelper.cpp     # JSON load/save/delete persistence on SPIFFS (/config.json)
│   └── My_Helper.h          # Topic buffers, motor pins, status constants, runtime config vars
├── docs/
│   └── images/
│       └── hero-banner.png  # Project hero banner
├── .gitignore
├── LICENSE
└── README.md
```

### Setup & Usage
1. **Install Required Arduino Libraries** *(vendor libraries are intentionally excluded from this repo)*:
   - **ESP8266 Board Package** (`ESP8266WiFi`, `ESP8266WebServer`, `ArduinoOTA`, `FS`)
   - `Stepper_28BYJ_48`
   - `WiFiManager` (tzapu)
   - `PubSubClient` (Nick O'Leary)
   - `ArduinoJson` (v6.x by Benoit Blanchon)
2. **Wire the Hardware**:
   - Connect ULN2003 driver inputs `IN1..IN4` to ESP8266 pins `D1`, `D3`, `D2`, `D5` and supply a stable 5V power source.
3. **Configure AP Password & Flash**:
   - Open `Curtain/Curtain.ino` in Arduino IDE.
   - Update `appass` in `Curtain/My_Helper.h` before flashing.
   - Select your ESP8266 board (e.g., NodeMCU 1.0) with SPIFFS enabled and upload.
4. **First-Boot Provisioning**:
   - Connect to Wi-Fi AP `Blinds-<ChipID>` using your configured `appass`.
   - Enter your Wi-Fi SSID/password, Device Name, and MQTT Broker IP, Port, Username, and Password.
   - The device restarts, connects to MQTT, and appears automatically in **Home Assistant**.
5. **Calibrate Limits**:
   - Move the blind to fully open and toggle **Set Open** in Home Assistant; move to fully closed and toggle **Set Closed**.

### Security Notes
- No Wi-Fi SSIDs, Wi-Fi passwords, MQTT broker IPs, or MQTT credentials are hardcoded in this repository; all credentials are provisioned at runtime via WiFiManager and stored locally on device SPIFFS.
- Change the default setup portal password (`appass` in `Curtain/My_Helper.h`) before deploying.
- MQTT password output on the Serial Monitor is masked (`********`).
- For production networks, consider enabling `ArduinoOTA.setPassword(...)` and isolating IoT devices on a dedicated VLAN.

---

## เอกสารภาษาไทย (Thai Documentation)

### ภาพรวมโปรเจกต์
**ESP8266 Smart Curtain** เป็นเฟิร์มแวร์ IoT สำหรับควบคุมม่านม้วนหรือม่านอัตโนมัติโดยใช้บอร์ด **ESP8266** ร่วมกับสเต็ปเปอร์มอเตอร์ **28BYJ-48** (ขับผ่านโมดูล ULN2003) เมื่อเปิดเครื่องครั้งแรก อุปกรณ์จะสร้าง Access Point ผ่าน **WiFiManager** เพื่อให้ผู้ใช้กรอกข้อมูล Wi-Fi, ชื่ออุปกรณ์ และค่า MQTT Broker ผ่านเว็บเบราว์เซอร์ได้ทันทีโดยไม่ต้องแก้โค้ด ค่าทั้งหมดและตำแหน่งเปิด-ปิดจะถูกบันทึกไว้ใน **SPIFFS** (`/config.json`) และเชื่อมต่อเข้ากับ **Home Assistant** อัตโนมัติผ่าน MQTT Auto-Discovery

### ฟีเจอร์หลัก
- **รองรับ Home Assistant MQTT Auto-Discovery**: สร้างเอนทิตีม่าน (`cover`) และสวิตช์ตั้งค่า (`Set Open`, `Set Closed`, `Reset Limits`, `WiFi AP`, `Full Reset`) ให้อัตโนมัติ
- **ตั้งค่าผ่านหน้าเว็บครั้งแรก (`WiFiManager`)**: กรอก Wi-Fi และข้อมูล MQTT Broker ได้จากมือถือหรือคอมพิวเตอร์โดยไม่ต้องฝังรหัสผ่านไว้ในซอร์สโค้ด
- **บันทึกตำแหน่งและค่าขีดจำกัดลงหน่วยความจำ (`SPIFFS`)**: จดจำตำแหน่งปัจจุบัน (`currentPosition`), ตำแหน่งเปิดสุด (`minPosition`) และปิดสุด (`maxPosition`) แม้ไฟดับ
- **ตัดไฟขดลวดมอเตอร์เมื่อหยุดทำงาน**: ลดความร้อนและประหยัดพลังงานเมื่อม่านไม่ได้เคลื่อนที่
- **อัปเดตเฟิร์มแวร์ไร้สาย (`ArduinoOTA`)**: อัปโหลดโค้ดใหม่ผ่าน Wi-Fi ได้โดยไม่ต้องต่อสาย USB

### การติดตั้งและใช้งาน
1. **ติดตั้งไลบรารีที่จำเป็นใน Arduino IDE** *(ไม่รวมโฟลเดอร์ `libraries/` ในรีโพเพื่อความสะอาด)*:
   - บอร์ดแพ็กเกจ `esp8266` (`ESP8266WiFi`, `ESP8266WebServer`, `ArduinoOTA`, `FS`)
   - `Stepper_28BYJ_48`, `WiFiManager`, `PubSubClient`, `ArduinoJson` (เวอร์ชัน 6)
2. **ต่อวงจร**: ต่อขา `IN1..IN4` ของบอร์ดขับ ULN2003 เข้ากับขา `D1`, `D3`, `D2`, `D5` ของ ESP8266 พร้อมแหล่งจ่ายไฟ 5V
3. **เปลี่ยนรหัส AP เริ่มต้นและอัปโหลด**: แก้ไขค่า `appass` ใน `Curtain/My_Helper.h` แล้วอัปโหลดไฟล์ `Curtain/Curtain.ino` ลงบอร์ด ESP8266
4. **ตั้งค่าผ่าน WiFiManager**: เชื่อมต่อ Wi-Fi ชื่อ `Blinds-<ChipID>` กรอกข้อมูล Wi-Fi และ MQTT Broker จากนั้นอุปกรณ์จะรีสตาร์ทและปรากฏใน Home Assistant อัตโนมัติ
5. **คาลิเบรตระยะเปิด-ปิด**: กดสั่งเปิดจนสุดแล้วเปิดสวิตช์ `Set Open` และปิดจนสุดแล้วเปิดสวิตช์ `Set Closed` ใน Home Assistant

### ข้อควรระวังด้านความปลอดภัย
- ไม่มีรหัสผ่าน Wi-Fi หรือข้อมูล MQTT จริงถูกฝังอยู่ในซอร์สโค้ด ค่าทั้งหมดตั้งค่าขณะทำงานผ่าน WiFiManager
- ควรเปลี่ยนรหัสผ่าน AP เริ่มต้น (`appass`) ใน `Curtain/My_Helper.h` ก่อนใช้งานจริง
- ซ่อนรหัสผ่าน MQTT ไม่ให้แสดงเป็นข้อความปกติบน Serial Monitor (`********`)
- แนะนำให้ตั้งรหัสผ่านสำหรับ `ArduinoOTA` และแยกเครือข่ายอุปกรณ์ IoT ไว้ใน VLAN เฉพาะ

---

## License / สัญญาอนุญาต
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
