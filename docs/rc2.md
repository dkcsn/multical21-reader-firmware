# Multical 21 Reader · 2.0.0-rc.2

This guide covers a private ESP32-S2 build running on a LOLIN S2 Mini with a CC1101 receiver. It documents the interface for comparison with the [public firmware](../README.md). There is no RC2 download in this repository.

The screenshots show the embedded Svelte 5 interface with **fictional readings, identifiers, network details and debug events**. Danish labels match the screenshots. Open any image for the full resolution.

[Dashboard](#dashboard) · [History](#history) · [WiFi](#wifi) · [Settings and Telnet](#settings-and-telnet) · [Radio diagnostics](#radio-diagnostics) · [Pins](#pins) · [JSON API](#json-api) · [Migration](#migration) · [Updates](#updates)

## Dashboard

Open `/#/status`. The top bar shows the age of the last valid frame, signal strength, alarms, time sync and MQTT. Select the reception indicator to inspect the radio or MQTT to open broker settings.

![Dashboard showing today's consumption above yesterday's comparison](screenshots/status.png)

| Reading | Interpretation |
| --- | --- |
| Målerstand | Cumulative volume in m³ |
| Beregnet flow | Change in volume divided by elapsed time between readings, expressed in L/min |
| Forbrug i dag | Litres used today, with yesterday in smaller type |
| Højeste flow i går | Yesterday's highest reported flow rate. 364 L/h divided by 60 gives 6.07 L/min. It says nothing about how long that rate lasted. |
| Rumtemperatur | Ambient reading at the water meter. The ESP chip temperature appears separately in the top bar. |

After a reboot, wait for a valid telegram before interpreting the total. Calculated flow needs two readings. Some fields depend on telegram type.

## History

Open `/#/history`. Choose hours, days, weeks, months or years. Use the arrows to move by a page and **Nu** to return to the current period. Expand the intervals below the chart to check exact values when annual bars look similar. Green and orange mark the extremes. The device reads stored history. The desktop simulator can generate examples for older dates.

![Hourly water use, minimum, maximum and period totals](screenshots/history.png)

## WiFi

Open `/#/wifi`. Scan for networks or enter a hidden SSID, supply the password, test the connection, then confirm. A test can disconnect the browser. Reconnect using the saved hostname or the address assigned by DHCP. The ESP wizard currently uses DHCP only.

![WiFi setup with a fictional network](screenshots/wifi.png)

## Settings and Telnet

Open `/#/config`. Enter the meter serial and 32 hexadecimal characters for the AES key. Leave saved secret fields empty to keep their values. Configure the broker, base topic and discovery prefix here. Restart after changing the meter or broker.

1. Find **Debugging · Telnet** below the meter settings.
2. Select **Aktivér debugging** to reveal the Telnet checkbox and log level.
3. Choose Verbose, Debug, Info or Warning. For browser logs alone, leave Telnet off.
4. For a temporary terminal session, select **Aktivér Telnet**, click **Gem indstillinger** and run `telnet multical21.local 23` with your own hostname.
5. Turn debugging off and save again. Telnet is unencrypted. Use it only on a trusted LAN. The screenshot shows both switches enabled for demonstration.

Under **Sprog**, choose Danish or English, or export the JSON template and import a translation. The ESP stores one additional language in LittleFS across reboots. Keep a separate copy of the translation.

![Firmware checks, meter, MQTT, Home Assistant, debugging, language and backup cards](screenshots/config.png)

## Radio diagnostics

Open `/#/diagnostics`. Compare the latest received packet with the latest valid reading for the configured meter. Other meters can produce radio activity without refreshing the water total. Inspect the RSSI graph, frame counters and average interval before changing reception thresholds. Missed frames are estimates. A rejected packet alone does not establish that the key is wrong.

The diagnostic cards cover the board, meter, network, services and firmware. Debugging retains up to 12 recent log entries in memory. Treat diagnostic exports and raw telegrams as private.

![Wireless M-Bus counters, signal graph, debug log and device cards](screenshots/diagnostics.png)

## Pins

Open `/#/pin`. Select a CC1101 signal to highlight both ends of the connection. Check the physical wiring before saving. Restart to apply a new mapping. These are the defaults for this board.

| CC1101 | MOSI | SCLK | MISO | GDO2 | GDO0 | CSN | VCC | GND |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LOLIN S2 Mini | GPIO 11 | GPIO 7 | GPIO 9 | GPIO 5 | GPIO 13 | GPIO 12 | 3V3 | GND |

![GDO0 selected on the CC1101 and GPIO 13 highlighted on the LOLIN S2 Mini](screenshots/pin.png)

## JSON API

Open `/#/api`. The hardware editor changes configuration only. Meter readings are read-only and history uses the backup workflow. The simulator additionally allows replacing simulated measurements.

| GET path | What to check |
| --- | --- |
| `/data.json` | Legacy Fibaro HC3 contract, including `total_m3`, `last_24h_m3` and `last_frame_age_s` |
| `/api/v1/measurements` | Check `valid` before using the reading and `last_frame_age_s` for freshness |
| `/api/v1/history?unit=1&offset=0` | Daily values in litres. Units 0–4 select hours through years. Increment offset for older pages. |
| `/api/v1/radio`, `/api/v1/diagnostics`, `/api/v1/debug` | Receiver details, diagnostics and recent log |
| `/api/v1/mqtt`, `/api/v1/discovery` | MQTT payload preview and Home Assistant discovery definitions |
| `/api/v1/state`, `/api/v1/config`, `/api/v1/credentials` | Configuration envelope, settings and credential presence flags |
| `/api/v1/pins`, `/api/v1/languages`, `/api/v1/update` | Radio wiring, additional languages and update status |

![JSON editor with a short example configuration](screenshots/api.png)

## Migration

1. Export the old history and settings before flashing. Save the original daily values, the latest total, broker topic, discovery prefix and HC3 URL. Keep credentials separately. Never format LittleFS during an upgrade.
2. On RC2, use **Indstillinger → Backup · Gendannelse** to download a JSON archive. It contains selected settings and persistent history. It omits passwords, the AES key, minute samples in RAM, GPIO mapping, radio thresholds and translation files. The archive still contains private identifiers.
3. Check an RC2 archive against the same meter before restoring. CRC checks detect corruption. Only use trusted files. A legacy graph export is a comparison record, not a directly importable RC2 archive.
4. After reboot, check history loading and wait for a valid reading. Compare every completed day and the meter total. Allow for consumption since export.
5. Compare HC3 with `/data.json`. Check the configured MQTT state topic and confirm entity updates in Home Assistant. The ESP preview contains 27 discovery entries, including the 16 legacy entries. The simulator has 37 examples. A connected broker alone cannot confirm receipt by either client.

## Updates

The device checks [GitHub Releases](https://github.com/dkcsn/multical21-reader-firmware/releases) after network and time sync and every 12 hours after success. A failed check retries after an hour. **Indstillinger → Firmware** also offers a manual check. A newer compatible stable release triggers a notification. Publishing documentation or pushing a commit does not trigger an installation.

Automatic installation is opt-in. The updater checks the board-specific asset name, available OTA space, ESP32-S2 image header and SHA-256 digest from GitHub. It waits for a recent valid meter reading and writable, loaded history before installing. Installation restarts the reader. A GitHub digest does not constitute a separate publisher signature.

The update flow takes inspiration from the AMS Reader [upgrade helper](https://github.com/UtilitechAS/amsreader-firmware/blob/9efd203517bdfb6bfbbd14be86f696b65320cd1e/ui/src/lib/UpgradeHelper.js) and [web server](https://github.com/UtilitechAS/amsreader-firmware/blob/9efd203517bdfb6bfbbd14be86f696b65320cd1e/src/AmsWebServer.cpp). See also the [GitHub Releases API](https://docs.github.com/en/rest/releases/releases) and [ESP32-S2 OTA documentation](https://docs.espressif.com/projects/esp-idf/en/v4.4.8/esp32s2/api-reference/system/ota.html).
