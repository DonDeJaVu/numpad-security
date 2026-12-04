# Keypad operation

The keypad is a 4x4 matrix with digits 0–9 and the keys A, B, C, D, * and #.

## Commands

| Key sequence | Action |
|---|---|
| `A` + PIN + `#` | Arm Alarmo in Away mode |
| `B` + PIN + `#` | Arm Alarmo in Home mode |
| `D` + PIN + `#` | Disarm Alarmo |
| `*` | Delete the last entered digit |
| `C` | Clear the current entry |
| `#` | Submit the PIN |

The configured PIN must contain 4–8 digits. The entry collector times out after 10 seconds.

## Feedback

- Short beep: key press.
- Double beep: accepted PIN and action command sent.
- Long beep: incorrect PIN, timeout, or locked keypad.
- LED steady on: ready/disarmed indication.
- LED slow blink: Alarmo is in an armed state.
- LED rapid flashing: error indication.
- LED briefly flashes on key activity.

The exact alarm state is read from the configured Home Assistant entity, by default `alarm_control_panel.alarmo`.

## Lockout

After three incorrect PIN entries, the keypad locks for 60 seconds. The failed-attempt counter is reset when the lockout period ends.

## Notes

The firmware sends arm/disarm service calls to Home Assistant. Confirm the resulting state in Alarmo or the Home Assistant dashboard; the keypad's local feedback alone is not proof that the alarm state changed.
