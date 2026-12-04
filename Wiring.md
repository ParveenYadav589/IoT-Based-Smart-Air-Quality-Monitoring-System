# Wiring

| Component | ESP32 connection |
|---|---|
| MQ-135 AO | GPIO 34 via suitable voltage divider |
| DHT11 DATA | GPIO 4 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| Active buzzer driver input | GPIO 25 |
| Grounds | Common GND |

MQ-135 heater typically requires 5 V; check the module rating. Never connect a 5 V analog signal directly to ESP32. For a verified maximum AO of 5 V, a 10 kΩ upper and 15 kΩ lower divider gives at most 3.0 V nominal; measure before connecting. Use a suitable regulated supply and common ground. Power DHT11 and OLED at 3.3 V if supported by the specific modules; use a 3.3 V data pull-up for DHT11 if required. Verify OLED address (example 0x3C). Use an active-high transistor driver suitable for the buzzer voltage/current, with protection appropriate to the load. Do not power the buzzer directly from a GPIO if its current exceeds the pin rating.

Test actual readings, buzzer response and cloud uploads after assembly. Do not use hazardous gas or smoke for testing.
