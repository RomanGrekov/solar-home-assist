# solar1: Anenji inverter → Home Assistant via ESPHome

A small DIY board that connects an **Anenji solar inverter** to **Home Assistant**
over Wi-Fi using **ESPHome**. Without it, the inverter is monitored only through its
display or the vendor's app. This board makes its data available locally in
Home Assistant, with no cloud.

## How it works

```
Anenji inverter ──RS232 (RJ45)──► MAX3232 ──UART──► WEMOS D1 mini (ESPHome) ──Wi-Fi──► Home Assistant
```

- The inverter's RJ45 port carries an RS232 serial interface.
- A **MAX3232** converts the RS232 levels to the 3.3 V UART levels the ESP uses.
- A plug-in **WEMOS D1 mini** (ESP8266 / ESP-12F with CH340 USB-UART) running ESPHome polls the inverter
  over serial on GPIO12/GPIO13 (D6/D7), so the module's USB serial on GPIO1/3 stays free for flashing and logs. It reads
  values such as PV input, battery voltage and charge, grid and load power, and
  operating mode. It sends them to Home Assistant through the native API.
- An **L7805** linear regulator (TO-220, any 7805 such as L7805CV, LM7805 or MC7805 fits) turns the inverter's 12 V
  supply (RJ45) into 5 V for the D1 mini's 5V pin, through an SS14 diode so USB and inverter power can be connected
  at the same time. It dissipates about 0.6 W at the D1 mini's typical ~80 mA and runs warm but needs no heatsink.
  Pin-compatible switching modules (RECOM R-78E5.0-0.5, MORNSUN K7805-500R3, Traco TSR 0.5-2450) fit the same
  holes if you want lower heat. The D1 mini's own
  regulator supplies 3.3 V to the MAX3232. An SS14 Schottky diode protects the input against reverse polarity,
  and an SMAJ15A TVS diode absorbs voltage spikes.

## Repository layout

| Folder      | Contents |
|-------------|----------|
| `hardware/` | KiCad project (schematic and PCB) and the Gerber and drill files sent to PCBWay (`hardware/pcbway/`) |
| `software/` | ESPHome configuration for the board |

## Board features (wemos-d1 branch)

- Two 1x8 sockets for a WEMOS D1 mini; reset button, boot circuit and USB-UART are on the module
- RJ45 connector for the inverter's RS232 port
- Status LEDs
- Expansion header J3: A0, GPIO16, GPIO14, GPIO0, GPIO2, GPIO15, GPIO4, GPIO5

## Pictures

Images rendered from the KiCad files in `hardware/images/`.

| 3D view | Top | Bottom |
|---------|-----|--------|
| ![3D view](hardware/images/pcb-3d-iso.png) | ![Top](hardware/images/pcb-3d-top.png) | ![Bottom](hardware/images/pcb-3d-bottom.png) |

PCB layout (copper and silkscreen): [top](hardware/images/pcb-layout-top.png), [bottom](hardware/images/pcb-layout-bottom.png)

### Schematic

![Schematic](hardware/images/schematic.png)

## Getting started

1. Flash the ESPHome firmware from `software/` over the D1 mini's USB port. No buttons are needed:
   the CH340 auto-reset circuit puts the module into the bootloader.
2. Plug the D1 mini into the board and connect the board to the inverter's RJ45 port.
3. Adopt the device in Home Assistant. It appears under the ESPHome integration.

> Keep Wi-Fi credentials and API keys in `software/secrets.yaml`. Git ignores this file.
