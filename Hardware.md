# Hardware

## Parts

| Part | Notes |
|---|---|
| [Waveshare ESP32-S3-Relay-1CH](https://www.waveshare.com/wiki/ESP32-S3-Relay-1CH) | ESP32-S3 with 16 MB flash and 8 MB PSRAM, 2.4 GHz Wi-Fi, one 10 A relay, a PCF85063 real-time clock and isolated RS485 (unused). Fits a DIN rail. |
| Mean Well HDR-15-5 | DIN-rail supply, 120 VAC in, 5 V DC out (2.4 A). It feeds the board's VCC/GND screw terminals. |
| DS18B20 probe | Waterproof 1-Wire temperature probe clamped to the hot-water return line |
| 4.7 kΩ resistor | 1-Wire pull-up, from data to 3.3 V |
| Push button (optional) | Run now |
| Enclosure | Hinged clear-lid box with a perforated backplate and a short DIN rail |
| Line cord and cord connector | 120 VAC in; the pump plugs into the switched connector |

The board takes **5 V DC only**, through USB-C or the VCC/GND screw terminals. Never connect 120 VAC to it. USB-C
from a phone charger also works for bench testing.

## Wiring

| Board | Goes to |
|---|---|
| Relay COM / NO | The pump's hot (line) wire, in and out. Neutral and ground go straight through to the pump. |
| VCC / GND screws | HDR-15-5 +V / −V (5 V) |
| 4-pin header, black (GND) | DS18B20 GND, and one side of the run-now button |
| red (3V3) | DS18B20 VDD, and one end of the 4.7 kΩ |
| yellow (IO1) | DS18B20 data, and the other end of the 4.7 kΩ |
| orange (IO2) | The run-now button's other side (uses the internal pull-up) |

DS18B20 lead colors are usually red = VDD, black = GND and yellow = data, but check your probe's datasheet.

Pins on the board itself: the relay is on IO47 (high = closed = pump on). The PCF85063 clock is on I²C, SDA 39 and
SCL 38, at address 0x51. RS485 uses 17/18/21 and isn't used.

## Mounting the probe

Clamp the DS18B20 to the bare return pipe near the water heater, metal to metal, and cover it with pipe
insulation. The controller decides when to stop each run from how far the return line warms, so the probe must read
the pipe, not the room.

## Notes on the enclosure

- Each cord enters through a strain relief in the bottom of the box, so a tug on a cord doesn't pull on the
  splices, and the lid closes. The probe cable enters on the right side.
- Keep the 120 VAC splices and the relay wiring away from the low-voltage probe and button leads.
- The relay is rated 10 A. The pump draws about 0.25 A.
- Bond the ground (green) straight through from the line cord to the pump's connector.

## Status lights

- Mean Well: blue means 5 V output is on.
- Waveshare: red PWR means the board is powered. The Relay LED shows when the relay is closed, i.e. the pump is
  running.
