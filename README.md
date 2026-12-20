<div align="center">

# ☀️ SolarHub

**Your solar system. Your data. Your control.**

A self-hosted monitoring, analytics and battery-control dashboard for Deye / Sunsynk three-phase hybrid solar inverters — powered by a Raspberry Pi and a direct RS485 connection.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-Ready-C51A4A?logo=raspberrypi&logoColor=white)
![Modbus RTU](https://img.shields.io/badge/Modbus-RTU-167D8D)
![SQLite](https://img.shields.io/badge/Storage-SQLite-003B57?logo=sqlite&logoColor=white)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-555)](LICENSE)

[Features](#features) · [Hardware](#hardware) · [Installation](#installation) · [Configuration](#configuration) · [API](#api) · [Troubleshooting](#troubleshooting)

</div>

![SolarHub dashboard on desktop](https://clippy.cc/postimg/352470725186)

SolarHub connects directly to the inverter over Modbus RTU, records measurements locally and serves a responsive browser-based dashboard. No vendor cloud account, subscription, separate database server or frontend build process is needed for core inverter monitoring.

The project was designed around the Deye / Sunsynk 48 V three-phase hybrid inverter family (6–12 kW) and tested on a Raspberry Pi 3B+. Compatibility with other models and firmware revisions depends on their Modbus register map and serial settings.

## Features

| Area | What SolarHub provides |
| --- | --- |
| **Live monitoring** | PV production, PV strings, auxiliary generator input, household load, battery power and state of charge, grid import/export and calculated system losses. |
| **Historical analytics** | Interactive power graphs, selectable date ranges, energy totals and minimum/maximum recorded power. |
| **Household base load (Grundlast)** | Estimated continuous household demand in watts and its share of total electricity consumption, using the 10th percentile of historical load samples. |
| **Energy flows** | Electricity-source mix, solar-energy distribution, PV-source breakdown, self-sufficiency and self-consumption. |
| **Battery insights** | State-of-charge statistics, equivalent cycles, round-trip efficiency and remaining charging/discharging time estimates. |
| **Battery control** | Configurable upper and lower state-of-charge thresholds that adjust the inverter's permitted charge and discharge currents. |
| **Financial & environmental insights** | Estimated electricity-cost savings, feed-in earnings, comparisons with system investment and illustrative CO₂/equivalence figures. |
| **Home Assistant** | Local HTTP endpoints for REST sensors and other automations. |
| **Resilient operation** | Automatic restart through systemd, Wi-Fi access-point recovery, USB database backup attempts and optional Telegram alerts. |

The web interface is responsive and currently uses German labels. Financial, battery-health and environmental figures are estimates derived from the recorded data and configured assumptions, not certified meter readings or measurements of actual battery degradation.

### How base load is estimated

SolarHub sorts the household power samples for the selected period and selects their 10th-percentile value (nearest index). This is a more useful indicator of persistent demand than a single minimum reading. Estimated base-load energy is the resulting power multiplied by the elapsed hours in the selection, and its percentage is calculated relative to recorded household energy.

The statistic depends on the selected time window, historical aggregation and data completeness. It is not a measurement of every permanently operating appliance.

## Architecture

```mermaid
flowchart LR
    INV["Deye / Sunsynk inverter"] <-->|RS485 · Modbus RTU| PI["Raspberry Pi · SolarHub"]
    PI -->|Live readings + minute averages| DB[("SQLite")]
    DB --> PI
    PI -->|HTTP| UI["Browser dashboard"]
    PI -->|HTTP API| HA["Home Assistant"]
    PI -.->|Optional| TG["Telegram"]
    PI -.->|Periodic copies| USB["USB backup"]
```

- **Backend:** Python, PyModbus, SQLite, built-in threaded HTTP server.
- **Frontend:** Native HTML, CSS and JavaScript with custom charts; no Node.js or framework build step.
- **Sampling:** Approximately once per second, with averages written to the historical database roughly every minute. Actual sampling depends on serial response times.
- **Storage:** Local SQLite database (`solarhub/database.db`).

## Hardware

| Component | Notes |
| --- | --- |
| Raspberry Pi | Tested on the Pi 3B+; other compatible Linux systems may require adaptation. |
| USB–RS485 adapter | An adapter such as [the one used in the original setup](https://www.amazon.de/dp/B09SB85W3J) connects the Pi to the inverter. |
| RJ45 cable | For the inverter's RS485/Modbus connection, **not Ethernet networking**. |
| USB SSD or microSD | An SSD is recommended for long-running data logging. |
| USB backup drive | Optional removable storage for local database backups. |

![SolarHub hardware setup diagram](https://clippy.cc/postimg/918690058761)

### RS485 wiring

The original tested setup used the following RJ45 pin assignment. **Confirm the exact model's communication-port pinout in its documentation before connecting anything.** Do not connect this cable to an Ethernet switch or open the inverter enclosure.

| RJ45 pin | RS485 adapter terminal |
| --- | --- |
| 6 | GND |
| 7 | A |
| 8 | B |

![Original RJ45 pinout illustration](https://clippy.cc/postimg/803908543956)

Connect the adapter to the appropriate inverter Modbus port and connect its USB end to the Raspberry Pi. Follow the inverter manufacturer's safety and connection instructions.

## Installation

### 1. Prepare Raspberry Pi OS

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to install Raspberry Pi OS Lite on an SSD or microSD card. Set a username, enable SSH and configure Wi-Fi before writing the image. Use a distribution with Python 3.11 or newer (the backup manager imports `datetime.UTC`).

Boot the Pi and connect from another computer:

```bash
ssh YOUR_USERNAME@YOUR_PI_IP
```

### 2. Download SolarHub

```bash
sudo apt update
sudo apt install -y git python3 python3-pymodbus python3-requests
git clone https://github.com/MerlinHof/deye-hybrid-inverter-web-interface.git
cd deye-hybrid-inverter-web-interface
```

Review the inverter register map, battery limits and network configuration before starting the service. In particular, confirm that your inverter and BMS support the configured charge and discharge currents.

### 3. Install and start the service

```bash
sudo python3 setup.py
```

The installer installs the Modbus and Wi-Fi recovery packages, creates `solarhub.service` in systemd and enables it at boot. It runs the application as root because the current implementation manages networking and removable storage.

Check whether it is running:

```bash
sudo systemctl status solarhub
sudo journalctl -u solarhub -f
```

### 4. Open the dashboard

On a device connected to the same trusted network, open:

```text
http://YOUR_PI_IP/
```

The HTTP server listens on port **80** by default. Allow time for data collection before opening historical statistics.

> [!IMPORTANT]
> SolarHub's current HTTP server has no built-in authentication or HTTPS and exposes database-query and Wi-Fi-management functionality. Keep it on a trusted, isolated local network. Do not expose port 80 directly to the internet; use appropriate network isolation and access controls for remote access. The Wi-Fi fallback should have a strong password configured.

## Configuration

Settings are stored in [`solarhub/config.json`](solarhub/config.json). Local overrides in `solarhub/secrets.json` are recursively merged with those settings by the backend and are excluded from Git.

| Setting | Meaning |
| --- | --- |
| `battery.capacity` | Battery capacity in Wh (example: 14,336 Wh). |
| `battery.charge.limit` / `battery.discharge.limit` | SoC limits as decimals from 0 to 1. |
| `battery.charge.maxCurrent` / `battery.discharge.maxCurrent` | Allowed current in A when charging/discharging is enabled. |
| `battery.*.register` | Inverter register used to set the corresponding current limit. |
| `inverter.slave_id` | Modbus device address. |
| `inverter.modbusRegisters` | Register addresses and signed-value decoding rules. |
| `wifiAP` | Recovery access-point SSID, address prefix and password. |
| `telegram.enabled` | Enable or disable Telegram notifications. |
| `costPerKwh` | Purchased electricity price per kWh. |
| `earningsPerKwh` | Feed-in remuneration per kWh. |
| `totalSystemCost` | Investment cost used by financial estimates. |
| `location` | Latitude and longitude used by dashboard features. |

### Local secrets

Create `solarhub/secrets.json` on the Pi; replace these example values with your own. Never commit actual credentials.

```json
{
  "telegram": {
    "enabled": true,
    "botToken": "YOUR_TELEGRAM_BOT_TOKEN",
    "channelId": "YOUR_TELEGRAM_CHAT_ID"
  },
  "wifiAP": {
    "password": "YOUR_STRONG_AP_PASSWORD"
  }
}
```

Telegram is optional; set `enabled` to `false` if you do not use it. If using the fallback access point, choose a WPA passphrase of at least eight characters. The current network manager can otherwise create an open access point.

After modifying settings:

```bash
sudo systemctl restart solarhub
```

**Battery control:** The logger writes zero to the configured permitted-current register when its respective SoC threshold is reached, and restores the configured current otherwise. This is supplementary software control, not a replacement for the inverter's safety features or the battery BMS. Do not assume the included example register addresses, currents or battery limits are appropriate for your installation.

## API

The dashboard uses local HTTP endpoints under `/api/`. Numeric live values are in watts except for battery state of charge, which is a percentage. Timestamps are Unix milliseconds.

| Method | Endpoint | Response |
| --- | --- | --- |
| GET | `/api/live/raw` | JSON array containing the latest snapshot. |
| GET | `/api/live/solar_power` | Current PV power in W. |
| GET | `/api/live/load_power` | Current household load in W. |
| GET | `/api/live/batt_soc` | Battery state of charge in %. |
| GET | `/api/live/summary` | Human-readable German status summary. |
| GET | `/api/historical/raw?start=…&end=…&blockLength=…` | Aggregated historical data; all time parameters in milliseconds. |
| GET | `/api/historical/peak?start=…&end=…&key=p_load` | Minimum and maximum values for the selected field. |
| GET | `/api/historical/oldest` | Oldest stored historical row. |
| GET | `/api/config` | Base configuration, without merging local secrets. |

The HTTP server serves API responses as plain text; parse the structured responses as JSON.

### Home Assistant example

Add the following to your Home Assistant configuration, substituting the Pi's local address. Merge this into an existing `rest:` section if you already have one.

```yaml
rest:
  - resource: http://YOUR_PI_IP/api/live/raw
    scan_interval: 10
    sensor:
      - name: SolarHub PV Power
        unique_id: solarhub_pv_power
        value_template: "{{ value_json[0].p_sun }}"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
      - name: SolarHub Household Load
        unique_id: solarhub_household_load
        value_template: "{{ value_json[0].p_load }}"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
      - name: SolarHub Battery SoC
        unique_id: solarhub_battery_soc
        value_template: "{{ value_json[0].batt_soc }}"
        unit_of_measurement: "%"
        device_class: battery
        state_class: measurement
```

For historical API requests, use the actual desired start/end in Unix milliseconds and a positive aggregation interval. Restrict access to trusted clients.

## Storage, backups & updates

SolarHub stores the latest readings in the `live` table and minute averages in `logs`. The backup manager attempts to mount a removable USB partition and then copies the database hourly into date-based files under `/mnt/backupusb/dbBackups`. Files for the same date are overwritten and old backups are removed when storage space is low. These file copies are not guaranteed to be transaction-consistent; maintain independent, tested backups of your data.

Before updating, stop the service and make an independent backup of the database (including any WAL file), configuration and local secrets. Preserve those files and review local changes:

```bash
sudo systemctl stop solarhub
git status
# Back up your local files; review configuration changes before pulling.
git pull --ff-only
sudo systemctl start solarhub
sudo journalctl -u solarhub -n 50
```

Avoid overwriting your installation-specific settings or logging database. If the pull fails because of local changes, resolve those changes deliberately rather than resetting the repository.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No inverter data | Confirm the correct communication port, verified pinout, RS485 A/B wiring, USB adapter detection, serial settings and Modbus address. |
| Dashboard unreachable | Verify the Pi's IP address, port 80 and service status. Check for another HTTP server occupying port 80. |
| Service stops or restarts | Inspect `sudo journalctl -u solarhub -n 100` for dependencies, Python compatibility or connection errors. |
| Historical data empty | Confirm that the logger is receiving readings and writing `database.db`; allow enough time for minute averages. |
| Incorrect statistics | Review the date range, register map, battery capacity, energy prices and data gaps. |
| USB backup fails | Check the mount directory, drive format, permissions, free space and backup-manager log output. |
| Wi-Fi disconnected | Look for the configured recovery access point; use the settings screen to reconnect to a trusted network. |

## Project structure

```text
SolarHub/
├── setup.py                  # Dependency installation and systemd service
├── solarhub/
│   ├── main.py               # Starts application threads
│   ├── logger.py             # Modbus reads, logging and battery control
│   ├── config.json           # System configuration
│   ├── helper.py             # Configuration loading / local overrides
│   ├── dbManager.py          # SQLite access
│   ├── api.py                # HTTP API
│   ├── server.py             # HTTP server and static frontend
│   ├── wifiManager.py        # Network recovery and configuration
│   ├── backupManager.py      # USB database copies
│   ├── telegram.py           # Optional notifications
│   └── frontend/            # Dashboard, charts, settings and assets
└── LICENSE
```

## Contributing

Issues, bug reports and improvements are welcome. For inverter-specific issues, include the model, firmware, operating system, Python/PyModbus versions and relevant sanitized logs. Do not include credentials, private network information or personal energy records.

When adding a model or changing register definitions, document the source and verify the behavior against compatible hardware. Avoid changes that could send unverified control values to an inverter.

## License

SolarHub is published under the [Creative Commons Attribution–NonCommercial–ShareAlike 4.0 International license](LICENSE). See the license for attribution, noncommercial-use and share-alike requirements.

---

<div align="center">

Built by [Merlin Hof](https://github.com/MerlinHof) · Independently developed, not affiliated with Deye or Sunsynk.

</div>
