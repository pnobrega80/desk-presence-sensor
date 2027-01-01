# Desk Presence Sensor for Home Assistant

A small retro terminal that tells Home Assistant when someone is in the room, even when they are sitting still. It also shows the time, temperature and humidity, and works as a Bluetooth proxy.

## Files

- **Build guide (PDF):** soldering, wiring, firmware and assembly. Start here.
- **presence-sensor.yaml:** basic ESPHome configuration. Change the names at the top and add your Wi-Fi details to your ESPHome secrets.
- **Gerber files (ZIP):** PCB v1.1, 30 x 48 mm, 1.6 mm thick. Upload the ZIP to your PCB manufacturer as it is.

The 3D-printed case is on MakerWorld.

## Parts

| Part | Qty |
| --- | --- |
| ESP32-S3-Zero with pin headers | 1 |
| HLK-LD2410C presence radar | 1 |
| 0.96" OLED, SSD1306, I2C, 4 pins | 1 |
| Thin USB-C cable with a straight plug | 1 |
| 5 V / 1 A USB charger | 1 |

## Wiring

| Module | Pin | ESP32-S3-Zero |
| --- | --- | --- |
| LD2410C | VCC | 5V |
| LD2410C | GND | GND |
| LD2410C | TX | GPIO4 |
| LD2410C | RX | GPIO5 |
| OLED | VCC | 3V3 |
| OLED | GND | GND |
| OLED | SCL | GPIO9 |
| OLED | SDA | GPIO8 |

**Check your OLED before soldering.** Its pins must be in this order: GND, VCC, SCL, SDA. Some modules swap GND and VCC. Those will not work on this PCB and may be damaged.

Makerworld: https://makerworld.com/pt/models/3998410-desk-presence-sensor-for-home-assistant#profileId-4673187
