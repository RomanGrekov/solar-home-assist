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
  over serial on GPIO12/GPIO13 (D6/D7), so the module's USB serial on GPIO1/3 stays free for flashing and logs.
  It talks **Modbus RTU** (9600 baud, address 1) and reads values such as PV input, battery voltage and charge,
  grid and load power, and operating mode. It also writes settings such as output source priority, charger
  priority and charging current, so you can control the inverter from Home Assistant. Everything goes
  through the ESPHome native API.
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
| `software/` | ESPHome firmware for the board (`solar1.yaml`) and a secrets template (`secrets.yaml.example`) |

## Board features (wemos-d1 branch)

- Two 1x8 sockets for a WEMOS D1 mini; reset button, boot circuit and USB-UART are on the module
- 4-pin header (J1) for a cable to the inverter's RJ45 RS232 port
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

The steps below take you from a bare PCB to a board that is controlled from Home Assistant:

1. Assemble and check the board.
2. Make the inverter cable.
3. Install ESPHome and prepare the secrets.
4. Flash the D1 mini over USB.
5. Set up the inverter.
6. Connect the board and add it to Home Assistant.

### 1. Assemble and check the board

1. Order the PCB using the Gerbers in `hardware/pcbway/` and solder the parts.
2. Check for shorts before applying power. Measure the resistance between **12 V**
   (J1 pin 4) and GND (J1 pin 1), and between **3V3** and GND. Neither should read near 0 Ω.
3. **Without the D1 mini plugged in**, power the board from a bench supply, **12 V with a 200 mA
   current limit**, on J1 pin 4 (+) and J1 pin 1 (GND). Check:
   - L7805 (U3) output reads **5.0 V ±0.2 V**
   - the D1 mini socket's **5V** pin reads about **4.7 V** (after the SS14 diode D6)
   - the current is only a few mA
4. Disconnect the supply, plug in the D1 mini (in the orientation marked on the
   silkscreen: 5V, GND and 3V3 pins must line up) and power it again. Check:
   - the power LED (D4) lights
   - the socket's **3V3** pin reads **3.3 V ±0.1 V** (from the D1 mini's own regulator,
     which also powers the MAX3232)
   - the current is about 30–100 mA. More than 200 mA means there is a fault.
5. Disconnect the bench supply.

### 2. Make the inverter cable

J1 is a 4-pin 2.54 mm header. Cut a standard **T-568B** Ethernet patch cable, keep
the RJ45 plug on one end and crimp Dupont sockets (or solder) on these four wires:

| J1 pin | Wire (T-568B) | RJ45 pin on the inverter | Signal |
|--------|---------------|--------------------------|--------|
| 1 | brown        | 8 | GND |
| 2 | white-orange | 1 | inverter **TX** → board (MAX3232 R2IN) |
| 3 | orange       | 2 | inverter **RX** ← board (MAX3232 T2OUT) |
| 4 | blue         | 4 | +12 V from the inverter (powers the board) |

Leave the other four wires unconnected.

> If your cable is wired T-568A, the orange and green pairs are swapped. Go by the RJ45 **pin
> numbers**, not by the colours. Check with a multimeter before you plug it in: with the inverter
> on, pin 4 to pin 8 of its RS232 port should read about 12–13 V.

### 3. Install ESPHome and prepare the secrets

You can build the firmware in either of two ways:

- **Command line**: `pip install esphome` (Python 3.11+).
- **Home Assistant add-on**: in Home Assistant, go to Settings → Add-ons → Add-on store and
  install **ESPHome Device Builder**. Create a new device, then paste the contents of
  `software/solar1.yaml` (from this branch) into it. Put your values into the add-on's own *Secrets* file, using the
  same keys as `secrets.yaml.example`.

For the command line:

```bash
cd software
cp secrets.yaml.example secrets.yaml
# generate the API encryption key and paste it into secrets.yaml
python3 -c "import base64,os;print(base64.b64encode(os.urandom(32)).decode())"
# edit secrets.yaml: Wi-Fi name and password, fallback AP password, OTA password
esphome config solar1.yaml   # should end with "Configuration is valid!"
```

