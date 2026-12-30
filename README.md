# OpenBatt Cycler 200

![Hardware](https://img.shields.io/badge/Hardware-KiCAD-314CB0)
![License](https://img.shields.io/badge/License-CERN--OHL--S--v2-7c5cbf)
![Status](https://img.shields.io/badge/Status-Coming%20soon-f2b51c)

OpenBatt Cycler 200 is a hardware design of a charger and discharger on one board. Its main purpose is running the BMS learning test and cycling battery packs on the bench, together with the OpenBatt BMS 7S.

<img src="images_videos/cycler_top.jpg" alt="OpenBatt Cycler 200" width="80%" />

## Features

- **Charging or discharging up to 200 W**
  - **Charge** - 2 to 7 cells, CC/CV, up to 20 A (or 200 W)
  - **Discharge** - up to 20 A (or 200 W)
- **Buck-boost controller** - charge and discharge in one power stage
- **Everything set over I2C**
  - **Charge voltage** - in 20 mV steps
  - **Charge and discharge current** - in 50 mA steps
- **Controlled by the OpenBatt BMS 7S** - no own MCU, the BMS runs the learning test and stops charge or discharge
- **Male XT60 connector** - BMS (battery) connection, 30 A fuse
- **Female XT60 connector** - power supply input up to 36 V, 10 A fuse, reverse current blocking
- **4-pin JST-GH connector** - I2C and wake up to the BMS
- **Three 5 V cooling fans** - switched on by the BMS when needed
- **STAT and FLT LEDs** - status and fault

## Overview

<img src="images_videos/cycler_labelled.jpg" alt="OpenBatt Cycler 200 top view with its main parts labelled" width="100%" />

The Cycler 200 is built around a bidirectional buck-boost controller. In charge mode it takes power from a supply of up to 36 V and charges 2 to 7 cell packs with constant current and constant voltage, up to 20 A and 200 W. In discharge mode it runs in reverse and moves energy from the battery into five on-board power resistors, 10 Ω in total.

The board has no microcontroller of its own. The OpenBatt BMS 7S sets the voltage and current over I2C through a 4-pin JST-GH connector, switches charge and discharge on and off, and stops the test when the pack is full or empty. The BMS FETs stay the hard cut-off.

Two XT60 connectors handle the battery and the power supply. The battery side has a 30 A fuse, and the supply side has a 10 A fuse, a TVS diode and reverse current blocking. Three 5 V fans cool the resistors and the power stage, and two LEDs show status and fault.

## Related repositories

[OpenBatt BMS 7S](https://github.com/open-batt/openbatt-bms-7s-hardware)  
[OpenBatt BMS Firmware](https://github.com/open-batt/openbatt-bms-firmware)  
[OpenBatt Load 600](https://github.com/open-batt/openbatt-load-600-hardware)  
[OpenBatt Studio](https://github.com/open-batt/openbatt-studio)

## ⚠️ Status: Work in progress

Rev A testing is in progress, so all values are design values.

| Module | Status |
|--------|--------|
| Schematics & PCB Layout Rev A | ✅ Done |
| Rev A Tested | 🚧 In progress |

## License

OpenBatt Cycler 200 is licensed under the CERN OHL-S v2.

Check [openbatt.dev](https://openbatt.dev) for more!
