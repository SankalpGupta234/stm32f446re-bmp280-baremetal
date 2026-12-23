# BMP280 Driver

## Wiring

| Nucleo Pin | BMP280 Pin |
| --- | --- |
| 3V3 | VCC |
| GND | GND |
| PB8 | SCL |
| PB9 | SDA |
| 3V3 | CSB |
| GND | SDO |

*(Wiring `SDO` to `GND` sets the BMP280 I2C address to `0x76`)*

## Usage

Build the STM32 project for the board NUCLEO-F446RE (or the chip STM32F446RET6) in the default state and paste the [main.c](main.c) content in `Src/main.c`. Build and flash the project on your board with the wiring as described above.

The readings are transmitted using UART to the USB connected device through the ST-LINK. You can see the readings on the serial monitor by running the following commands:

### MacOS
```bash
ls /dev/tty.usb*
```
Depending on the output (`usbmodem103` or `usbmodem1103`)
```bash
screen /dev/tty.usbmodem103 115200
```
The serial monitor will open and temperature and pressure data will be logged every second.

Otherwise the data can also be received by another UART receiving device (or a Logic Analyzer) using the `RX` pin in `CN3`. (Note: Since we have used USART2 peripheral, the `PA2` `TX` pin is disconnected by default.)