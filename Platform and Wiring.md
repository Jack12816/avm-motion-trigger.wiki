# Platform and Wiring

## Wiring Diagram

![Wiring Diagram](./assets/plan.png)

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
