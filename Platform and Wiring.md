- [Platform](#platform)
  - [Used parts](#used-parts)
- [Wiring](#wiring)
  - [Wiring Diagram](#wiring-diagram)
  - [Connection Table](#connection-table)
- [Additional Resources](#additional-resources)

## Platform

### Used parts

| Part | Link |
| -------- | -------- |
| Raspberry Pi Model B rev2            | https://www.raspberrypi.org                                |
| Light Sensor Brick from ITead Studio | http://wiki.iteadstudio.com/Light_Sensor_Brick             |
| PIR Motion Sensor from Seeed Studio  | http://www.seeedstudio.com/wiki/PIR_Motion_sensor_module   |
| MCP3008, 10 Bit / 8 Channel ADC      | http://www.adafruit.com/products/856                       |
| AVM FRITZ!Powerline 546E             | http://avm.de/produkte/fritzpowerline/fritzpowerline-546e/ |
| AVM FRITZ!Box Fon WLAN 7360 SL       | http://avm.de/produkte/fritzbox/fritzbox-7360/             |

## Wiring

### Wiring Diagram

![Wiring Diagram](./assets/plan.png)

### Connection Table

| Source | Destination |
| -------- | -------- |
| RP1 Pin 1 (+3V3)           | PIR Motion Pin 2 (VCC)   |
| RP1 Pin 1 (+3V3)           | Light Sensor Pin 2 (VCC) |
| RP1 Pin 1 (+3V3)           | MCP3008 Pin 16 (VDD)     |
| RP1 Pin 1 (+3V3)           | MCP3008 Pin 15 (VREF)    |
| PR1 Pin 6 (GND)            | PIR Motion Pin 3 (VCC)   |
| PR1 Pin 6 (GND)            | Light Sensor Pin 1 (VCC) |
| PR1 Pin 6 (GND)            | MCP3008 Pin 14 (AGND)    |
| PR1 Pin 6 (GND)            | MCP3008 Pin 9 (DGND)     |
| PR1 Pin 11 (GPIO 17)       | PIR Motion Pin 1 (OUT)   |
| MCP3008 Pin 1 (CH0)        | Light Sensor Pin 3 (OUT) |
| PR1 Pin 23 (GPIO 11, SCLK) | MCP3008 Pin 13 (CL)      |
| PR1 Pin 21 (GPIO 9, MISO)  | MCP3008 Pin 12 (DOUT)    |
| PR1 Pin 19 (GPIO 10, MOSI) | MCP3008 Pin 11 (DIN)     |
| PR1 Pin 24 (CE0, GPIO8)    | MCP3008 Pin 10 (CS)      |

## Additional Resources

* [Wiring the MCP3008](https://learn.adafruit.com/reading-a-analog-in-and-controlling-audio-volume-with-the-raspberry-pi/connecting-the-cobbler-to-a-mcp3008)
* [MCP3008 Datasheet](http://www.adafruit.com/datasheets/MCP3008.pdf)
* [Setup SPI on the Raspberry Pi, SPI loopback test #1](http://www.brianhensley.net/2012/07/getting-spi-working-on-raspberry-pi.html)
* [Setup SPI on the Raspberry Pi, SPI loopback test #2](https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/README.md)
* [C/C++ Example, how to connect the MCP3008 with the Raspberry Pi via Linux Kernel SPI devices](http://hertaville.com/2013/07/24/interfacing-an-spi-adc-mcp3008-chip-to-the-raspberry-pi-using-c/)
* [Additional Raspberry Pi Pinouts #1](http://elinux.org/RPi_Low-level_peripherals)
* [Additional Raspberry Pi Pinouts #2](http://pi4j.com/pins/model-b-rev2.html)
