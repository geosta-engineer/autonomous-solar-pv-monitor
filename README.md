# ☀️ Autonomous Solar PV Monitor

> 🔒 **Source code is private.** This repository is a project showcase only. For inquiries, visit [my portfolio](https://geosta-engineer.github.io/gs-portfolio/) or contact giorgos.stavaras@gmail.com

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?style=flat-square&logo=flask&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-Zero%20W-A22846?style=flat-square&logo=raspberry-pi&logoColor=white)
![INA219](https://img.shields.io/badge/Sensor-INA219-yellow?style=flat-square)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![I2C](https://img.shields.io/badge/Protocol-I2C-lightgrey?style=flat-square)

## Overview

A self-contained monitoring system for off-grid solar photovoltaic installations. An INA219 current/voltage sensor connected via I2C to a Raspberry Pi Zero W continuously measures panel output and battery bus metrics. The data is served through a responsive Flask dashboard with live charts and persisted to local storage for historical graphing. A Telegram bot proactively sends low-battery and high-consumption alerts, keeping the system supervised without any cloud dependency.

## Tech Stack

- **Python 3.11** — sensor polling, data persistence, alert logic
- **Flask 3** — web dashboard with live metric panels and historical graphs
- **INA219** — I2C bidirectional current/voltage/power sensor (26V / 3.2A)
- **I2C (smbus2)** — hardware communication to INA219
- **Raspberry Pi Zero W** — low-power edge node (runs from the solar system itself)
- **Telegram Bot API** — push notifications for alerts and daily summaries

## Key Features

- Continuous voltage, current, power, and state-of-charge (SoC) monitoring via INA219
- Web dashboard with live metrics refreshed every 5 seconds
- Historical graphs for voltage and current over 24 h / 7 day / 30 day windows
- Telegram alerts for low battery, over-current, and daily summary reports
- SQLite local storage — no external database required
- Systemd service for automatic startup and recovery on the Pi

## Architecture

```
Solar Panel / Battery Bank
         │
    ┌────┴─────┐
    │  INA219  │  (shunt + bus voltage)
    └────┬─────┘
         │ I2C (SDA/SCL)
         ▼
┌────────────────────────────────┐
│      Raspberry Pi Zero W       │
│                                │
│  ┌──────────────────────────┐  │
│  │   Polling Service        │  │
│  │   (smbus2 / INA219 lib)  │  │
│  └────────────┬─────────────┘  │
│               │ readings       │
│  ┌────────────▼─────────────┐  │
│  │      SQLite DB           │  │
│  │  (voltage, current, SoC) │  │
│  └────────────┬─────────────┘  │
│               │                │
│  ┌────────────▼─────────────┐  │
│  │    Flask Dashboard       │  │
│  │   (charts, live values)  │  │
│  └──────────────────────────┘  │
│  ┌──────────────────────────┐  │
│  │   Alert Engine           │──┼──▶ Telegram Bot
│  │   (threshold checks)     │  │
│  └──────────────────────────┘  │
└────────────────────────────────┘
```

## 📬 Contact

Built by [Giorgos Stavaras](https://geosta-engineer.github.io/gs-portfolio/)
