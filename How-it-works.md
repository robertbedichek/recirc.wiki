# How it works

## Schedule

Every `interval` minutes, on the clock (20 by default, so :00, :20 and :40), the controller checks two things:

1. Someone is home (see below).
2. It isn't quiet hours (23:00–07:00 Pacific by default).

If both are true, it starts the pump and watches the return-line temperature. The run stops when the return line is
`rise` °F (4 by default) warmer than when it started, or after `maxrun` seconds (80 by default), whichever comes
first. A return line that is already warm rises quickly, so that run is short.

The **run-now button** (IO2) starts a run at any time, whether or not anyone is home and even during quiet hours.

## Safety rules

- The pump never runs without a working return-line temperature reading. If the probe is missing, the scheduled run
  is skipped and an alert is logged. If the probe stops answering during a run, the pump stops.
- No run lasts longer than `maxrun`.
- A new firmware image that can't reach bedichek.org within 2 minutes of booting is rolled back (see below).

## Presence: is someone home?

Someone counts as home if, within the last `hold` minutes (60 by default), either:

- **A family phone was on the Wi-Fi.** Every 2 minutes the controller sends an ARP request (the network's
  address lookup) to every address in its own /24 subnet. It then checks the replies against a list of registered
  phone MAC addresses. Because it uses whatever subnet DHCP gave it, it works the same on any network.
  - iPhones use a private, sometimes rotating, address per network, so set each family phone's **Private Wi-Fi
    Address** to **Fixed** for the house network, then register that address.
- **Any device with a private Wi-Fi address was on the Wi-Fi** (`guests`, on by default). The same sweep notes every
  other device whose MAC address is *locally administered*, the randomized kind phones use on Wi-Fi. Fixed gear
  like the router, Hue bridge, cameras and a computer left on uses its real, manufacturer-assigned address, so it
  never counts. Visitors' phones therefore count without being registered.
  - Why not just "any device that joins"? Always-on gear drops off and rejoins on its own (sleep, address renewal,
    roaming), which would make the house look occupied when it's empty.
  - A private-address device that stays at the house, such as an iPad, would keep the house "occupied". List what
    has been seen with `guests`, and exclude a device with `guest ignore <mac>`.
- **A Hue light changed.** Every minute it reads each paired Hue bridge's local API (up to four) and fingerprints every light's on/off state and brightness. A changed fingerprint means someone switched
  or dimmed a light.

If phones, guests and Hue are all off, it assumes someone is home. `mode home` and `mode away` override presence.

## Time

The time comes from NTP and is kept through power and network outages by the onboard PCF85063 clock chip, which keeps
UTC. The schedule and quiet hours use Pacific time, including daylight saving.

## Telemetry

With `upload on`, every log line is posted to `https://bedichek.org/home/api/ingest/recirc`, which appends it to
`recirc.txt` on the server. Lines that contain "alert" are also sent as Pushover notifications. If the internet is
down, the lines wait in a 512 KB queue in PSRAM (days' worth) and are sent later.

Example lines:

```
2026-11-16 14:20:00 run schedule warm secs 34 start 61.2 end 65.4 peak 65.6
2026-11-16 14:25:00 status T 64.2 home 1 phone 12 guest 3 devices 2 hue 45 lights 3/41 runs 14 secs 410 rssi -62
2026-11-16 14:26:10 arrive guest 1 present 2
# 2026-11-16 14:04:22 alert no return-line probe on the 1-Wire bus
```

In `status` lines, `phone`, `guest` and `hue` are minutes since last seen (−1 means never), `devices` is how many guest
devices were seen within the hold time, and `lights` is lights on / total. An `arrive` line means a family phone or
guest device appeared after being away longer than the hold time. It holds no MAC addresses or names.

A private page charts the file: each pump run is a triangle (hover for the trigger, length and temperatures), with
rows of dots above for "someone home", family phone, guest device and Hue light, purple stars for arrivals, and × for
alerts. There's an example on the [[Home]] page.

## Hue batteries

The coin cells in the house's Hue dimmers last about a year, much less than the same switches at a second, warmer
house. To find
out why, the controller also watches the Hue accessories. Once after it starts, and then every day at 09:00, it reads
each bridge's battery-powered accessories (dimmers, buttons, tap dials and motion sensors) and its Zigbee channel:

```
2026-11-18 09:00:00 hue radio 143 zigbee 25 wifi 6
2026-11-18 09:00:00 hue battery 143.2 87 reachable 1 model RWL022
```

`143.2` is the bridge's last address byte and the bridge's id for the accessory. `rcctl cmd hue batteries` shows
their names, which stay out of the log file. `wifi` is the 2.4 GHz channel of the access point the controller is
on. Hue and 2.4 GHz Wi-Fi share a band, so a Zigbee channel that overlaps the Wi-Fi channel makes the switches
retry, and that drains their cells.

What the percentage means: a v2 dimmer's scale runs from about 3.0 V (0%) to 3.25 V (100%). At the second house
(2026-11-18), the office dimmer read 1% with a cell measuring 3.05 V, and 100% within 20 minutes of a fresh 3.25 V cell.
A dimmer quits a little under 3 V, because its cell sags while it transmits, and cold makes that sag worse. So 1% means
near this dimmer's cutoff, though a lithium coin cell can sit just under 3 V for a long time. Ten of eleven v2
dimmers read 1% that day and still worked.

Every hour the controller also checks the bridges, without logging, and raises an alert when an accessory that was
reachable stops responding.

The server copies these lines into `recirc_hue.txt` every morning and keeps them indefinitely. The page draws each
accessory's battery level over time, with a table of drain rates (% per month) and whether each bridge's Zigbee
channel overlaps the Wi-Fi channel.

![Hue battery levels, first two days](images/example-hue-batteries.png)

*The first two days of readings from 15 accessories on two bridges (November 18–19, 2026). Most v2 dimmers sit at 1%.
The jump to 100% at 4:23 PM on the 18th is a dimmer getting a fresh cell. One v1 dimmer and both motion sensors were
unreachable (× markers).*

| Wi-Fi 2.4 GHz channel | Clear Hue channels | Overlapping |
|---|---|---|
| 1 | 20, 25 | 11 (15 is near the edge) |
| 6 | 11, 25 | none (15 and 20 are near the edges) |
| 11 | 11, 15 | none (20 and 25 are near the edges) |

Keep each bridge 3 to 6 ft from the nearest Wi-Fi router or satellite, and set the 2.4 GHz channel width to 20 MHz.

On the local network, `http://recirc.local/status` returns the current state as JSON, and `http://recirc.local/log`
returns recent output.

## Firmware updates

The house's network can't be reached from outside, so the controller **pulls** its updates:

1. Every hour, or right away after `update check`, it reads `recirc.json` (build name, size, SHA-256) from a
   token-protected directory on bedichek.org.
2. If the build differs from its own, it downloads `recirc.bin`, checks the SHA-256 and installs it into the
   spare 3 MB slot.
3. After rebooting, the new image has 2 minutes to reach bedichek.org. If it does, it is marked good. If not, the
   board goes back to the previous image.

On the same LAN, `rcctl update` also pushes the build directly. It publishes the same build first, so the hourly
check doesn't replace it.

The compiled firmware contains the Wi-Fi password, so it is served only with a token and is never committed to
git.
