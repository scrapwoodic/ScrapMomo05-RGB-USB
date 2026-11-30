# ScrapMomo05 RGB USB

A custom ATtiny85-powered 3×3 WS2812B addressable RGB USB-A light stick featuring V-USB direct programming, dual user buttons, and custom dithered silkscreen art on the back.

![Front Render](docs/render_front.png)
![Back Render](docs/render_back.png)

## Features
* **Microcontroller:** ATtiny85-20SUR (SOIC-8)
* **LEDs:** 9× WS2812B (5050 SMD) arranged in a 3×3 matrix
* **Controls:** Two programmable tactile switches (`SW1`, `SW2`) for power toggle, color cycling, and animation modes
* **Programming:** 2×3 ISP header (`J2`) for initial bootloader flashing, plus V-USB (`D+`/`D-` with 3.6 V Zener clamping) for direct USB uploads via Micronucleus
* **Form Factor:** Integrated 12 mm USB-A PCB tongue with custom back-side dithered silkscreen art

## Pinout

| ATtiny85 Pin | Function |
| :--- | :--- |
| `PB1` | Button 1 (`SW1`) / MISO |
| `PB2` | Button 2 (`SW2`) / SCK |
| `[PB0/PB3/PB4]` | WS2812B Data In (`DIN`) |
| `D+` / `D-` | V-USB Data (68 Ω series, 1.5 kΩ pull-up, 3.6 V Zeners) |

## PCB Specifications
* **Dimensions:** 49.00 × 26.00 mm (2-layer FR-4)
* **Thickness:** 1.6 mm *(use a thin clear tape shim on the back of the USB tongue for a snug port fit)*
* **Soldermask / Silkscreen:** Black / White
* **Surface Finish:** Leaded HASL

## Flashing & Setup
1. **Flash Bootloader:** Connect an ISP programmer (USBasp or Arduino as ISP) to the 2×3 header (`J2`) and flash the **Micronucleus** bootloader.
2. **Upload Firmware:** Unplug the ISP programmer, plug the board directly into a USB-A port, and upload the sketch from `firmware/` using the Arduino IDE (Digispark / ATTinyCore board profile).

## Repository Structure
* `hardware/` – KiCad schematic, PCB layout, and custom footprints
* `production/` – Fabrication-ready Gerber/drill archive and BOM
* `firmware/` – ATtiny85 Arduino sketch
* `docs/` – Schematic PDF and 3D renders

## License
This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
