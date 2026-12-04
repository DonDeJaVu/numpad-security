# ESP32 Numpad Security

DIY 4x4 keypad for controlling a Home Assistant Alarmo alarm panel with an ESP32-C3 and ESPHome.

> **Project status:** Based on a working personal build. The wiring and firmware below reflect the configuration documented for that build. Check your exact ESP32-C3 board pin labels and electrical modules before connecting power.

## Features

- Arm Alarmo in **Away** mode with the `A` key.
- Arm Alarmo in **Home** mode with the `B` key.
- Disarm Alarmo with the `D` key.
- PIN confirmation with `#`.
- `*` deletes the last entered digit; `C` clears the entry.
- Status LED and buzzer feedback.
- 10-second entry timeout.
- Keypad lockout for 60 seconds after three incorrect PIN entries.
- Reads the Alarmo state from Home Assistant and displays a status text sensor.

## Repository layout

- [ESPHome firmware](esphome/numpad-security.yaml)
- [Wiring and GPIO assignment](docs/wiring.md)
- [Installation](docs/installation.md)
- [Keypad operation](docs/operation.md)
- [Troubleshooting and safety](docs/troubleshooting.md)
- [Home Assistant notifications example](automations/alarm-notifications.yaml)

## Hardware

- ESP32-C3 DevKit (configured as `esp32-c3-devkitm-1`)
- 4x4 matrix keypad (8-wire matrix)
- Status LED with suitable series resistor or a LED module
- Buzzer module compatible with the selected GPIO drive circuit
- Jumper wires and a suitable USB power supply

## Quick start

1. Review [wiring.md](docs/wiring.md) and verify the pinout against your board.
2. Install ESPHome Device Builder in Home Assistant.
3. Copy `esphome/numpad-security.yaml` into an ESPHome device configuration.
4. Replace every placeholder in the substitutions and secrets section. Generate a fresh API encryption key and OTA password.
5. Set the Alarmo entity ID to your own alarm panel.
6. Compile, flash, and add the ESPHome device to Home Assistant.
7. Test each key action with the alarm in a safe, controlled state.

## Important security notes

- **Never commit real Wi-Fi credentials, API encryption keys, OTA passwords, or alarm PINs.**
- The firmware file uses placeholders. Set your own secrets locally before flashing.
- Do not reuse credentials that have been exposed in chat, screenshots, logs, or a public repository.
- This is a DIY alarm interface, not a certified security product. Keep an independent way to disarm the alarm and test failure cases.
- The example notification automation is optional and must be adapted to your own entities and notify service.

## Alarm duration

The 30-second alarm reset discussed for this setup is an **Alarmo configuration**, not implemented by the keypad firmware in this repository. Configure and verify the trigger duration and re-arm behavior in Alarmo itself. Do not assume the keypad YAML provides this behavior.

## License

This project is published under the MIT License. See [LICENSE](LICENSE).
