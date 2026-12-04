# IoT-Based Air Quality Monitoring System

First-semester B.Tech capstone project, K.R. Mangalam University.

**Student:** Parveen Yadav | **Roll:** 2601730301 | **Section:** C

## Overview
ESP32 reads MQ-135 raw gas-sensitive ADC values and DHT11 temperature/humidity, displays them on an SSD1306 OLED, activates a buzzer above a configurable threshold and uploads readings to ThingSpeak every 20 seconds.

## Setup
1. Install Arduino IDE and ESP32 board support.
2. Install Adafruit SSD1306, Adafruit GFX, DHT sensor library and Adafruit Unified Sensor using Library Manager.
3. Follow [wiring instructions](Wiring.md).
4. Create a ThingSpeak channel: field 1 = Gas raw, field 2 = Temperature, field 3 = Humidity.
5. Copy `AirQualityMonitor/secrets.example.h` to `AirQualityMonitor/secrets.h` and enter Wi-Fi credentials and channel Write API Key. Never upload this private file to GitHub. The example uses HTTP for classroom demonstration; the key is not encrypted in transit.
6. Open `AirQualityMonitor/AirQualityMonitor.ino`, select ESP32 Dev Module and the correct port, then upload.
7. Open Serial Monitor at 115200 baud. Allow the MQ-135 to stabilize according to its module documentation, then tune GAS_LIMIT (1800 is only an example).

## Expected output
OLED and serial readings, threshold-based buzzer and ThingSpeak graphs. Verify these on actual hardware before claiming results. Raw gas readings are not certified AQI or gas concentration and this prototype is not a safety alarm.

## Files
- `AirQualityMonitor/`: Arduino sketch and credential template
- `Wiring.md`: pin connections and precautions
- `Project_Report.pdf`: supplied capstone report

The sketch is newly prepared from the report's program overview, not an extracted original. Hardware and compilation have not been verified.

## References
- https://docs.espressif.com/projects/arduino-esp32/en/latest/
- https://thingspeak.com/
- https://learn.adafruit.com/
