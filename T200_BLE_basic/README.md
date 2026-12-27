# T200 BLE basic

Basic Bluetooth Low Energy (BLE) robot control sketch for the ESP32 using the [GoBLE](https://apps.apple.com/us/app/goble-bluetooth-4-0-controller/id950937437) iOS app and a DRV8833 motor driver.

![Arduino Uno, ESP8266 and ESP32 boards](ESP32_ESP8266_boards.jpg)

## How it works

- Advertises a BLE device named **`T200 BLE basic`** using the GoBLE service (`0000dfb0-0000-1000-8000-00805f9b34fb`) and serial port characteristic (`0000dfb1-0000-1000-8000-00805f9b34fb`).
- Maps GoBLE directional buttons `1`–`4` to simple digital `HIGH`/`LOW` outputs via `MotorMatrix`:
  - Button `1`: Forward
  - Button `2`: Right
  - Button `3`: Backward
  - Button `4`: Left
  - No button pressed: Stop
- Blinks the status LED on `GPIO 2` fast (`300 ms` off) while disconnected and slow (`3000 ms` off) when connected.
- Outputs the active pin states (`Pin 16 - 19`) over Serial at `115200` baud.

## Wiring

| ESP32 Pin | Function | DRV8833 / Component |
| --- | --- | --- |
| `GPIO 2` | Status LED | Onboard LED |
| `GPIO 16` | `motorA1` | `IN1` (left motor) |
| `GPIO 17` | `motorA2` | `IN2` (left motor) |
| `GPIO 18` | `motorB1` | `IN3` (right motor) |
| `GPIO 19` | `motorB2` | `IN4` (right motor) |

## Files

- [`T200_BLE_basic.ino`](T200_BLE_basic.ino) — Arduino sketch (compatible with `arduino-esp32` 2.x and 3.x).
- `ESP32_ESP8266_boards.jpg` — Board comparison photo (Arduino Uno, ESP8266, and ESP32).
