# Troubleshooting and security

## Keypad does not register keys

- Verify the eight row/column signal wires against [wiring.md](wiring.md).
- Check the keypad ribbon pin order; physical wire order varies between modules.
- Confirm the configured GPIO numbers match the board wiring.
- Check ESPHome logs for matrix keypad warnings.

## ESP32 is offline

- Check the Wi-Fi credentials in the local YAML.
- Confirm the ESP32 and Home Assistant are on networks that can communicate.
- Review ESPHome logs and the device's API connection.

## PIN is rejected

- Confirm the locally configured PIN is 4–8 digits.
- Start with A, B, or D and finish with #.
- Check that C or * was not pressed accidentally.
- Wait for the 60-second lockout to end after three incorrect attempts.

## Keypad indicates an action, but Alarmo does not change

- Confirm the Alarmo entity ID is correct.
- Confirm the ESPHome device is connected to Home Assistant.
- Check Home Assistant logs and Alarmo state history.
- Verify that the relevant Alarmo service call is available and permitted.

## Alarm remains in triggered state

The keypad firmware does not implement a 30-second alarm reset. The requested trigger duration and re-arm behavior must be configured and tested in Alarmo itself. Verify the behavior in Alarmo before relying on it.

## Security checklist

- Do not publish Wi-Fi credentials, API encryption keys, OTA passwords, or real alarm PINs.
- If any credential was exposed, rotate it.
- Do not use a weak or reused PIN.
- Do not treat this DIY keypad as a certified alarm system.
- Test behavior after Home Assistant restarts, Wi-Fi outages, ESP32 reboots, and failed API connections.
