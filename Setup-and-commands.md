# Setup and commands

## Build and flash

Requirements: `arduino-cli` with the esp32 core, plus the OneWire and DallasTemperature libraries.

The build uses FQBN `esp32:esp32:esp32s3:FlashSize=16M,PartitionScheme=app3M_fat9M_16MB,PSRAM=opi,CDCOnBoot=cdc`,
which gives two 3 MB update slots. Updates over the air can't change this partition layout.

1. `./rcctl wifi`: enter the cabin's Wi-Fi name and password, and optionally a second network for testing
   elsewhere. They're kept in `~/.config/recirc/wifi`, never in git. The board joins whichever network it sees,
   preferring the first, and scans again after 3 minutes without Wi-Fi.
2. Connect the board by USB-C and run `./rcctl flash`.
3. `./rcctl status` should show the build, the time and the board's IP address.

`rcctl` keeps its other secrets in `~/.config/recirc/` as well: the LAN command token, the telemetry token and the
firmware token. They're created on first use and compiled into the firmware (`secrets.h`, which is git-ignored).

## At the cabin

The controller gets its address from DHCP and sweeps whatever /24 subnet it lands on, so moving between networks needs
no changes. Once it's on the cabin's network:

1. `./rcctl cmd upload on`: start telemetry and Pushover alerts.
2. Register the phones. For each family phone:
   - Settings → Wi-Fi → (the cabin network) → **Private Wi-Fi Address: Fixed**
   - Read the **Wi-Fi Address** on that screen.
   - `./rcctl cmd phone add aa:bb:cc:dd:ee:ff name`
3. Pair Hue: for each bridge (the cabin's are .143, .144 and .145), press its round link button, then within 30 s
   run `./rcctl cmd hue pair <bridge ip>`. `./rcctl cmd hue` lists the bridges with their Zigbee channels, and
   battery readings start 3 minutes later.
4. Check `./rcctl status`: `return_F` should show the return-line temperature and `someone_home` should be true.
5. Run `./rcctl cmd guests`. Any private-address device listed that stays at the cabin when nobody is there (an
   iPad, say) should be excluded with `./rcctl cmd guest ignore <mac>`.

`rcctl` uses `http://recirc` by default. Run `export RCCTL_HOST=recirc.local` if the bare name doesn't resolve.

## Console commands

Send these over USB serial, or with `./rcctl cmd ...` on the LAN (that needs the LAN token).

| Command | What it does |
|---|---|
| `run` / `stop` | Start a run now (still limited by `maxrun`) / stop it |
| `mode auto\|home\|away` | Presence from phones and Hue / always home / never run on schedule |
| `set` | List the settings |
| `set interval <min>` | Minutes between scheduled runs, aligned to the hour (default 20) |
| `set maxrun <s>` | Longest run (default 80) |
| `set rise <°F>` | Stop once the return line has warmed this much (default 4.0) |
| `set hold <min>` | How long someone counts as home after the last phone or light sighting (default 60) |
| `set quiet 23-7` | No scheduled runs in these hours |
| `phone add <mac> <name>`, `phone del <mac>`, `phones` | Manage the family phone list |
| `guests`, `guests on\|off` | List the private-address devices seen / count them as presence or not (default on) |
| `guest ignore <mac>`, `guest unignore <mac>` | Exclude a private-address device that is always there |
| `hue` | List the paired bridges: lights on, Zigbee channel, and this board's Wi-Fi channel |
| `hue pair <ip>`, `hue forget [ip]` | Pair a Hue bridge (up to four) / forget one, or all |
| `hue batteries` | Battery level of each Hue accessory, with names, and read them again now |
| `upload on\|off` | Telemetry to bedichek.org |
| `update check` | Look for new firmware now |
| `reboot` | Restart |

Settings are kept in flash and survive reboots and firmware updates.

## rcctl

| Command | What it does |
|---|---|
| `rcctl build` | Compile (writes `secrets.h` and `version.h` first) |
| `rcctl flash [PORT]` | First load over USB-C |
| `rcctl publish` | Build and put the firmware on bedichek.org; the controller pulls it within the hour |
| `rcctl update` | Publish, then also push over the LAN |
| `rcctl status` | The controller's state (JSON) |
| `rcctl log [BYTES]` | Recent output |
| `rcctl cmd WORDS...` | A console command |
| `rcctl wifi` | Set the Wi-Fi networks compiled into the firmware |
