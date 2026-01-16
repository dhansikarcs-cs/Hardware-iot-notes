# Interconnecting Controllers & Modules

## Basic Connections

1. **Power**
   - Modules require 3.3V or 5V depending on type
   - Always check voltage compatibility

2. **Communication**
   - WiFi modules (ESP32/ESP8266) → connect via onboard WiFi pins or UART
   - Bluetooth modules (HC-05/HC-06) → connect to TX/RX pins
   - RF modules (NRF24L01, LoRa) → connect via SPI pins (MISO, MOSI, SCK, CSN)

3. **GPIO & Control**
   - Use digital pins to control modules or receive data
   - Example: Arduino pin 2 → HC-05 TX/RX
   - Example: ESP32 pin 5 → NRF24L01 CE/CSN

4. **Best Practices**
   - Keep grounds connected (common GND)
   - Use voltage dividers if needed
   - Check datasheets for max current/pin

## Example Setup
