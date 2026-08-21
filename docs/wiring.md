## Wiring Instructions

### MPU-9255 pins → Nucleo-F401RE pins

| MPU-9255 Pin | Nucleo-F401RE Pin | Notes |
|---|---|---|
| VCC | 3V3 | Nucleo 3.3V rail |
| GND | GND | |
| SCLK | PA5 | SPI1_SCK |
| MOSI | PA7 | SPI1_MOSI |
| MISO | PA6 | SPI1_MISO |
| CS | PA4 | Controlled manually via GPIO |
| INT | PA0 | Optional — only needed for interrupt-driven data ready |
| FSYNC | — | Leave disconnected |

### Important Notes

- Make sure the ground of the MPU and the Nucleo are common.
- Pull CS high by default which will be set in code.