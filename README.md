# Custom STM32 Board

This repository contains the schematic for a custom STM32F103C8T6 development board with USB data and power, 5 V-to-3.3 V regulation, BOOT0/reset controls, SWD programming, UART connection, status indication, and 16-pin GPIO headers.

- **Schematic:** [STM 32 Schematics.pdf](STM%2032%20Schematics.pdf)
- **Board version:** V1.0
- **Schematic version:** Schematic1
- **License:** [MIT License](LICENSE)

## Project Features

- STM32F103C8T6 ARM Cortex-M3 microcontroller
- 8 MHz main crystal and 32.768 kHz RTC crystal
- Micro-USB connector
- AMS1117 3.3 V voltage regulator
- USB data and ESD protection
- BOOT0 and reset push buttons
- User button connected to PA0/WKUP
- SWD and UART connector
- Power and user status LEDs
- Two 16-pin GPIO headers
- 3.3 V, 5 V, USB, and ground test/power connections

## Bill of Materials

Values and part numbers are taken from the supplied schematic. **Not specified** means the value was not printed on the schematic. Confirm footprints, packages, electrical ratings, pinouts, and equivalent substitutions before ordering.

| Ref(s) | Component | Value / specification | Qty | Schematic / manufacturer part number | Optional LCSC search |
|---|---|---|---:|---|---|
| U1 | 32-bit ARM MCU | STM32F103C8T6 | 1 | STM32F103C8T6 | [Search LCSC](https://www.lcsc.com/search?q=STM32F103C8T6) |
| U2 | RTC crystal oscillator | 32.768 kHz, indicated with 10 pF load capacitors | 1 | 32.768 kHz crystal / TFX02 | [Search LCSC](https://www.lcsc.com/search?q=32.768kHz%20crystal) |
| X1 | Main crystal oscillator | 8 MHz, 12 pF load capacitance | 1 | XTALG32258MHz12pF | [Search LCSC](https://www.lcsc.com/search?q=8MHz%2012pF%20crystal) |
| U3 | Linear voltage regulator | 3.3 V output | 1 | AMS1117-3.3 | [Search LCSC](https://www.lcsc.com/search?q=AMS1117-3.3) |
| U10 | USB connector | Micro-USB SMD receptacle | 1 | MIRCO-USB-SMD_920-154A2021Y10109 | [Search LCSC](https://www.lcsc.com/search?q=Micro%20USB%20SMD%20receptacle) |
| D1 | USB ESD protection IC | USB 2.0 line protection | 1 | USBLC6-2SC6 | [Search LCSC](https://www.lcsc.com/search?q=USBLC6-2SC6) |
| U4 | LED | 0805, red | 1 | GBG-S270KGKT / 0805 SF-Red | [Search LCSC](https://www.lcsc.com/search?q=0805%20red%20LED) |
| U6 | LED | 0805, green, based on PCB markings | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=0805%20green%20LED) |
| U7, U8 | GPIO headers | 16 positions, 2.54 mm pitch | 2 | ZX-PZ2.54-1-16PZZ | [Search LCSC](https://www.lcsc.com/search?q=ZX-PZ2.54-1-16PZZ) |
| H1 | SWD/UART header | 5 positions, 2.54 mm pitch | 1 | 2.54-1*5 | [Search LCSC](https://www.lcsc.com/search?q=2.54mm%205%20pin%20header) |
| SW1 | BOOT0 tactile switch | SMD/through-hole tactile switch | 1 | B3F-1000 | [Search LCSC](https://www.lcsc.com/search?q=B3F-1000) |
| SW2 | Reset tactile switch | SMD/through-hole tactile switch | 1 | B3F-1000 | [Search LCSC](https://www.lcsc.com/search?q=B3F-1000) |
| SW3 | User tactile switch | SMD/through-hole tactile switch | 1 | B3F-1000 | [Search LCSC](https://www.lcsc.com/search?q=B3F-1000) |
| C1, C2 | Crystal load capacitor | 10 pF | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=10pF%20capacitor) |
| C3, C4 | Crystal load capacitor | 20 pF | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=20pF%20capacitor) |
| C5, C6 | Capacitor | 10 µF | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=10uF%20capacitor) |
| C7, C8, C9, C10, C11, C12, C13, C16 | Capacitor | 100 nF | 8 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=100nF%20ceramic%20capacitor) |
| C14 | Capacitor | 4.7 µF | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=4.7uF%20capacitor) |
| C15 | Capacitor | 1 µF | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=1uF%20capacitor) |
| C17 | Capacitor | 10 nF | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=10nF%20capacitor) |
| C19 | ESD/line capacitor | 0.1 µF | 1 | CT41-0603-2F4-50V-0.1uF-M(N) | [Search LCSC](https://www.lcsc.com/search?q=0.1uF%206063%2050V%20capacitor) |
| R1, R2 | Resistor | 47 mΩ indicated by part marking | 2 | UCR03EWPJSR047 | [Search LCSC](https://www.lcsc.com/search?q=UCR03EWPJSR047) |
| R3, R4, R9 | Resistor | 10 kΩ class indicated by schematic package marking | 3 | TPM2S103P110R | [Search LCSC](https://www.lcsc.com/search?q=TPM2S103P110R) |
| R5, R7, R8, R12, R13, R14, R15 | Resistor | 0 Ω | 7 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=0Ohm%20resistor) |
| R10, R11 | Resistor | 4.7 kΩ | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=4.7kOhm%20resistor) |

### Passive Component Totals

| Value | Quantity placed |
|---|---:|
| 47 mΩ resistors | 2 |
| 10 kΩ-class resistors | 3 |
| 4.7 kΩ resistors | 2 |
| 0 Ω resistors | 7 |
| 10 pF capacitors | 2 |
| 20 pF capacitors | 2 |
| 10 µF capacitors | 2 |
| 100 nF capacitors | 8 |
| 4.7 µF capacitor | 1 |
| 1 µF capacitor | 1 |
| 10 nF capacitor | 1 |
| 0.1 µF capacitor | 1 |

## Recommended Before Assembly

1. Verify the **STM32F103C8T6 package and footprint** (U1) before PCB fabrication.
2. Confirm the exact 8 MHz crystal load capacitor and 32.768 kHz RTC crystal specifications.
3. Check the LED types and series resistor values for the power and status indicators.
4. Confirm R1/R2 as 47 mΩ, and verify R3/R4/R9 against their exact `TPM2S103P110R` package markings.
5. Verify connector pin spacing and mating connectors for U7, U8, H1, and U10.
6. Confirm all decoupling capacitor voltage ratings and PCB packages.

## Source

The original one-page schematic is included in this repository: [STM 32 Schematics.pdf](STM%2032%20Schematics.pdf).
