# Wiring and GPIO assignment

The table below is transcribed from the working ESPHome configuration supplied for this build.

| Component | Signal | ESP32-C3 GPIO |
|---|---|---:|
| 4x4 keypad | Row 1 (R1) | GPIO0 |
| 4x4 keypad | Row 2 (R2) | GPIO1 |
| 4x4 keypad | Row 3 (R3) | GPIO2 |
| 4x4 keypad | Row 4 (R4) | GPIO3 |
| 4x4 keypad | Column 1 (C1) | GPIO4 |
| 4x4 keypad | Column 2 (C2) | GPIO5 |
| 4x4 keypad | Column 3 (C3) | GPIO6 |
| 4x4 keypad | Column 4 (C4) | GPIO7 |
| Status LED | Control signal | GPIO8 |
| Buzzer | Control signal | GPIO10 |

## Key matrix

The firmware maps the keypad in row-major order:

`123A456B789C*0#D`

Rows are configured as GPIO0–GPIO3 and columns as GPIO4–GPIO7. The keypad is configured with `has_diodes: false`.

## Important electrical checks

- The GPIO table identifies signal connections only; it is not a complete power wiring diagram.
- Check the exact ESP32-C3 board pin labels and pin restrictions before wiring. Not every ESP32-C3 development board exposes pins in the same physical order.
- Confirm the keypad ribbon cable's row/column order with its datasheet or a continuity test. Do not assume the physical wire order from cable appearance.
- Use a suitable series resistor for a bare LED, or a correctly rated LED module.
- Do not drive a high-current or 12 V buzzer directly from an ESP32 GPIO. Use a suitable transistor/MOSFET driver and common ground where required.
- Keep all signals within the ESP32-C3's 3.3 V logic limits. Never apply 5 V to a GPIO.
- Disconnect USB power before changing wiring.

The project photo and wiring should be checked against the exact board used before reproducing the build.
