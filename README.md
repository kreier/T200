# T200 - ESP32 based robots

![GitHub Release](https://img.shields.io/github/v/release/kreier/T200)
![GitHub License](https://img.shields.io/github/license/kreier/T200)

This robot car uses the ESP32 to control its actions. The hardware setup is similar, but the upgrades come in software. This is an upgrade from the Arduino Uno powered [T100](https://github.com/kreier/T100). Now WiFi and Bluetooth are built in, with significantly more memory and flash storage for programs.

![Robot](T200.jpg)

## Hardware and materials

All materials were ordered at [CỬA HÀNG IC ĐÂY RỒI](https://icdayroi.com/). This is the list:

1. [Khung Xe Robot](https://icdayroi.com/khung-xe-robot) 68.000₫
2. [Kít RF thu phát Wifi BLE ESP32](https://icdayroi.com/kit-rf-thu-phat-wifi-ble-esp32-nodemcu-luanode32) 180.000₫
3. [Mạch điều khiển động cơ DC DRV8833](https://icdayroi.com/mach-dieu-khien-dong-co-dc-drv8833) 20.000₫ motor driver
4. [Đế test board, bread board 85x55mm](https://icdayroi.com/de-test-board-bread-board-85x55mm) 15.000₫
5. [Jumper wires](https://icdayroi.com/bo-day-cam-test-board-65-soi) 19.000₫
6. [Đồng hồ đo Vôn (Volt) 3.5-30V](https://icdayroi.com/dong-ho-do-von-volt-3-5-30v) 22.000₫

This requires 324.000₫ or ~$14 USD. For higher speed and the use of PWM capabilities it is recommended to upgrade the power source:

7. [Pin Cell 18650 4200mAh 3.7V](https://icdayroi.com/pin-cell-18650-4200mah-3-7v) 2x 35.000₫
8. [Hộp đế pin 18650 loại 2 cell](https://icdayroi.com/hop-de-pin-18650-loai-2-cell) 7.000₫

## Wiring

The ESP32 drives the two DC motors through the **DRV8833** dual H-bridge motor driver:

| ESP32 Pin | Function | Connected To |
| --- | --- | --- |
| `GPIO 2` | Built-in status LED | Onboard LED (blinks fast when advertising, slow when connected) |
| `GPIO 16` | Motor A1 (`IN1`) | DRV8833 `IN1` (left motor) |
| `GPIO 17` | Motor A2 (`IN2`) | DRV8833 `IN2` (left motor) |
| `GPIO 18` | Motor B1 (`IN3`) | DRV8833 `IN3` (right motor) |
| `GPIO 19` | Motor B2 (`IN4`) | DRV8833 `IN4` (right motor) |
| `GND` | Common ground | DRV8833 `GND` and battery `-` |

```mermaid
flowchart LR
    BAT["2x 18650 Battery Pack"] -->|VM / GND| DRV["DRV8833 Motor Driver"]
    ESP["ESP32 DevKit"] -->|"GPIO 16 (A1)"| DRV
    ESP -->|"GPIO 17 (A2)"| DRV
    ESP -->|"GPIO 18 (B1)"| DRV
    ESP -->|"GPIO 19 (B2)"| DRV
    ESP -->|"GPIO 2"| LED["Status LED"]
    DRV -->|"OUT1 / OUT2"| ML["Left DC Motor"]
    DRV -->|"OUT3 / OUT4"| MR["Right DC Motor"]
```

## Building steps

1. Assemble the robot chassis and mount the two DC motors.
2. Wire the ESP32 (`GPIO 16, 17, 18, 19`) to the DRV8833 motor driver inputs and connect the motors to the DRV8833 outputs.
3. Open one of the sketches below in the Arduino IDE (with the **ESP32** board package installed; compatible with both `arduino-esp32` 2.x and 3.x):
   - [`T200_BLE_basic/T200_BLE_basic.ino`](T200_BLE_basic/T200_BLE_basic.ino)
   - [`T200_BLE_PWM/T200_BLE_PWM.ino`](T200_BLE_PWM/T200_BLE_PWM.ino)
4. Select your ESP32 board (for example, **DOIT ESP32 DEVKIT V1**) and upload the sketch.
5. Install the legacy [GoBLE – Bluetooth 4.0 Controller](https://apps.apple.com/us/app/goble-bluetooth-4-0-controller/id950937437) app on an iOS device (see the [GoBLE protocol reference](docs/protocol.md) for status and alternatives).
6. Open GoBLE and connect to **`T200 BLE basic`** or **`T200 BLE PWM`**.

## Software

### T200 BLE basic

[`T200_BLE_basic/`](T200_BLE_basic/) — Digital directional control over Bluetooth Low Energy using the GoBLE directional buttons (`1` forward, `2` right, `3` backward, `4` left). The onboard LED on `GPIO 2` blinks every 300 ms while waiting for a connection and every 3000 ms once connected.

### T200 BLE PWM

[`T200_BLE_PWM/`](T200_BLE_PWM/) — Proportional motor speed control over BLE using the GoBLE analog joystick (`0`–`255`) mapped to 8-bit, 22 kHz hardware PWM on `GPIO 16`–`19`. Confirmed working with the **DOIT ESP32 DEVKIT V1**.

### Protocol Documentation

See [`docs/protocol.md`](docs/protocol.md) for the reverse-engineered GoBLE BLE UUIDs, packet format, button IDs, and modern controller alternatives.

> **Note:** Earlier planned milestones (`T200 basic` without Bluetooth and `T200 BT` for classic Bluetooth 2.0) are not included in this repository; development moved directly to BLE with GoBLE.

Details, instructions, and pictures can be found in the [Wiki](https://github.com/kreier/T200/wiki).
