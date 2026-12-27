---
title: "Het-Bhavsar/loop0"
owner: "Het-Bhavsar"
name: "loop0"
fullName: "Het-Bhavsar/loop0"
description: "An open wrist band with no screen: pulse light, ECG, motion and skin temperature, with your raw data. Boards, case, firmware and SDK."
sourceUrl: "https://github.com/Het-Bhavsar/loop0"
stars: 430
forks: 74
language: "Dart"
topics: ["easyeda", "ecg", "health-data", "heart-rate-variability", "open-source-hardware", "ppg", "wearable", "zephyr"]
license: "CERN-OHL-S-2.0"
defaultBranch: "main"
snapshotDate: "2026-12-27"
pushedAt: "2026-12-26T16:29:38Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

Render


LOOPØ


  An open wrist band with no screen, for people who want their raw data.
  Pulse light, ECG, motion and skin temperature. Boards, case, firmware, phone app and data format, all here.


  Start here ·
  Why ·
  Inside ·
  Next to a WHOOP 5.0 ·
  App ·
  Schematics ·
  Repository ·
  Where it stands ·
  What changed ·
  Contribute ·
  Licence


**New to electronics?** Start here: the whole project in plain words.

For research, not a medical device. Read the open items before you build or wear one.

---

## Why

Bands like this collect the most useful health signal there is: your body, all day and all night, for months. But the
raw signal stays with the company. You get scores.

LOOPØ keeps the raw light, motion and ECG on the band, about 23 days of it by calculation, and hands it to you over Bluetooth in a
documented format. No account, no cloud, no membership.

## Inside


  