`secrets.yaml` is git-ignored. Keep the API key: Home Assistant asks for it later.

### 4. Flash the D1 mini over USB

The D1 mini has its own USB-serial chip (CH340) with auto-reset, so it needs no adapter and no buttons.

1. Install the CH340 driver if your computer does not recognise the board (recent macOS, Linux and
   Windows 11 versions include it).
2. Connect the D1 mini to your computer with a **data** micro-USB cable (charge-only cables do not work).
   You can flash it on its own or while it is plugged into the board. Diode D6 stops USB power
   from flowing back into the L7805, so USB and inverter power can be connected at the same time.
3. Flash:

   ```bash
   esphome run solar1.yaml --device /dev/tty.usbserial-XXXX   # /dev/ttyUSB0 on Linux, COMx on Windows
   ```

   With the ESPHome add-on, use **Install → Plug into this computer** (web serial in Chrome/Edge),
   or plug the D1 mini into the Home Assistant host and choose **Plug into the computer running ESPHome
   Device Builder**.
4. The log shows the board joining Wi-Fi. If it cannot reach your Wi-Fi, it opens the access point
   **"solar1 Fallback"** (password: `fallback_ap_password`). Connect to it and enter the Wi-Fi details.

After this first flash, updates go over Wi-Fi: run `esphome run solar1.yaml` and choose the
network target, or use **Install → Wirelessly** in the ESPHome add-on. You can also plug in USB at
any time to flash or read logs, even while the board is connected to the inverter.

### 5. Set up the Anenji inverter

Usually nothing needs to be set up for the communication itself. On the SMG II-based Anenji models,
the RS232 port answers Modbus RTU at 9600 baud, address 1, by default. Check these points, though:

1. **Use the right port.** Plug the cable into the port labelled **RS232** or **COM**
   (RJ45). Do **not** use the **BMS / RS485 / CAN** port or the **parallel** port. These are
   also RJ45 sockets but carry different signals.
2. **Unplug the Wi-Fi dongle.** The Wi-Fi/Bluetooth stick (Eybond, SmartESS app) uses
   the same serial link. The manuals say the RJ45 and DB9 RS232 ports cannot be used at the same
   time, and two Modbus masters on one line corrupt each other's requests, so remove the dongle. The
   SmartESS cloud app stops working once you use this board.
