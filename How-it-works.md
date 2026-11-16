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
  - Only phones on the list count. Guests' phones are not detected.
  - iPhones use a private, sometimes rotating, address per network, so set each family phone's **Private Wi-Fi
    Address** to **Fixed** for the cabin network, then register that address.
- **A Hue light changed.** Every minute it reads the Hue bridge's local API and fingerprints every light's on/off
  state and brightness. A changed fingerprint means someone switched or dimmed a light.

If neither phones nor Hue are set up, it assumes someone is home. `mode home` and `mode away` override presence.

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
2026-11-16 14:25:00 status T 64.2 home 1 phone 12 hue 45 lights 3/41 runs 14 secs 410 rssi -62
# 2026-11-16 14:04:22 alert no return-line probe on the 1-Wire bus
```

In `status` lines, `phone` and `hue` are minutes since last seen (−1 means never), and `lights` is lights on / total.

On the local network, `http://recirc.local/status` returns the current state as JSON, and `http://recirc.local/log`
returns recent output.

## Firmware updates

The cabin's network can't be reached from outside, so the controller **pulls** its updates:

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
