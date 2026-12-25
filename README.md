# ESP32 W5500 Ethernet

Wired Ethernet for the ESP32 using the W5500 SPI chip, built with ESP-IDF.

The driver setup is in a reusable component, `components/eth_w5500`. The app in `main` starts the driver, attaches it to the network stack, and logs link status and the IP address.

## Wiring

Default pins, from `sdkconfig.defaults`:

| W5500 | ESP32 |
|---|---|
| SCLK | GPIO 14 |
| MOSI | GPIO 13 |
| MISO | GPIO 12 |
| CS | GPIO 15 |
| INT | GPIO 4 |

The SPI clock is 16 MHz. The reset pin is not used by default.

## Requirements

- ESP-IDF v5.x (the saved config was made with v5.3.2)

## Build and flash

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```

## License

See [LICENSE](LICENSE).
