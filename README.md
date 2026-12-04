# ESP32 Numpad Security

![ESP32 Numpad Security – English User Manual](docs/images/user-manual.svg)

A DIY 4×4 keypad for controlling a Home Assistant Alarmo alarm panel using an ESP32-C3 and ESPHome.

> **Project status:** This repository documents a working personal prototype. The firmware and GPIO assignments are based on that build. Verify the exact board pinout and electrical interface of your modules before reproducing it.

## What it does

- **Away mode:** press `A`, enter the PIN, then press `#`.
- **Home mode:** press `B`, enter the PIN, then press `#`.
- **Disarm:** press `D`, enter the PIN, then press `#`.
- **Edit entry:** `*` deletes the last digit; `C` clears the current entry.
- LED and buzzer feedback for key presses, successful entries, errors, and alarm state.
- PIN length: 4–8 digits; entry timeout: 10 seconds.
- Three incorrect PIN attempts trigger a 60-second keypad lockout.
- Reads the alarm state from Home Assistant and publishes keypad status text sensors.

## Hardware

- ESP32-C3 development board (ESPHome target: `esp32-c3-devkitm-1`)
- 4×4 matrix keypad with eight row/column connections
- Status LED and appropriate resistor or LED driver
- Buzzer and suitable driver circuit
- Jumper wires and USB power supply

## Repository contents

| Path | Description |
|---|---|
| [`esphome/numpad-security.yaml`](esphome/numpad-security.yaml) | ESPHome firmware template |
| [`docs/wiring.md`](docs/wiring.md) | GPIO assignment and electrical notes |
| [`docs/installation.md`](docs/installation.md) | Setup, flashing, and commissioning |
| [`docs/operation.md`](docs/operation.md) | Key combinations and feedback |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Troubleshooting and security checklist |
| [`automations/alarm-notifications.yaml`](automations/alarm-notifications.yaml) | Optional Home Assistant push-notification example |
| [`LICENSE`](LICENSE) | MIT License |

## GPIO assignment

The firmware template uses this assignment:

| Function | ESP32-C3 GPIO |
|---|---:|
| Keypad row 1 | GPIO0 |
| Keypad row 2 | GPIO1 |
| Keypad row 3 | GPIO2 |
| Keypad row 4 | GPIO3 |
| Keypad column 1 | GPIO4 |
| Keypad column 2 | GPIO5 |
| Keypad column 3 | GPIO6 |
| Keypad column 4 | GPIO7 |
| Status LED | GPIO8 |
| Buzzer control | GPIO10 |

See [docs/wiring.md](docs/wiring.md) for wiring cautions. The keypad's physical wire order must be verified; do not infer it from wire colors or position.

## Getting started

1. Read [the wiring guide](docs/wiring.md) and confirm the exact pinout of your ESP32-C3 board.
2. Install ESPHome Device Builder in Home Assistant.
3. Copy [the firmware template](esphome/numpad-security.yaml) into a new ESPHome device configuration.
4. Replace every placeholder locally:
   - `pin_code`: your own 4–8 digit PIN.
   - API encryption key: generate a fresh key for this device.
   - OTA password: choose a unique strong password.
   - Wi-Fi SSID and password: your own network credentials.
   - `alarm_entity`: your own Alarmo entity ID.
5. Validate and compile the YAML, then flash the ESP32.
6. Add or accept the ESPHome device in Home Assistant.
7. Test arm/disarm actions and all keypad feedback in a safe test state. Keep another way to disarm the alarm available.

See [docs/installation.md](docs/installation.md) for the full procedure.

## Optional notifications

The example in [automations/alarm-notifications.yaml](automations/alarm-notifications.yaml) sends notifications for arming, disarming, and motion while armed. Before using it, replace these example IDs with your own:

- `alarm_control_panel.your_alarm_panel`
- `binary_sensor.your_motion_sensor`
- `notify.your_phone`

The example is not part of the keypad firmware and must be adapted and tested in your own Home Assistant instance.

## Alarm reset duration

The 30-second alarm reset discussed during development is **not implemented in the ESP32 firmware**. It must be configured and verified separately in Alarmo. Confirm that the panel returns to the intended armed state and can trigger again before relying on it.

## Security and privacy

- Never commit a real PIN, Wi-Fi password, API encryption key, OTA password, phone name, or personal entity ID.
- The YAML files in this repository use generic example placeholders only.
- Keep your configured, credential-bearing device YAML in a private local file or a secrets-managed location that is excluded from Git.
- If credentials have ever been exposed, rotate them. Removing a value from the latest file does not erase it from earlier Git commits.
- This is a DIY prototype, not a certified security product. Test behavior during Wi-Fi loss, Home Assistant restarts, ESP32 reboots, and API outages.

## License

Released under the [MIT License](LICENSE).