3. **Some models have no RJ45 RS232 port.** Some 6 kW/48 V units only have a USB-A "COM"
   socket that carries RS232 levels, and some newer 4.2 kW units only have a JST socket for the
   internal Wi-Fi module. Those units need a different cable, and the USB-A ones use a different
   register map. See [esphome-smg-ii](https://github.com/syssi/esphome-smg-ii).
4. **Lithium battery with BMS communication.** If the battery talks to the inverter over the BMS
   port (battery type `Li1`–`Li4` / `LIb`), the BMS sets the charge voltage and current limits.
   The inverter may ignore or override values written from Home Assistant. Output priority and
   charger source priority still work.
5. **Remote on/off.** The *remote switch* entity only works while **turn on mode** allows remote
   control. Set it to "Local and remotely turn-on allowed" from Home Assistant (it is exposed as a select).
6. **Write down your current settings** (LCD programs: output priority, charger priority, max
   charging current, battery type, voltages) before changing anything from Home Assistant.
   Some register changes can cut the power to your loads, and a wrong battery value can damage the battery.
   The numbers in Home Assistant show the value read from the inverter. Change one at a time and
   check the result on the LCD.
7. **SUF (feed-in) output priority.** Some Anenji models (for example the 3 kW 24 V / 120 V) support an
   extra output priority. To show it, uncomment the `"PV-Utility-Feed (SUF)": 4` line in
   `software/solar1.yaml`. On the Anenji 6200 W, "Utility first" charging priority is reported
   not to work.

### 6. Connect the board and add it to Home Assistant

1. Plug the flashed D1 mini into the board. With the inverter **on**, plug the cable into the
   inverter's RS232 port and connect it to J1. The board is powered from the inverter (pin 4),
   so no separate supply is needed.
2. In Home Assistant, go to **Settings → Devices & services**. The ESPHome integration normally
   discovers **solar1** on its own. Click **Configure**, then enter the **API encryption key**
   from `secrets.yaml`. If it is not discovered, click **Add integration → ESPHome** and enter
   `solar1.local` (or the board's IP address) and port `6053`.
3. Open the device page. It shows:
   - **Sensors**: PV voltage/current/power, PV energy today, battery voltage/current/power/SOC,
     charging/discharging power, grid voltage/frequency/power, output voltage/current/power,
     load %, temperatures, operation mode, fault and warning text, Wi-Fi signal, uptime.
   - **Controls** (under *Configuration*):
     - **output priority**: UTI / SOL / SBU / SUB
     - **battery charging priority**: Utility / PV / PV + Utility / only PV
     - **maximum charging current** and **maximum mains charging current**
     - battery type, charge, float and protection voltages, equalisation settings
     - buzzer, LCD backlight, energy-saving mode, auto restart, overload bypass, remote switch
     - **exit fault state** button
4. Check it works: *operation mode* and *battery average voltage* should match the inverter's
   LCD. If all entities stay *unknown*, see [Troubleshooting](#troubleshooting).
5. Add the power sensors to the **Energy dashboard** (Settings → Dashboards → Energy). Use
   *PV energy today* for solar production. For grid and battery, create
   [Integral (Riemann sum)](https://www.home-assistant.io/integrations/integration/) helpers
   from the power sensors to turn W into kWh.

#### Example automation

This automation charges from the grid during cheap night hours and returns to solar-only charging in the morning:

```yaml
automation:
  - alias: "Inverter: grid charging at night"
    triggers:
      - trigger: time
        at: "23:00:00"
    actions:
      - action: select.select_option
        target:
          entity_id: select.solar_inverter_battery_charging_priority
        data:
          option: "PV is at the same level as the Utility"

  - alias: "Inverter: solar only during the day"
    triggers:
      - trigger: time
        at: "07:00:00"
    actions:
      - action: select.select_option
        target:
          entity_id: select.solar_inverter_battery_charging_priority
        data:
          option: "Only PV charging is allowed"
```

The entity IDs come from the `friendly_name` in `solar1.yaml` ("Solar inverter") plus the entity name.
Check them on the device page.

### Troubleshooting

| Symptom | Likely cause / fix |
|---------|--------------------|
| Power LED (D4) off / board not powered from the inverter | Pin 4 has no 12 V on your model, or the cable is T-568A. Measure the voltage at J1, or power J1 pin 4 from an external 12 V supply. |
| Entities *unknown*, log shows `Modbus ... timeout` / no response | TX and RX swapped (swap J1 pins 2 and 3), wrong port (BMS instead of RS232), or the Wi-Fi dongle is still connected. |
| TX LED (D1) blinks every 10 s but RX LED (D2) never blinks | The inverter is not answering. Check the port, the cable, and pin 8 GND. |
| Some values OK, some nonsense | Your model uses a different register map (USB-A 6 kW variant, SRNE-based models). Compare with the examples in [esphome-smg-ii](https://github.com/syssi/esphome-smg-ii). |
| Occasional CRC errors | Increase `command_throttle` (e.g. 200ms) and `send_wait_time` in `solar1.yaml`. |
| Inverter does not answer Modbus at all | It may be an older Voltronic/Axpert type that uses the PI30 protocol. Use ESPHome's [`pipsolar`](https://esphome.io/components/pipsolar/) component instead. |

To read the log, run `esphome logs solar1.yaml` (over Wi-Fi), or open *Logs* in the ESPHome add-on.

## Credits

The Modbus register map and entity definitions in `software/solar1.yaml` come from
[syssi/esphome-smg-ii](https://github.com/syssi/esphome-smg-ii) (Apache License 2.0). That
project lists the Anenji 3 kW and 6200 W among the supported inverters.
