# esphome-esp32-s3-eth-8di-8ro
Waveshare ESP32-S3-(POE-)ETH-8DI-8RO(-C) with ESPHome

This ESPHome configuration file can be used as starting template for your own project.
All onboard components are preconfigured to work with Home Assistant.

## Onboard components
### SoC
The board uses a ESP32-S3-WROOM-1U-N16R8 which has 16MB flash and 8MB PSRAM.
Because this board is not listed on [PlatformIO](https://registry.platformio.org/platforms/platformio/espressif32/boards), `esp32s3box` is used as `board`. The ESP32-S3-Box uses the same SoC.
### Relays
The 8 relays, which are controlled through a TCA9554PWR (I2C) io expander, are configured as switches.
### Inputs
The 8 digital inputs are configured as binary_sensors.
### LED
The onboard WS2812 RGB led, which is controlled via GPIO38, is configured as a RGB light.
### Buzzer
The onboard buzzer on GPIO46 is controlled by the `rtttl`-component.
### Real-time-clock (PCF85063)
The onboard real-time-clock PCF8563 (I2C) is used to update the time on boot and is synchronized if connected to Home Assistant.
### RS485 / CAN
The board also has an RS485 or CAN interface (depends on the model), which are predefined and commented out in the configuration.
* Model: ESP32-S3-(POE-)ETH-8DI-8RO --> RS485
* Model: ESP32-S3-(POE-)ETH-8DI-8RO-C --> CAN
## Pin header
| Pin | ESP pin | assignment || Pin | ESP pin | assignment |
| ------- | ---------- | -------- |-| ------- | ---------- | -------- |
| 01 |  | Vbus || 02 |  | 5V |
| 03 |  | GND || 04 |  | 5V |
| 05 | GPIO20 | DP || 06 |  | GND |
| 07 | GPIO19 | DN || 08 |  | GND |
| 09 |  | 3.3V || 10 |  | 3.3V |
| 11 |  | GND || 12 |  | GND |
| 13 | GPIO43 | Tx || 14 | GPIO41 | I2C SCL |
| 15 | GPIO44 | Rx || 16 | GPIO42 | I2C SDA |
| 17 |  | 3.3V || 18 |  | 3.3V |
| 19 |  | GND || 20 |  | GND |
| 21 | GPIO00 |  || 22 | GPIO21 |  |
| 23 | GPIO01 | ADC IO1 || 24 | GPIO45 |  |
| 25 | GPIO02 | ADC IO2 || 26 | GPIO47 |  |
| 27 | GPIO03 | ADC IO3 || 28 | GPIO48 |  |
