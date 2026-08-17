# STM32 Low-Power IoT Sensor Node

> 4-layer PCB with STM32L031 + LoRa, designed for 2-year battery life in IP67 enclosure

![Board Top View](./images/board-top-3d.png)
![Board Bottom View](./images/board-bottom-3d.png)

---

## 📋 Overview

A battery-powered wireless sensor node designed for agricultural/environmental monitoring. Transmits temperature, humidity, and soil moisture data via LoRa to a gateway up to 5km away.

**Key Achievements:**
- ⚡ Average current consumption: **12µA** (sleep mode) / **8mA** (TX peak)
- 🔋 2-year battery life with single CR123A (1500mAh)
- 📡 LoRa range: 5km (rural), 1km (urban)
- 💰 BOM cost: **$4.20** at 1K qty

---

## 🔧 Technical Specifications

| Parameter | Value |
|-----------|-------|
| MCU | STM32L031K6U6 (Cortex-M0+, 32MHz, 32KB Flash, 8KB RAM) |
| Radio | Semtech SX1276 (LoRa, 433MHz) |
| Sensors | SHT40 (Temp/Humidity), Capacitive Soil Moisture |
| Power | CR123A 1500mAh + TPS62740 (step-down, 90% eff.) |
| PCB | 4-layer, 50×30mm, FR-4, 1.6mm |
| Interface | SWD (debug), UART (config) |
| Firmware | C, STM32 HAL, bare-metal (no RTOS) |

---

## 🏗️ Hardware Design

### Schematic

![Schematic Preview](./images/schematic-preview.png)

> Full schematic PDF: [schematic.pdf](./schematics/schematic.pdf)

### PCB Layout

| Layer | Image |
|-------|-------|
| Top (components + routing) | ![Top Layer](./images/layer-top.png) |
| Inner 1 (GND plane) | ![Inner 1](./images/layer-inner1.png) |
| Inner 2 (Power plane) | ![Inner 2](./images/layer-inner2.png) |
| Bottom (routing + components) | ![Bottom](./images/layer-bottom.png) |

### Design Highlights

- **Low-power architecture:** TPS62740 step-down converter (200nA IQ), MCU in STOP mode with RTC wakeup
- **RF design:** 50Ω matched microstrip feedline, ground vias fence around antenna area
- **Layout optimization:** Decoupling caps placed <3mm from each VDD pin, crystal load caps optimized
- **Manufacturing:** All components 0603+ (hand-assembly friendly for prototyping), 0.3mm vias (standard PCB spec)

---

## 💻 Firmware

### Architecture

```
firmware/
├── Core/
│   ├── Inc/           # Header files
│   └── Src/           # Source files
│       ├── main.c     # Application entry point
│       ├── sensor.c   # SHT40 + soil moisture driver
│       ├── radio.c    # SX1276 LoRa driver
│       ├── power.c    # Power management (sleep/wakeup)
│       └── timer.c    # RTC wakeup configuration
├── Drivers/
│   ├── STM32L0xx_HAL/ # ST HAL drivers
│   └── SX1276/        # LoRa radio driver
└── README.md
```

### Key Code Snippet: Power Management

```c
/* Enter STOP mode with RTC wakeup (every 15 minutes) */
void enter_low_power(uint32_t sleep_seconds) {
    /* Configure RTC wakeup timer */
    HAL_RTCEx_SetWakeUpTimer_IT(&hrtc, sleep_seconds, RTC_WAKEUPCLOCK_CK_SPRE_16BITS);

    /* Enter STOP mode (lowest power, retains RAM) */
    HAL_PWR_EnterSTOPMode(PWR_LOWPOWERREGULATOR_ON, PWR_STOPENTRY_WFI);

    /* After wakeup: reconfigure system clock */
    SystemClock_Config();
}
```

### Key Code Snippet: Sensor Reading

```c
/* Read SHT40 temperature and humidity */
sensor_status_t read_sht40(float *temp, float *humidity) {
    uint8_t cmd = SHT40_MEASURE_HIGHREP;
    uint8_t raw_data[6];

    /* Send measurement command */
    if (HAL_I2C_Master_Transmit(&hi2c1, SHT40_ADDR, &cmd, 1, 100) != HAL_OK)
        return SENSOR_ERR_I2C;

    HAL_Delay(10);  /* Measurement takes ~8.5ms */

    /* Read 6 bytes: temp(2) + CRC(1) + humi(2) + CRC(1) */
    if (HAL_I2C_Master_Receive(&hi2c1, SHT40_ADDR, raw_data, 6, 100) != HAL_OK)
        return SENSOR_ERR_I2C;

    /* Convert raw values */
    *temp = -45.0f + 175.0f * (raw_data[0] << 8 | raw_data[1]) / 65535.0f;
    *humidity = 100.0f * (raw_data[3] << 8 | raw_data[4]) / 65535.0f;

    return SENSOR_OK;
}
```

