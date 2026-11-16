# recirc: hot-water recirculation pump controller

A small Wi-Fi controller that runs the hot-water recirculation pump at the house. The pump is a Grundfos
running on 120 VAC at about 30 W. The controller runs the pump only when someone is home and only when the hot-water
return line has cooled, so hot water arrives quickly without the pump running all day.

![The controller in its enclosure](images/enclosure-2026-11-16.jpg)

*The controller as built (November 16, 2026). On the DIN rail: a Mean Well HDR-15-5 5 V supply (left) and the
Waveshare ESP32-S3-Relay-1CH (right). The line cord and the pump cord come in through strain reliefs in the
bottom. The DS18B20 probe cable (coiled at the top) comes in on the right, with its 4.7 kΩ pull-up beside the
board.*

## In short

- Every 20 minutes, at :00, :20 and :40, it runs the pump until the return line has warmed 4 °F, or for 80 s,
  whichever comes first.
- It runs only when someone is home, and never between 11 PM and 7 AM.
- It never runs the pump without a working return-line temperature reading.
- A run-now button runs the pump at any time.
- **Someone is home** when, within the last hour, a family phone or any guest's phone has been seen on the Wi-Fi,
  or a Hue light has been switched or dimmed.
- It posts telemetry to bedichek.org and pulls its own firmware updates from there. It needs no VPN or open ports
  at the house.

## Live data

[bedichek.org/home](https://bedichek.org/home/) plots the return-line temperature, pump runs and presence, alongside the
other house controllers. It also links the raw `recirc.txt` (the last 3 days) and a daily archive.

## Pages

- [[Hardware]]: parts, enclosure, wiring and the temperature probe
- [[How it works|How-it-works]]: the schedule, presence detection, safety rules, time, telemetry and updates
- [[Setup and commands|Setup-and-commands]]: building, flashing, moving it to the cabin, and the console commands

The source is in this repository: the firmware in [`recirc_esp32/`](../tree/main/recirc_esp32) and the command-line
tool [`rcctl`](../blob/main/rcctl).
