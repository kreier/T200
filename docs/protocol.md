# GoBLE BLE Protocol Reference

The T200 sketches communicate with the legacy **GoBLE – Bluetooth 4.0 Controller** iOS app published by **Zhiwei Robotics Corp** ([DFRobot](https://en.wikipedia.org/wiki/Zhiwei_Robotics_Corp)):

- **Apple App Store (legacy):** [GoBLE – Bluetooth 4.0 Controller (`id950937437`)](https://apps.apple.com/us/app/goble-bluetooth-4-0-controller/id950937437)
- **Original reference library:** [`CainZ/GoBle`](https://github.com/CainZ/GoBle)

> **Status:** DFRobot considers GoBLE legacy/discontinued and no longer actively updates it. It may still be available on the App Store depending on region and iOS version, and this reference is documented here so compatible clients (or a custom Web Bluetooth controller) can be built against the same protocol.

## BLE GATT Profile

| Item | UUID | Properties |
| --- | --- | --- |
| Service (`SERVICE_UUID`) | `0000dfb0-0000-1000-8000-00805f9b34fb` | Advertised by the ESP32 |
| Characteristic (`SERIALPORT_UUID`) | `0000dfb1-0000-1000-8000-00805f9b34fb` | `READ`, `WRITE`, `NOTIFY`, `WRITE_NR` |

Clients connect to the advertised device name (`T200 BLE basic` or `T200 BLE PWM`) and write control frames directly to `SERIALPORT_UUID`.

## Packet Format

Each control message is a compact, variable-length binary frame beginning with `0x55 0xAA`:

| Byte Index | Field | Value / Description |
| --- | --- | --- |
| `0` | Header 1 | `0x55` (fixed sync byte) |
| `1` | Header 2 | `0xAA` (fixed sync byte) |
| `2` | Address | `0x11` (default device address) |
| `3` | `buttonCount` (`N`) | Number of buttons currently pressed (`0`–`6`) |
| `4` | Command / Mode | Usually `0x01` |
| `5 .. 5 + N - 1` | Button IDs | 1-indexed IDs of currently pressed buttons (`1`–`6`) |
| `5 + N` | `joystickX` | Analog X axis (`0`–`255`, centered at `128`) |
| `5 + N + 1` | `joystickY` | Analog Y axis (`0`–`255`, centered at `128`) |
| Last byte | Checksum | Frame checksum (not validated by the current T200 sketches) |

### Button IDs

| ID | GoBLE Control | `T200_BLE_basic` Action |
| --- | --- | --- |
| `1` | Up | Forward |
| `2` | Right | Turn right |
| `3` | Down | Backward |
| `4` | Left | Turn left |
| `5` | Select | Unused |
| `6` | Start | Unused |

### Example Frames

- **Idle (no buttons pressed, joystick centered):**
  `55 AA 11 00 01 80 80 <checksum>` (`N = 0`, `joystickX = 128`, `joystickY = 128`)
- **Forward button (`1`) pressed, joystick centered:**
  `55 AA 11 01 01 01 80 80 <checksum>` (`N = 1`, button ID `1`)
- **No buttons pressed, joystick pushed straight forward:**
  `55 AA 11 00 01 80 FF <checksum>` (`N = 0`, `joystickX = 128`, `joystickY = 255`)

## How T200 Parses Packets

Both sketches parse incoming frames inside `MyCallbacks::onWrite()` with bounds checks (`len >= 7` and `len >= 5 + buttonCount + 2`, plus `btn < 7`):

- [`T200_BLE_basic/T200_BLE_basic.ino`](https://github.com/kreier/T200/blob/master/T200_BLE_basic/T200_BLE_basic.ino) — reads `buttonState[1..4]` and drives the DRV8833 inputs digitally via `MotorMatrix`.
- [`T200_BLE_PWM/T200_BLE_PWM.ino`](https://github.com/kreier/T200/blob/master/T200_BLE_PWM/T200_BLE_PWM.ino) — mixes `(joystickX - 128)` and `(joystickY - 128)` into differential left/right 8-bit, 22 kHz PWM signals.

The trailing checksum byte is currently ignored by both sketches.

## Alternatives & Replacements

There is no widely maintained drop-in App Store clone that speaks the exact `0x55 0xAA 0x11` GoBLE protocol out of the box. Options if the legacy GoBLE app is unavailable on your device:

- **Build a custom Web Bluetooth controller** — Because the protocol is only two UUIDs and one short frame, a single HTML/JS page can control the robot from Chrome/Edge on desktop and Android (or Bluefy on iOS) without modifying the firmware.
- **Dabble** (iOS & Android, by STEMpedia) — actively maintained virtual gamepad app with joystick and buttons (requires switching the sketch to `Dabble.h`).
- **BLE Controller – Arduino ESP32** (iOS & Android) — joystick mode plus customizable buttons that send simple text strings over BLE.
- **BLE Joystick** (iOS) — dedicated joystick/D-Pad layout for BLE serial characteristics.
