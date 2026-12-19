# esp32-c3-adblock

[日本語 README](README_JP.md)

A **Pi-hole-style DNS ad-blocker** that runs on a **$2 ESP32-C3** — *no PSRAM required*.
Also builds for the **ESP32-S3**, classic **ESP32** and **ESP8266** (NodeMCU / D1 mini,
4 MB flash) — see [ESP32-S3 notes](#esp32-s3-notes) and [ESP8266 notes](#esp8266-notes).

> 📰 Featured on [Tom's Hardware](https://www.tomshardware.com/networking/clever-hacker-fits-537-000-domains-in-a-tiny-usd5-esp32-ad-blocking-dongle-firmware-uses-only-around-50kb-of-ram-and-can-answer-blocked-lookups-in-10-milliseconds), [XDA Developers](https://www.xda-developers.com/this-tiny-esp32-powered-gadget-blocks-537000-domains-only-uses-50kb-of-ram/), and [Korben](https://korben.info/en/half-million-ad-blocking-domains-50kb-ram-esp32.html).

The trick everyone misses: you don't need to keep the blocklist in RAM. Store the
domains as **sorted 40-bit hashes in flash** and binary-search them. 140,000+ domains
fit in ~0.7 MB of flash and are matched in ~10 ms, using **~50 KB of RAM**.

```
query in ──▶ extract domain ──▶ FNV-1a hash (+ parent suffixes)
         ──▶ binary-search the flash hash table
              ├─ hit  ──▶ answer 0.0.0.0   (sinkholed)
              └─ miss ──▶ forward to upstream resolver, relay the reply
```

## Why this is interesting

Most ESP32 DNS sinkholes load the blocklist (domain *strings*) into RAM, so they
demand PSRAM. This project stores fixed **5-byte (40-bit) hashes in flash** instead:

| | string-in-RAM approach | this (hash-in-flash) |
|---|---|---|
| Hardware | ESP32 + PSRAM (~$8) | ESP32-C3, no PSRAM (~$2) |
| 141k domains | ~2.5 MB of RAM | **0.67 MB of flash** |
| RAM used | most of it | **~50 KB** |
| Lookup | string compare | ~18 flash reads (~10 ms incl. WiFi RTT) |
| Collisions | n/a | 0 at 141k (1 at 537k) |

**Why 40 bits?** It's the sweet spot for this flash budget. Collisions follow the
birthday bound — at 141k domains you get ~0, at 537k about 1 (i.e. one unlucky
domain gets over-blocked). Dropping to 32 bits would save 20% of the flash but
cost ~7 collisions at 250k; going to 64 bits wastes 3 bytes per domain to solve
a problem you don't have.

The same trick works on bigger chips — it isn't a C3 workaround. On a 16 MB
ESP32-S3 these hashes hold **~2.7M domains** vs ~466k for strings in 8 MB of
PSRAM. Hashes in flash beat strings in PSRAM basically everywhere; the C3 just
makes it undeniable.

**Optional speedup on PSRAM-equipped chips:** on ESP32 / ESP32-S3 targets with
PSRAM, the whole sorted hash table (5 bytes per domain) is copied into PSRAM at
boot and binary-searched in memory — no LittleFS seek/read per lookup. The flash
format stays identical, so the C3 / ESP8266 path is unchanged and boards without
PSRAM silently fall back to the flash index. See [ESP32-S3 notes](#esp32-s3-notes).

## Hardware

- Any **ESP32-C3** board (tested on a C3 SuperMini), 4 MB flash, **no PSRAM needed**
- Any **ESP32-S3** board (e.g. DevKitC-1 / S3 SuperMini), 4 MB flash, **no PSRAM needed**:
  `pio run -e s3 -t upload` and `pio run -e s3 -t uploadfs` — on modules with 2 MB
  QSPI PSRAM the blocklist is cached in PSRAM for faster lookups — see [ESP32-S3 notes](#esp32-s3-notes)
- Classic **ESP32** (DevKit / WROOM, 4 MB) also builds: `pio run -e esp32dev -t upload` and `pio run -e esp32dev -t uploadfs` (confirmed on real hardware in #40; the C3 is the main tested target). Its temperature reading is uncalibrated, so treat it as approximate.
- **ESP8266** (NodeMCU / D1 mini / any ESP8266EX with 4 MB flash) also builds: `pio run -e esp8266 -t upload` — see [ESP8266 notes](#esp8266-notes) for what changes
- Power it from a **stable USB source** (a phone charger or your router's USB port).
  Cheap/loose USB-C→A adapters can brown out the radio during WiFi transmit.
- A **USB-A → USB-C dongle** lets it plug straight into the spare USB port on the
  back of most routers — no power supply, no extra box.

### ESP32-S3 notes

The S3 is a first-class build target (`-e s3`); the code is shared with the C3
build and PSRAM is **optional**.

#### PSRAM acceleration (2 MB QSPI)

The `s3` environment sets `board_build.arduino.memory_type = qio_qspi` and
`-DBOARD_HAS_PSRAM`, which enables the 2 MB Quad/QSPI PSRAM on common S3 modules.
At boot `loadBlocklistToPsram()` copies the entire sorted hash table into PSRAM
(`ps_malloc`) and `inFlash()` becomes a pure in-memory `lower_bound` — no
LittleFS seek + ~18 flash reads per query. With the 148,351-domain list that's
~742 KB of PSRAM, leaving ~1.3 MB free. The list is reloaded after every
blocklist OTA/fetch, so the cache never goes stale.

How to tell it worked (serial @115200):

```
[psram] blocklist in PSRAM: 148351 hashes, 741755 bytes (free 1353331)
[mem] PSRAM size 2095087, free 1353331, blocklist-in-PSRAM yes
```

`/stats.json` also exposes `psram`, `psfree` and `blram` (true when the PSRAM
path is active), and the dashboard shows it in the system table. If PSRAM is
absent, too small (needs list size + 64 KB headroom) or allocation fails, the
firmware logs `[psram] ... using flash index` and keeps the original flash-index
path — no brick, no config change needed.

> ⚠️ **`qio_opi` is wrong for these modules.** They use Quad (QSPI) PSRAM, not
> Octal. Setting OPI makes the bootloader fail with
> `opi psram: PSRAM ID read error ... wrong PSRAM line mode`; the app still boots
> (fallback works) but `psram` reports 0 and the speedup is lost. The SDK config
> for this core is `CONFIG_SPIRAM_MODE_QUAD=y`.

A ready-to-flash package for a 4 MB ESP32-S3 is included:
[`firmware/esp32-s3-adblock-flash.zip`](firmware/esp32-s3-adblock-flash.zip)
(with [`*.sha256`](firmware/esp32-s3-adblock-flash.zip.sha256) for integrity checking).
It contains the bootloader, partition table, `boot_app0`, application image and a
`flash.py` helper — see `README.txt` inside the archive for the exact `esptool.py`
commands. Build from source instead if you want to change the settings or credentials.

```bash
pio run -e s3 -t upload
pio run -e s3 -t uploadfs
pio device monitor -e s3
```

- **USB:** `Serial` goes over the S3's native USB CDC (GPIO19/20). On boards with
  both a USB-C and a UART header, use the native USB port for flashing/monitoring.
- **Flash layout:** the same 4 MB dual-OTA `partitions.csv` as the C3 (two 1.3125 MB
  app slots + ~1.3125 MB LittleFS). Boards with 8/16 MB flash can enlarge the slots
  in `partitions.csv`; the 4 MB layout works on them unchanged.
- **BOOT button:** GPIO0 on DevKitC-1 / SuperMini boards. Hold it at power-on to
  clear saved WiFi and open the setup portal, same as on the C3.
- **Names:** to keep existing setups working, the S3 build uses the same
  `c3adblock.local` dashboard name and `C3-AdBlock-XXXX` setup AP as the C3 build.
- **TX power:** the C3 SuperMini antenna retry is C3-only; on an S3 with a poor
  antenna, pin a level with `-DWIFI_TX_POWER=WIFI_POWER_8_5dBm` in `build_flags`.

### ESP8266 notes

The ESP8266 runs the blocker too — it never had PSRAM to begin with, and the whole
blocklist lives in flash as 40-bit hashes either way. It is the slowest and most
cramped target, but it is the cheapest board you can plug into a router.

```bash
pio run -e esp8266 -t upload
pio run -e esp8266 -t uploadfs
```

What changes on the ESP8266 (the C3 and classic-ESP32 builds are untouched):

| | ESP32-C3 | ESP8266 |
|---|---|---|
| Flash used | ~1.24 MB | ~0.50 MB of a 1,044,464-byte app slot |
| Static RAM | 78 KB of 320 KB | 44 KB of 80 KB |
| Flash index (`INDEX_ENTRIES`) | 4096 | 1024 |
| Hash cache (`CACHE_SIZE`) | 256 | 64 |
| Tracked clients / custom domains | 96 / 200 | 32 / 50 |
| Client identification | IP + MAC (lwIP ARP table) | IP only (no ARP table exposed) |
| Temperature reading | internal sensor | 0 °C (no sensor) |
| Filesystem | 1.3 MB LittleFS | 1 MB LittleFS |

The smaller index still resolves the 112,556-domain default list with no misses: the
widest bucket is 112 hashes, well inside the 256-hash scan window, so every stored
hash stays reachable. If you load a much larger list, raise `INDEX_ENTRIES` and keep
`MAX_RANGE >= ceil(domains / INDEX_ENTRIES)` — `inFlash()` clamps the bucket it scans
to `MAX_RANGE`, so a too-small value silently misses hashes.

Two shims make it work: `src/prefs_shim.h` backs the ESP32's NVS `Preferences` API
with the ESP8266's EEPROM, and `getMac()` is stubbed out (the ESP8266 exposes no ARP
table). Firmware OTA stages the image in the free sketch space between the app and
the filesystem, and the HTTPS blocklist fetch uses BearSSL (`setInsecure()`,
`setBufferSizes(8192, 1024)`) instead of mbedTLS.

### Enclosure

A printable case for the C3 SuperMini: [`hardware/esp32-c3-supermini-enclosure.stl`](hardware/esp32-c3-supermini-enclosure.stl)

Printing notes:
- No supports needed; 0.2 mm layers, ~15% infill is plenty.
- **Keep the antenna end clear.** The C3's PCB antenna is the zig-zag trace on the
  short edge opposite the USB-C port — don't bury it in solid plastic or put metal
  near it, or your RSSI will suffer.
- Leave the vents open: the board idles around 45–55 °C.

The C3 case does **not** fit an ESP8266 dev board (it is 44 × 25 mm, sized for
the SuperMini footprint). For NodeMCU / D1 mini class boards use the parametric
case: [`hardware/esp8266-enclosure.py`](hardware/esp8266-enclosure.py) writes the
STL itself (no CAD tool needed), and
[`hardware/esp8266-enclosure.scad`](hardware/esp8266-enclosure.scad) is the same
geometry for OpenSCAD. Pre-generated for the 30 × 58 mm NodeMCU:
[`hardware/esp8266-nodemcu-enclosure.stl`](hardware/esp8266-nodemcu-enclosure.stl)

Measure the board first — width across the two header rows, and length from the
USB end to the antenna end — then regenerate:

```
python3 hardware/esp8266-enclosure.py --board-w 30 --board-l 58 --out case.stl
```

It is a tray: the board drops in from the top, the side ribs catch the header
strips, the end wall leaves a slot for the USB plug, and the antenna end is left
open. Same printing notes as above.

## Build & flash (PlatformIO)

One USB flash to get going — after that, **firmware and blocklist both update over WiFi** (see below).

> ⚠️ Use a **current PlatformIO** — the VSCode PlatformIO extension's bundled core, or
> `pip install -U platformio` in a venv. The distro/apt `platformio` package (e.g. 4.3.4) is
> too old and fails with `AttributeError: ... 'resultcallback'` (issue #4). The platform version is
> pinned in `platformio.ini` (newer ones build the C3 image too big for the OTA slot).

```bash
# 1. copy the secrets template (gitignored, stays local) and edit it:
#    - WIFI_SSID / WIFI_PASS are optional — leave the placeholders and use the
#      on-device setup portal instead (below).
#    - Dashboard endpoints (/ban, /addblock, /upload, /update, /setupdate,
#      /forgetwifi) and OTA are intentionally unauthenticated — see "Security"
#      below. Only deploy on a trusted LAN.
cp src/secrets.example.h src/secrets.h
#    then edit src/secrets.h

# 2. build the blocklist hash table (default = StevenBlack base + Hagezi Light,
#    ~100k entries, WhatsApp/social safe)
python3 tools/build_blocklist.py data/blocklist.bin

# 3. flash firmware + the blocklist filesystem (the one and only USB flash)
pio run -t upload
pio run -t uploadfs          # ESP32-S3: add -e s3 to BOTH commands; classic ESP32: -e esp32dev

# 4. watch it boot, note the IP / open the dashboard
pio device monitor          # -> http://c3adblock.local
```

### Your own blocklists

`build_blocklist.py OUT.bin [SOURCE ...]` takes any mix of URLs and local files, in any of
these formats:

- **hosts files** — `0.0.0.0 ads.example.com tracker.example.com` (all domains on the line are included)
- **plain domain lists** — one domain per line
- **AdGuard / Adblock basic rules** — `||ads.example.com^` blocks, `@@||ok.example.com^`
  removes a domain (e.g. to mirror an AdGuard Home allowlist)

A blocked domain also blocks its subdomains. Rules a DNS hash list can't express (regex,
wildcards, `$` modifiers, cosmetic `##` rules) are skipped and counted. An `@@` rule only
un-blocks that exact entry — it can't carve a subdomain out of a blocked parent. If a source
can't be downloaded the build stops instead of silently producing a smaller list
(`--allow-missing` to override).

### WiFi setup (no re-flash needed)

If it can't connect (or you never set `secrets.h`), it starts an open access point
**`C3-AdBlock-XXXX`** with a captive portal — join it from a phone, pick your network,
type the password, done. To move it to a new network later: click **Forget WiFi** on
the dashboard, or hold the **BOOT** button while powering on, and the setup portal
comes back. (`/forgetwifi` requires auth now, so it's no longer a bare URL you can
just visit — see Security below.)

Some C3 SuperMini boards have a poorly matched antenna and misbehave at full TX power
(#50). The setup AP always runs at 8.5 dBm, and if the C3 can't join your WiFi at full
power it retries once at 8.5 dBm. To pin a power level, build with e.g.
`-DWIFI_TX_POWER=WIFI_POWER_8_5dBm` in `build_flags`.

## Over-the-air updates (no more USB)

The dashboard at **http://c3adblock.local** does it all:

- **Blocklist** — drop a freshly built `blocklist.bin` into *Blocklist → Upload*, or set a
  URL under *Remote auto-update* and the device pulls a prebuilt `blocklist.bin`
  on a schedule. A fresh default list is rebuilt **every Monday** by GitHub Actions and
  published at a stable URL, so pasting this once keeps a device current on its own:
  `https://github.com/M-Abozaid/esp32-c3-adblock/releases/download/blocklist/blocklist.bin`
- **Firmware** — upload `.pio/build/c3/firmware.bin` (or `.pio/build/s3/firmware.bin`
  on an S3) under *Firmware → OTA update*; the device verifies it and reboots into
  the new image. Or push over WiFi from the CLI:
  ```bash
  pio run -t upload --upload-port c3adblock.local --upload-protocol espota
  ```

**4 MB flash tradeoff:** firmware OTA needs *two* app slots, which leaves ~1.3 MB for the
blocklist (**~250k domains max**). The aggressive 537k "ultimate" list only fits the
single-app partition table (no firmware OTA). Pick your tradeoff in `partitions.csv`.

## Security

**The dashboard and OTA are unauthenticated by design.** Every endpoint —
including `/upload`, `/update`, `/ban`, `/forgetwifi`, `/setupdate` and
`/fetchnow` — accepts requests with no login and no CSRF header, so browser
and command-line uploads work without any credentials:

```bash
# blocklist upload, no auth:
curl -F f=@blocklist.bin http://c3adblock.local/upload
# firmware OTA, no auth:
curl -F f=@firmware.bin http://c3adblock.local/update
```

Network OTA (`ArduinoOTA`, e.g. `pio run -t upload --upload-port c3adblock.local
--upload-protocol espota`) likewise needs no password.

**Tradeoff — read this before deploying.** Anyone who can reach the device on
the LAN can reflash it with arbitrary firmware, rewrite the blocklist, or kick
it back into setup mode — worth knowing given the device sits in the path of
every DNS query on your network. A webpage you visit can also trigger those
endpoints via plain `<img>`/`<form>` requests (drive-by CSRF). Only run this on
a trusted LAN, ideally one you control and that has no untrusted clients.
Everything is plain HTTP on :80 — this chip has no realistic budget for TLS.

Custom blocked-domain names are HTML-escaped before being rendered on the
dashboard, closing a stored-XSS path where a domain string containing markup
(added via `/addblock`) would otherwise execute in the viewing browser.

Out of scope for now: the WiFi setup portal's access point (`C3-AdBlock-XXXX`)
is still open (unencrypted) by design — it needs to be joinable without knowing
a password first. The real WiFi password you type into the portal is only as
safe as that local radio link during the brief setup window.

## Use it

Point a device's DNS at the C3's IP, or add it as a **secondary resolver** behind
your main DNS.

**Upstream resolver:** allowed lookups go to Quad9 by default. You can change it under
**UPSTREAM DNS** on the dashboard (presets, any IPv4, or "use router's DNS"). Keep a public
resolver if this box is the *backup* for a Pi-hole/AdGuard your router hands out, because
forwarding to it would fail exactly when the backup is needed. (From China, AliDNS
`223.5.5.5` is much faster than Quad9; see #47.)

**IPv6:** this resolver answers over IPv4. If your router also advertises an IPv6 DNS
server (RDNSS/DHCPv6), devices may use that and bypass the blocker, so turn it off or point
it elsewhere on the router.

Test:

```bash
dig @<c3-ip> doubleclick.net   # -> 0.0.0.0  (blocked)
dig @<c3-ip> github.com        # -> real IP  (forwarded)
```

## Gotchas (learned the hard way)

- **ModemManager** (default on Fedora/Ubuntu) grabs `/dev/ttyACM0` and toggles
  DTR/RTS, which **resets the C3** and blocks serial. Fix:
  ```bash
  sudo systemctl stop ModemManager
  echo 'ATTRS{idVendor}=="303a", ENV{ID_MM_DEVICE_IGNORE}="1"' | sudo tee /etc/udev/rules.d/99-esp-no-modemmanager.rules
  sudo udevadm control --reload-rules && sudo udevadm trigger
  ```
- The C3's USB-Serial-JTAG console can swallow early boot output until the host
  connects (`while(!Serial)` helps).
- DNS clients add an **EDNS OPT** record; a blocked reply must contain only the
  question + answer (ANCOUNT=1, NSCOUNT=ARCOUNT=0) or it's malformed.

## Done / how it could grow

- ✅ Web dashboard — per-client block/allow counts, ban a client, add custom domains
- ✅ mDNS (`c3adblock.local`) for discovery
- ✅ OTA — firmware + blocklist update over WiFi, plus scheduled remote blocklist pulls
- ✅ Captive-portal WiFi setup (no hardcoded creds)
- ✅ Weekly blocklist release + validated updates (a bad download never replaces a working list)
- ✅ Configurable upstream resolver
- ⬜ One-click browser web-installer (built in `docs/`, needs hosting again)
- ⬜ DNS answer cache + non-blocking forwarding (#40, #47)
- ⬜ Smaller on-flash format (#3/#21): 3-byte suffixes, ~40% more domains per MB
- ⬜ Act as the DHCP server (hand itself out as DNS) for true plug-and-play

## Credits

Inspired by [s60sc/ESP32_AdBlocker](https://github.com/s60sc/ESP32_AdBlocker) — the
"answer 0.0.0.0 for blocklisted domains" idea. This is an independent from-scratch
implementation focused on the hash-in-flash optimization for PSRAM-less chips.

## License

MIT — see [LICENSE](LICENSE).