| | |
|---|---|
| **Pod** | 37.6 × 24.8 × 10.4 mm, 43.3 × 25 mm with the frame |
| **Processor and radio** | Ambiq Apollo4 Blue Plus, Bluetooth LE. A small antenna strip sits inside the plastic frame |
| **Light** | Three green, one red and one infrared LED, four photodiodes, Analog Devices ADPD4100 |
| **ECG** | Two steel electrodes on the skin, a steel pad in the side for a finger of the other hand. Manual |
| **Motion** | TDK ICM-45686, 100 readings a second, also used to clean the pulse signal |
| **Skin temperature** | ams AS6221 |
| **Memory** | 8 MB NOR for the minute log, 512 MB NAND for raw signals |
| **Guard** | Renesas GreenPAK: if the firmware hangs, it switches the LEDs off and resets the processor |
| **Charging** | Wireless at 13.56 MHz, from a pack with its own battery that slides onto the band. How |
| **Battery** | [LiPol LP402020](https://www.lipobatteries.net/product/3-7v-hot-selling-standard-lipo-batteries-lp402020-120mah-0-444wh/), 120 mAh, 4.0 × 20 × 21 mm, with protection board. 12 days by calculation, 8 at worst |
| **Boards** | Main 18.4 × 27.7 mm, 8 layers, 0.8 mm thick. Sensor board 4 layers, rigid-flex. Coil on a 2-layer flex. Charger 34 × 43 mm, 4 layers |


  


  


  


## Next to a WHOOP 5.0

I used the WHOOP 5.0 as the yardstick: same kind of processor, same light layout, and the large parts in the same places on
a board of the same shape. The circuit, tracks, antenna, case lock and firmware are my own.


  


The WHOOP side is a drawing I measured from the photos in its public FCC filing. The photos belong to WHOOP, so they are not
copied here. Open them and hold them against the renders:

| Real WHOOP photos | Where |
|---|---|
| WHOOP 5.0 taken apart: main board front and back, sensor board, battery | [FCC filing 2AJ2X-WG50, internal photos](https://fccid.io/2AJ2X-WG50/Internal-Photos/STC-2-WG50-Internal-Photos-8261117) |
| Its slide-on charger taken apart | [FCC filing 2AJ2X-WB50, internal photos](https://fccid.io/2AJ2X-WB50/Internal-Photos/STC-2-WB50-Internal-Photos-8260950) |
| Teardown with the chips named | [TechInsights, on Electronics360](https://electronics360.globalspec.com/article/23159/techinsights-teardown-whoop-5-0) |


  
  


  
  


| | WHOOP 5.0 | LOOPØ |
|---|---|---|
| Size of the pod | 34.7 × 24 × 10.6 mm | 37.6 × 24.8 × 10.4 mm, larger with its frame |
| Light | 5 LEDs, 4 photodiodes | the same layout, ordinary 0603 LEDs |
| Light readings | 26 a second | 25 a second |
| ECG | only on the MG | yes, not proven yet |
| Battery life | 14 days | about 12 by calculation, not measured |
| Water | 10 m for 2 hours | not proven |
| Raw signals for you | no | yes |
| Membership | needed | none |

Every feature, part by part, with sources: docs/whoop-5.0.md.

## The app

**iPhone**


  
  
  
  
  


**Android**


  
  
  
  
  


Today, sleep, live pulse, ECG and the band. One code base, no account, and nothing leaves the phone unless you share it. Taken on a simulated iPhone 17 and an
Android 14 emulator, with made-up data. More screens

## Schematics


  
  


  
  


  
  


One block per function, signals from left to right, and a note where a value needs a reason. Fifteen sheets in all. The GreenPAK is U5, on sheet 6 of the main board.

| Board | Schematic | Board files | Fabrication |
|---|---|---|---|
| Main | PDF | PCB PDF, STEP | Gerbers, BOM, positions |
| Sensor | PDF | PCB PDF, STEP | Gerbers, BOM, positions |
| Charging coil | PDF | PCB PDF, STEP | Gerbers |
| Charger pack | PDF | PCB PDF, STEP | Gerbers, BOM, positions |

**Parts:** every part with maker, part number and order code. **Firmware:** finished files to flash.

All four boards are in **one EasyEDA Pro project**, `Loop0.epro2`, each with its own schematic and layout. Import it in EasyEDA Pro (File → Import).

### Case


  
  


| | Drawings | 3D files |
|---|---|---|
| Pod | PDF, 16 sheets | STEP, STL |
| Charger pack | PDF, 7 sheets | STEP, STL |
| Everything together | first sheet of each | STEP |

## What's in this repository

```
hardware/
  easyeda/          one EasyEDA Pro project with all four boards, editable
  main-board/  sensor-board/  charging-coil/  charger-board/
      schematic/    PDF, Altium SchDoc
      pcb/          PDF, STEP, renders, Altium PcbDoc
      production/   Gerbers, BOM, positions, IPC-D-356 netlist
mechanical/
  drawings/                          PDF drawings with sizes
  pod/  charger-pack/  assembly/     STEP and STL of every part
  parts-list.md     every part with maker, part number and order code
firmware/           band (Zephyr, Apollo4) and charger (CH32V003), with tests that run on a PC
  ready-to-flash/   finished files for every chip, with the commands
protocol/           the Bluetooth protocol, one definition
sdk/                Python, JavaScript and Dart: connect, download, scores with open formulas
app/                the phone app, Flutter, for iPhone and Android
docs/               how it works, open items, comparison, build and test
```

## Where it stands

| | |
|---|---|
| Schematics | Complete. Every connection compared with the board |
| Boards | Routed by hand. EasyEDA's rule check: 0 errors on all four. Inside the limits JLCPCB and PCBWay publish. No maker has confirmed them yet |
| Parts | Maker and part number for every part, and an order code for all but the motor and the charger's battery, checked for value, size, voltage and stock. A few chips are scarce |
| Case | Fits in the CAD model with the real part sizes. Drawings with sizes, tolerances not agreed yet |
| Antenna | Simulated: about a quarter of the power leaves the worn band, 15 % if it is soaked with sweat. To be tuned on a real one |
| Firmware | Band and charger pack: tests pass on a PC against models of the chips, and both compile for their chips. Never run on one |
| Phone app | Runs on a simulated iPhone, with the firmware on a computer, and on an Android emulator. Never tried with a band |
| GreenPAK | Chip file and programmer written, tested in simulation. Not on a real chip |
| Charging | Drawn, checked and simulated. The skin gets warm: about 41 °C in a normal room. Coils to be tuned on real ones |
| Pulse, HRV, sleep code | Tested with made-up signals. Sleep stages with recordings from another watch: 63 of 100 minutes right |
| Update over Bluetooth | Written. Signed, and the old firmware comes back if the new one fails. Tested on a computer, not yet over a radio |
| Whole band on a computer | All firmware files together, from pairing to an update: 13 stories and 5 from the app pass |
| Static and radio noise | Calculated. The band is quiet, and the skin electrodes take a 15 kV spark. Open: a spark onto the USB contact of the charger, and mains hum in the ECG |
| First band | Not built |

How all of it was tested: docs/testing.md.

### Bench tests

| Part | Setup | Result |
|---|---|---|
| Pulse light, ADPD4100 | Analog Devices evaluation board, green LED, on my wrist | Clean pulse, within 2 bpm of my WHOOP |

One person, one comparison, and the evaluation board's own optics, not the LOOPØ sensor board.

What must happen before anyone orders boards: docs/open-items.md.

## Help wanted

If you know rigid-flex, wearable ECG safety, small antennas, or have a chest strap and patience, open an issue.
CONTRIBUTING.md says how.

## Licence

Copyright 2026 Het Bhavsar.

| Folder | Licence |
|---|---|
| `hardware/`, `mechanical/` | CERN Open Hardware Licence v2, Strongly Reciprocal |
| `firmware/`, `sdk/`, `protocol/`, `app/` | Apache License 2.0 |
| `docs/`, this page and the pictures | Creative Commons Attribution-ShareAlike 4.0 |

You may build, change and sell it. If you do, publish your changes to the hardware under the same licence and keep the notices. The name
LOOPØ is not part of the licence. Other people's work in here: THIRD_PARTY_NOTICES.md.

LOOPØ is not made by, linked to or approved by WHOOP. WHOOP is a trademark of WHOOP, Inc.

---

**P.S.** I have been a WHOOP user for a year and a half, and I love it. I just wish the ecosystem were more open. Data like
this is critical for building foundational health models, so open hardware with sensors of this grade can really help
all of us.

— Het
