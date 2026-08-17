# Project 2: ESP32 BLE Motor Controller

> BLE-controlled BLDC motor driver with mobile app integration and real-time telemetry

![3D Render](./images/board-3d.png)

---

## 📋 Overview

A compact BLDC motor controller board that receives commands over Bluetooth Low Energy from a mobile app. Designed for electric skateboard / small robotics applications.

**Key Achievements:**
- 📱 BLE control range: **15 meters** (line of sight)
- ⚡ Max output: **36V / 20A continuous** (peak 30A for 10 seconds)
- 📊 Real-time telemetry: speed, current, temperature, battery
- 💰 BOM cost: **$12.50** at 1K qty

---

## 🔧 Technical Specifications

| Parameter | Value |
|-----------|-------|
| MCU | ESP32-WROOM-32E (dual-core, 240MHz, BLE + WiFi) |
| Motor Driver | DRV8302 (3-phase BLDC, 2.3A gate drive) |
| MOSFETs | 6× IRFH7440 (40V, 100A, 1.1mΩ) |
| Current Sense | INA240 (high-side, bidirectional) |
| Power Input | 6S LiPo (22-25.2V) |
| PCB | 4-layer, 40×35mm, 2oz copper, FR-4 |
| Firmware | C++, ESP-IDF, custom BLDC commutation |

---

## 🏗️ Hardware Design

### Design Highlights

- **Power handling:** 2oz copper + thermal vias under MOSFETs for heat dissipation
- **Current sensing:** INA240 high-side sense with 2mΩ shunt resistor
- **Protection:** Reverse polarity (ideal diode), overcurrent (hardware comparator cutoff), thermal shutdown
- **Layout:** High-current paths kept short and wide; signal ground separated from power ground at single point

---

## 💻 Firmware

### Architecture

```
firmware/
├── main/
│   ├── main.c              # Application entry
│   ├── bldc_control.c      # Field-oriented control (FOC)
│   ├── ble_service.c       # BLE GATT server
│   ├── telemetry.c         # Real-time data streaming
│   └── protection.c        # Overcurrent/thermal protection
├── components/
│   ├── drv8302/            # Motor driver interface
│   ├── ina240/             # Current sensor driver
│   └── ble_profile/        # BLE GATT profile definitions
└── CMakeLists.txt
```

### Key Code Snippet: BLE Command Handler

```cpp
/* Handle incoming BLE commands from mobile app */
static void ble_command_handler(uint8_t *data, uint16_t len) {
    ble_command_t cmd = (ble_command_t)data[0];

    switch (cmd) {
    case CMD_SET_SPEED:
        target_rpm = (data[1] << 8) | data[2];
        bldc_set_target_speed(target_rpm);
        break;
    case CMD_GET_TELEMETRY:
        ble_send_telemetry();  // Send speed, current, temp, battery
        break;
    case CMD_ESTOP:
        bldc_emergency_stop();
        ESP_LOGW(TAG, "Emergency stop triggered via BLE");
        break;
    default:
        ESP_LOGE(TAG, "Unknown command: 0x%02X", cmd);
    }
}
```

> Full firmware: [firmware/](./firmware/)

---

## 🧪 Test Results

| Test | Result | Conditions |
|------|--------|-----------|
| Max speed | 8,000 RPM | 36V, no load |
| Continuous current | 20A @ 45°C temp rise | 25°C ambient |
| Efficiency | 94% | 5000 RPM, 15A load |
| BLE latency | 8ms (command → motor response) | 5m distance |
| Overcurrent cutoff | <100µs | Hardware comparator |

---

## 📸 Photos

| Assembled Board | Running Test | Thermal Image |
|:---:|:---:|:---:|
| ![Photo 1](./images/photo-assembled.jpg) | ![Photo 2](./images/photo-running.jpg) | ![Photo 3](./images/thermal.png) |

---

## 🛠️ Tools

- **PCB Design:** Altium Designer 24
- **Firmware:** ESP-IDF v5.1, VS Code
- **Testing:** Oscilloscope (Rigol DS1054Z), Current probe, Thermal camera
- **Mobile App:** Flutter (for BLE communication demo)
