# Installation

## Requirements

- Home Assistant with the Alarmo integration configured.
- ESPHome Device Builder.
- ESP32-C3 DevKit matching the configured board target.
- 4x4 matrix keypad, status LED circuit, and buzzer circuit.
- Network connection between Home Assistant and the ESP32.

## 1. Wire the hardware

Follow [wiring.md](wiring.md). Verify the board's physical pin labels, keypad row/column order, LED resistor or driver, and buzzer driver before applying power.

## 2. Create the ESPHome device

1. Open ESPHome Device Builder in Home Assistant.
2. Create a device named `numpad-security` (or use an existing device).
3. Open the device's YAML editor.
4. Copy [numpad-security.yaml](../esphome/numpad-security.yaml) into the configuration.

## 3. Configure credentials locally

Before compiling, replace all placeholders in the YAML:

- `pin_code`: choose a private 4–8 digit PIN.
- API encryption key: generate a new key for this device.
- OTA password: choose a unique strong password.
- Wi-Fi SSID and password: enter your local network credentials.
- `alarm_entity`: set the actual Alarmo entity ID in your Home Assistant installation.

Never commit the configured local YAML to a public repository. Keep it outside Git or use a private local copy.

## 4. Compile and flash

1. Validate the YAML in ESPHome.
2. Compile the firmware.
3. Flash over USB for the first installation.
4. Once connected to Wi-Fi, add/accept the ESPHome device in Home Assistant if prompted.
5. Confirm that the device is online and its status text sensors are available.

## 5. Test safely

With the alarm in a safe test state:

1. Enter an incorrect PIN and confirm error feedback.
2. Enter the correct PIN with A and #; verify Away mode.
3. Enter the correct PIN with B and #; verify Home mode.
4. Enter the correct PIN with D and #; verify disarmed mode.
5. Test *, C, the 10-second timeout, and the 60-second lockout.

Keep an independent way to disarm Alarmo available during testing.