> Full firmware source: [firmware/](./firmware/)

---

## 📦 BOM (Bill of Materials)

| Ref | Part | Qty | Unit Cost (1K) | Supplier |
|-----|------|-----|----------------|----------|
| U1 | STM32L031K6U6 | 1 | $1.20 | LCSC |
| U2 | SX1276IMLTRT | 1 | $2.10 | Mouser |
| U3 | SHT40-AD1B-R2 | 1 | $0.45 | Digi-Key |
| U4 | TPS62740DSSR | 1 | $0.85 | TI |
| BAT1 | CR123A holder | 1 | $0.15 | LCSC |
| ... | ... | ... | ... | ... |
| **Total** | | | **$4.20** | |

> Full BOM with part numbers: [BOM.csv](./bom.csv)

---

## 📸 Prototype Photos

| Assembled Board (Top) | Assembled Board (Bottom) | In Enclosure |
|:---:|:---:|:---:|
| ![Photo 1](./images/photo-top.jpg) | ![Photo 2](./images/photo-bottom.jpg) | ![Photo 3](./images/photo-enclosure.jpg) |

---

## 🧪 Test Results

| Test Item | Result | Notes |
|-----------|--------|-------|
| Power consumption (sleep) | 12µA | RTC running, all sensors off |
| Power consumption (TX) | 8mA @ 3V | LoRa TX, 14dBm, 433MHz |
| LoRa range (rural) | 5.2km | Line of sight, -118dBm RSSI |
| Temperature accuracy | ±0.2°C | vs. Fluke reference |
| Humidity accuracy | ±1.8% RH | vs. reference sensor |
| Battery life (calculated) | 24 months | 15-min interval, CR123A |

---

## 🛠️ Tools Used

- **PCB Design:** KiCad 7
- **Firmware IDE:** STM32CubeIDE
- **Debugging:** ST-Link V2, Saleae Logic Analyzer
- **RF Testing:** HackRF One (spectrum analyzer), VNA (antenna matching)
- **Version Control:** Git

---

## 📄 Files in This Repository

```
project-01-stm32-iot-sensor/
├── README.md                  # This file
├── schematics/
│   └── schematic.pdf          # Full schematic (PDF)
├── gerbers/
│   ├── preview.png            # Gerber visual preview
│   └── (gerber files omitted to save space)
├── images/
│   ├── board-top-3d.png       # 3D render (top)
│   ├── board-bottom-3d.png    # 3D render (bottom)
│   ├── layer-top.png          # Top copper layer
│   ├── layer-inner1.png       # Inner layer 1 (GND)
│   ├── layer-inner2.png       # Inner layer 2 (PWR)
│   ├── layer-bottom.png       # Bottom copper layer
│   ├── schematic-preview.png  # Schematic overview
│   ├── photo-top.jpg          # Assembled board photo (top)
│   ├── photo-bottom.jpg       # Assembled board photo (bottom)
│   └── photo-enclosure.jpg    # Board in enclosure
├── firmware/
│   ├── Core/                  # Application code
│   ├── Drivers/               # HAL + radio drivers
│   └── README.md              # Firmware build instructions
└── bom.csv                    # Bill of materials
```

---

## 📝 Project Notes

This project was designed for [client type / personal project / etc.]. The design went through 3 PCB revisions:
- **Rev 1:** Initial prototype, verified basic functionality
- **Rev 2:** Optimized power routing, added ESD protection
- **Rev 3:** Final production version, optimized for DFM

**Lessons learned:**
- Initial LoRa range was only 1km due to poor ground plane design; adding ground via fence improved to 5km
- SHT40 placement near MCU caused +0.5°C thermal offset; moved to board edge in Rev 2

---

## 📜 License

Hardware design files are released under [CERN-OHL-W v2](https://ohwr.org/cern_ohl_w_v2.txt).  
Firmware code is released under [MIT License](./firmware/LICENSE).
