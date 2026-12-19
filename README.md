<div align="center">

# Real-Time Multisensor Room Monitoring System
### FreeRTOS & ESP-IDF on ESP32

[![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP--IDF%20v5.2.1-blue.svg)](https://platformio.org/)
[![FreeRTOS](https://img.shields.io/badge/FreeRTOS-v10.4.3-orange.svg)](https://www.freertos.org/)
[![Unit Tests](https://img.shields.io/badge/Unit%20Tests-13%2F13%20Passing-brightgreen.svg)](#unit-testing)
[![Static Analysis](https://img.shields.io/badge/Static%20Analysis-cppcheck-blueviolet.svg)](#static-code-analysis)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

A robust, real-time embedded room-monitoring system designed for the ESP32 microcontroller using native **Espressif IoT Development Framework (ESP-IDF v5.2.1)** and **FreeRTOS** primitives. Built as part of Mindanao State University - Iligan Institute of Technology (MSU-IIT) BCA152 Microcontrollers Laboratory Activity No. 1.

---

## Project Overview

The **Real-Time Multisensor Room Monitoring System** acquires environmental data (temperature, humidity, ambient light, motion) from multiple sensors in real time and presents interactive feedback via an SSD1306 OLED display, audible alarm buzzer, and serial diagnostic streams. The system features a centralized **ACTIVE / INACTIVE** power management state machine that automatically powers down the display after 15 seconds of inactivity and instantly reactivates upon motion detection.

All application logic is implemented without Arduino abstractions, relying strictly on native ESP-IDF drivers (`driver/gpio.h`, `driver/i2c.h`, `driver/adc.h`) and core FreeRTOS primitives (`xQueue`, `xSemaphore`, `xEventGroup`, `vTaskDelayUntil`).


[The detailed laboratory report is documented here](docs/laboratory-report.md)


---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Learning Objectives](#learning-objectives)
- [System Architecture](#system-architecture)
- [Hardware / Simulated Components](#hardware--simulated-components)
- [Pin Configuration](#pin-configuration)
- [Task Design & Inter-Task Communication](#task-design)
- [State Machine](#state-machine)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Unit Testing & Static Code Analysis](#unit-testing)
- [Functional Verification & Demo Screenshots](#functional-verification)
- [Engineering Decisions, Limitations & Future Work](#engineering-decisions)
- [References and Acknowledgments](#references-and-acknowledgments)

---

## Features

- **Concurrent Multi-Tasking Architecture:** 6 dedicated FreeRTOS tasks operating under deterministic priority scheduling.
- **Precise Periodic Sensor Sampling:** `SensorTask` utilizes `vTaskDelayUntil()` to eliminate timing drift while sampling DHT22 and LDR.
- **Interactive Rotary Encoder Navigation:** `InputTask` processes quadrature pulses to cycle display pages (`TEMPERATURE` -> `HUMIDITY` -> `LIGHT` -> `MOTION` -> `TEMPERATURE`).
- **OLED Display Subsystem:** Native ESP-IDF I2C driver driving a 128x64 SSD1306 display owned exclusively by `DisplayTask`.
- **Safety-Critical Temperature Alarm:** `AlarmTask` continuously evaluates temperature against safety limits (18.0 °C to 30.0 °C) and controls a hardware buzzer.
- **Power-Saving State Machine:** `StateTask` manages a 15-second inactivity timeout, switching between `ACTIVE` (full rendering) and `INACTIVE` (OLED powered down, reduced I2C bus traffic).
- **Thread-Safe IPC & Synchronization:** Shared UART output protected by binary mutex (`serialMutex`), multi-task event signaling managed by FreeRTOS Event Group (`systemEventGroup`).
- **Automated Unit Testing & Static Analysis:** 13 hardware-independent unit tests using Unity and zero-warning static analysis.

---

## Learning Objectives

1. Design concurrent firmware using native ESP-IDF and C/C++ without Arduino abstractions.
2. Structure FreeRTOS applications across independent modular source files.
3. Apply deterministic FreeRTOS task priority scheduling and justify urgency bounds.
4. Implement inter-task communication using FreeRTOS queues and event group bit signaling.
5. Protect shared hardware resources against race conditions using FreeRTOS mutexes.
6. Enforce drift-free periodic execution using `vTaskDelayUntil()`.
7. Implement state machines for embedded power-aware systems.
8. Separate hardware-independent decision logic for automated unit testing.

---


### Wokwi Simulation Circuit Diagram
The hardware topology interfaces the ESP32 with environmental sensors and user peripherals:

![Wokwi Simulation Circuit Diagram](https://github.com/user-attachments/assets/70ab2821-c8ec-4558-8aec-1cdbd5fc1d94)


## System Architecture


```mermaid
flowchart TD
    subgraph Sensors ["Sensors & Inputs"]
        DHT22["DHT22 (Temp & Humidity)\n[GPIO 4]"]
        LDR["Photoresistor LDR\n[GPIO 34 / ADC1_CH6]"]
        Encoder["Rotary Encoder\n[GPIO 18 / 19 / 5]"]
        PIR["PIR Motion Sensor\n[GPIO 27]"]
    end

    subgraph ESP32 ["ESP32 Microcontroller (ESP-IDF / FreeRTOS)"]
        RTOS["FreeRTOS Kernel & Core Tasks"]
    end

    subgraph Actuators ["Actuators & Outputs"]
        OLED["SSD1306 128x64 OLED\n[I2C0: GPIO 21 / 22]"]
        Buzzer["Audible Alarm Buzzer\n[GPIO 25]"]
        Serial["UART Serial Monitor\n[TX/RX]"]
    end

    DHT22 -->|1-Wire| ESP32
    LDR -->|Analog| ESP32
    Encoder -->|GPIO Pulse| ESP32
    PIR -->|Digital HIGH/LOW| ESP32

    ESP32 -->|I2C Master| OLED
    ESP32 -->|GPIO Level| Buzzer
    ESP32 -->|UART Driver| Serial
```

---

## FreeRTOS Architecture

Data flow and synchronization across the 6 tasks:

```mermaid
flowchart TD
    SensorTask["SensorTask\n(Priority 2, 2000ms)"]
    InputTask["InputTask\n(Priority 3, 10ms)"]
    MotionTask["MotionTask\n(Priority 3, 50ms)"]
    AlarmTask["AlarmTask\n(Priority 2)"]
    StateTask["StateTask\n(Priority 2, 200ms)"]
    DisplayTask["DisplayTask\n(Priority 1)"]

    SQ[("sensorQueue\n[SensorData]")]
    AQ[("alarmQueue\n[SensorData]")]
    NQ[("navQueue\n[NavigationEvent]")]
    EG{"systemEventGroup\nBIT0: ACTIVE\nBIT1: MOTION\nBIT2: ALARM"}
    MX[["serialMutex\n(UART Protection)"]]

    SensorTask -->|xQueueSend| SQ
    SensorTask -->|xQueueSend| AQ
    InputTask -->|xQueueSend| NQ
    MotionTask -->|Set/Clear BIT1| EG

    SQ -->|xQueueReceive| DisplayTask
    NQ -->|xQueueReceive| DisplayTask
    AQ -->|xQueueReceive| AlarmTask

    AlarmTask -->|Set/Clear BIT2| EG
    StateTask -->|Set/Clear BIT0| EG

    SensorTask -.->|xSemaphoreTake/Give| MX
    InputTask -.->|xSemaphoreTake/Give| MX
    MotionTask -.->|xSemaphoreTake/Give| MX
    AlarmTask -.->|xSemaphoreTake/Give| MX
    StateTask -.->|xSemaphoreTake/Give| MX
    DisplayTask -.->|Read BIT0 & BIT2| EG
```

---

## Hardware / Simulated Components

| Component | Wokwi Model Type | ESP32 Connection | Functional Purpose |
| :--- | :--- | :--- | :--- |
| **ESP32** | `board-esp32-devkit-c-v4` | Main Microcontroller | Executes ESP-IDF firmware & FreeRTOS tasks |
| **DHT22** | `wokwi-dht22` | GPIO 4 | Measures ambient temperature (°C) and relative humidity (%) |
| **Photoresistor** | `wokwi-photoresistor-sensor` | GPIO 34 (ADC1_CH6) | Measures ambient light intensity (0-100%) |
| **Rotary Encoder** | `wokwi-ky-040` | CLK: GPIO 18, DT: GPIO 19, SW: GPIO 5 | User page navigation input |
| **PIR Sensor** | `wokwi-pir-motion-sensor` | GPIO 27 | Motion detection for system activation |
| **SSD1306 OLED** | `wokwi-ssd1306` | SDA: GPIO 21, SCL: GPIO 22 | Displays active measurement page & alarm banner |
| **Buzzer** | `wokwi-buzzer` | GPIO 25 | Emits audible warning on temperature alarm |

---

## Pin Configuration

| GPIO Pin | Function / Peripheral | Direction | Configuration Notes |
| :--- | :--- | :--- | :--- |
| **GPIO 4** | DHT22 Data | Open-Drain / In-Out | Microsecond pulse protocol with pull-up |
| **GPIO 18** | Encoder CLK | Input | Internal Pull-Up enabled |
| **GPIO 19** | Encoder DT | Input | Internal Pull-Up enabled |
| **GPIO 5** | Encoder Pushbutton (SW) | Input | Internal Pull-Up enabled |
| **GPIO 21** | I2C0 SDA (OLED) | Open-Drain Output | 400 kHz I2C Master speed |
| **GPIO 22** | I2C0 SCL (OLED) | Open-Drain Output | 400 kHz I2C Master speed |
| **GPIO 25** | Alarm Buzzer | Output | High = Sound ON, Low = Sound OFF |
| **GPIO 27** | PIR Motion Output | Input | Internal Pull-Down enabled |
| **GPIO 34** | LDR Analog Input | Analog Input | ADC1 Channel 6, 12-bit width (0-4095) |

---

## Task Design

| Task Name | Priority | Trigger / Period | Primary Responsibility | Blocked Condition |
| :--- | :---: | :--- | :--- | :--- |
| **MotionTask** | 3 | Periodic (50 ms) | Polls PIR pin; sets/clears `EVENT_MOTION` bit | `vTaskDelay` |
| **InputTask** | 3 | Periodic (10 ms) | Decodes quadrature encoder pulses; pushes to `navQueue` | `vTaskDelay` |
| **SensorTask** | 2 | Periodic (2000 ms) | Samples DHT22 & LDR; pushes readings to queues | `vTaskDelayUntil` |
| **AlarmTask** | 2 | Sensor Event | Evaluates temperature against bounds; toggles buzzer | `xQueueReceive(alarmQueue)` |
| **StateTask** | 2 | Periodic (200 ms) | Evaluates 15s inactivity timeout; manages `SystemState` | `vTaskDelay` |
| **DisplayTask** | 1 | Queue Event / 100ms | Renders active page on SSD1306 OLED | `xQueueReceive` timeout |

---

## Inter-Task Communication

1. **`sensorQueue` (`QueueHandle_t`):** Holds up to 5 `SensorData` structs for `DisplayTask`.
2. **`alarmQueue` (`QueueHandle_t`):** Holds up to 5 `SensorData` structs for `AlarmTask`.
3. **`navQueue` (`QueueHandle_t`):** Holds up to 10 `NavigationEvent` items (`NEXT`, `PREVIOUS`) sent from `InputTask` to `DisplayTask`.
4. **`systemEventGroup` (`EventGroupHandle_t`):** Bitmask for real-time system events:
   - `EVENT_ACTIVE (BIT0)`: High when system is ACTIVE; cleared on 15s inactivity timeout.
   - `EVENT_MOTION (BIT1)`: High during active PIR motion detection.
   - `EVENT_ALARM (BIT2)`: High when temperature violates bounds (< 18.0 °C or > 30.0 °C).
5. **`serialMutex` (`SemaphoreHandle_t`):** Binary mutex ensuring exclusive access to UART serial printing.

---

## State Machine

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: System Initialization
    ACTIVE --> INACTIVE: 15s Inactivity Timeout (No Motion)
    INACTIVE --> ACTIVE: Motion Detected (PIR HIGH)

    note right of ACTIVE
        - OLED Display Enabled
        - Full Page Rendering
        - Alarm Active
        - Encoder Navigation Active
    end note

    note left of INACTIVE
        - OLED Powered Off (0xAE)
        - Display Rendering Halted
        - PIR Monitoring Active
        - Alarm Silenced
    end note
```

---

## Repository Structure

```
bca152-freertos-multisensor-acompanado/
├── CMakeLists.txt
├── platformio.ini
├── diagram.json
├── wokwi.toml
├── README.md
├── Laboratory Activity 1.pdf
├── include/
│   ├── sensors.h
│   ├── display.h
│   ├── input.h
│   ├── alarm.h
│   ├── motion.h
│   ├── system_state.h
│   └── rtos_objects.h
├── src/
│   ├── main.cpp
│   ├── sensors.cpp
│   ├── display.cpp
│   ├── input.cpp
│   ├── alarm.cpp
│   ├── motion.cpp
│   ├── system_state.cpp
│   └── rtos_objects.cpp
├── test/
│   ├── mocks/                  # Native host mocks for ESP-IDF & FreeRTOS
│   ├── test_alarm/
│   │   └── test_alarm.cpp
│   ├── test_navigation/
│   │   └── test_navigation.cpp
│   └── test_state_machine/
│       └── test_state_machine.cpp
├── images/
│   ├── Unit Tests.PNG
│   └── Static Code Analysis.PNG
└── docs/
    ├── laboratory-report.md
    ├── wokwi_verification.md
    ├── wokwi-circuit-diagram.png
    ├── screenshot-normal-operation.png
    ├── screenshot-alarm-active.png
    └── screenshot-motion-detected.png
```

---

## Getting Started

### Prerequisites

- [PlatformIO Core CLI](https://docs.platformio.org/en/latest/core/index.html) or PlatformIO IDE extension for VS Code.
- [Wokwi Simulator Extension](https://wokwi.com/) for Visual Studio Code (optional for simulation).

---

## Building & Flashing the Project

Compile the firmware for the ESP32 target using PlatformIO CLI:

```cmd
pio run -e esp32dev
```

Expected Output:
```
BUILD SUCCESSFUL
RAM:   3.6% (used 11840 bytes from 327680 bytes)
Flash: 21.6% (used 226193 bytes from 1048576 bytes)
```

To flash the firmware to a physical ESP32 and open the serial monitor (115200 baud):

```cmd
pio run -e esp32dev -t upload
pio device monitor -b 115200
```

---

## Running the Wokwi Simulation

1. Open the project folder in VS Code with the Wokwi extension installed.
2. Open `diagram.json`.
3. Click **Start Simulation** (or press `F5`).
4. Interact with DHT22 slider, LDR slider, PIR motion switch, and Rotary Encoder dial.

---

## Unit Testing

Run the automated test suites covering pure hardware-independent decision logic:

```powershell
pio test
```

### Verified Test Cases (13 Total)

- **Alarm Logic Tests (`test/test_alarm/test_alarm.cpp`):**
  1. `test_temperature_below_lower_threshold` (`< 18.0 °C` → `LOW_TEMPERATURE`)
  2. `test_temperature_exactly_lower_threshold` (`= 18.0 °C` → `NORMAL`)
  3. `test_temperature_normal_value` (`25.4 °C` → `NORMAL`)
  4. `test_temperature_exactly_upper_threshold` (`= 30.0 °C` → `NORMAL`)
  5. `test_temperature_above_upper_threshold` (`> 30.0 °C` → `HIGH_TEMPERATURE`)
- **Navigation Tests (`test/test_navigation/test_navigation.cpp`):**
  1. `test_navigation_forward_transitions` (`TEMP` → `HUM` → `LIGHT` → `MOTION`)
  2. `test_navigation_forward_wraparound` (`MOTION` → `TEMP`)
  3. `test_navigation_reverse_transitions` (`MOTION` → `LIGHT` → `HUM` → `TEMP`)
  4. `test_navigation_reverse_wraparound` (`TEMP` → `MOTION`)
- **State Machine Tests (`test/test_state_machine/test_state_machine.cpp`):**
  1. `test_state_active_no_timeout` (`ACTIVE` + `<15s` → `ACTIVE`)
  2. `test_state_active_timeout` (`ACTIVE` + `≥15s` → `INACTIVE`)
  3. `test_state_inactive_no_motion` (`INACTIVE` + `no motion` → `INACTIVE`)
  4. `test_state_inactive_motion` (`INACTIVE` + `motion` → `ACTIVE`)

### Unit Test Output
> All 13 Unity unit tests across `test_alarm`, `test_navigation`, and `test_state_machine` execute and pass on the `native` environment, verifying the core decision logic independently of ESP32 hardware.

![Unit Tests Output](images/Unit%20Tests.PNG)

---

## Static Code Analysis

Run static code analysis using PlatformIO:

```powershell
pio check
```

All source code compiles cleanly under ESP-IDF 5.2.1 strict warning checks.

### Static Code Analysis Output
> PlatformIO's `cppcheck` static analyzer inspects the codebase for potential bugs, unused code, and style issues, confirming zero defects.

![Static Code Analysis Output](images/Static%20Code%20Analysis.PNG)

---

## Functional Verification

All 10 required functional test cases (FT-01 to FT-10) have been empirically verified in Wokwi. Detailed records are documented in [docs/wokwi_verification.md](docs/wokwi_verification.md).

---

## System Demo Screenshots

The following screenshots were captured from the Wokwi simulation running the compiled ESP-IDF firmware.

### 1. Normal Operation — Temperature Display (24.0 °C)
> System starts in `ACTIVE` state. OLED shows `ROOM MONITOR` with live temperature reading. Serial monitor confirms periodic sensor sampling.

![Normal Operation](docs/screenshot-normal-operation.png)

---

### 2. Alarm State — Temperature Out of Range (41.6 °C HIGH)
> DHT22 temperature raised above 30.0 °C threshold. OLED banner changes to `ROOM MONITOR [ALARM]`. AlarmTask activates buzzer (GPIO 25) and logs `[ALARM] WARNING` to Serial Monitor.

![Alarm Active](docs/screenshot-alarm-active.png)

---

### 3. Motion Detection — System Restored to ACTIVE
> PIR sensor triggered HIGH via Wokwi "Simulate motion" control. MotionTask sets `EVENT_MOTION` bit. StateTask restores system to `ACTIVE` state and re-enables OLED rendering.

![Motion Detected](docs/screenshot-motion-detected.png)

---

## Engineering Decisions

1. **Native ESP-IDF I2C Driver for SSD1306:** Replaced heavy third-party graphics libraries with a lightweight 150-line ESP-IDF native I2C master driver and bitmap font renderer, eliminating external git dependencies.
2. **`vTaskDelayUntil()` for Periodic Sampling:** Ensures precise $2000\,\text{ms}$ sampling periods without cumulative timing drift caused by sensor reading execution delays.
3. **Queue Separation for Consumers:** Dedicated `sensorQueue` and `alarmQueue` allow `DisplayTask` (Priority 1) and `AlarmTask` (Priority 2) to consume data independently without message stealing.
4. **Mutex-Protected Serial Diagnostic Logs:** Guarantees non-interleaved, readable UART output across 6 concurrent tasks.

---

## Limitations

- Simulation environment relies on Wokwi's component models for DHT22 timing and LDR ADC behavior.
- Real-world ADC inputs would require non-linear calibration for precise lux conversion.

---

## Future Improvements

- Add Non-Volatile Storage (NVS) support to store user-configured alarm temperature thresholds.
- Integrate Wi-Fi / MQTT telemetry task for cloud-based remote room monitoring.

---

## Troubleshooting

- **`pio check -e esp32dev` fails with `as: unrecognized option '--dynconfig=xtensa_esp32.so'`:**
  This occurs on Windows when another toolchain (e.g., MinGW, MSYS2, or Git) is ahead of the Xtensa toolchain in `PATH`. Either run `pio check` (which uses the default `native` environment) or prepend the Xtensa `bin` directory in your `cmd` session:
  ```cmd
  set PATH=C:\Users\User\.platformio\packages\toolchain-xtensa-esp-elf\bin;%PATH%
  pio check -e esp32dev
  ```

---

## References and Acknowledgments

- **Manual:** Mindanao State University - Iligan Institute of Technology, Dept. of Computer Applications, BCA152 Microcontrollers Activity No. 1, prepared by Asst. Prof. Paul Rodolf P. Castor, M.Sc.
- **Framework:** Espressif Systems ESP-IDF v5.2.1 & FreeRTOS kernel documentation.
- **Simulator:** Wokwi ESP32 Simulator.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
