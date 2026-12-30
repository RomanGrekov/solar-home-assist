# solar1: Anenji inverter → Home Assistant via ESPHome

A small DIY board that connects an **Anenji solar inverter** to **Home Assistant**
over Wi-Fi using **ESPHome**. Without it, the inverter is monitored only through its
display or the vendor's app. This board makes its data available locally in
Home Assistant, with no cloud.

## How it works

```
Anenji inverter ──RS232 (RJ45)──► MAX3232 ──UART──► ESP-12F (ESPHome) ──Wi-Fi──► Home Assistant
```

- The inverter's RJ45 port carries an RS232 serial interface.
- A **MAX3232** converts the RS232 levels to the 3.3 V UART levels the ESP uses.
- An **ESP-12F (ESP8266)** running ESPHome polls the inverter over serial. It reads
  values such as PV input, battery voltage and charge, grid and load power, and
  operating mode. It sends them to Home Assistant through the native API.
- An **L7805** (TO-220) turns the inverter's 12 V supply (RJ45) into 5 V, and an **AMS1117-3.3** (SOT-223)
  turns that into 3.3 V for the ESP-12F and MAX3232. Both are standard, easy-to-buy linear regulators. At the
  ESP's typical ~80 mA the L7805 dissipates about 0.5 W and the AMS1117 about 0.15 W, so both run warm but
  need no heatsink. An SS14 Schottky diode protects the input against reverse polarity, and an SMAJ15A TVS diode absorbs voltage spikes.

## Repository layout

| Folder      | Contents |
|-------------|----------|
| `hardware/` | KiCad project (schematic and PCB) and the Gerber and drill files sent to PCBWay (`hardware/pcbway/`) |
| `software/` | ESPHome configuration for the board |

## Board features

- ESP-12F module with **Reset** and **Boot mode** buttons for flashing
- UART header for programming over a USB-serial adapter
- RJ45 connector for the inverter's RS232 port
- Status LEDs
- Extra header that exposes spare GPIOs

## Pictures

Images rendered from the KiCad files in `hardware/images/`.

| 3D view | Top | Bottom |
|---------|-----|--------|
| ![3D view](hardware/images/pcb-3d-iso.png) | ![Top](hardware/images/pcb-3d-top.png) | ![Bottom](hardware/images/pcb-3d-bottom.png) |

PCB layout (copper and silkscreen): [top](hardware/images/pcb-layout-top.png), [bottom](hardware/images/pcb-layout-bottom.png)

### Schematic

![Schematic](hardware/images/schematic.png)

## Getting started

1. Order the PCB using the Gerbers in `hardware/pcbway/` and assemble it.
2. Flash the ESPHome firmware from `software/` through the UART header. Hold
   **Boot mode** and press **Reset** to enter the bootloader.
3. Connect the board to the inverter's RJ45 port.
4. Adopt the device in Home Assistant. It appears under the ESPHome integration.

> Keep Wi-Fi credentials and API keys in `software/secrets.yaml`. Git ignores this file.
