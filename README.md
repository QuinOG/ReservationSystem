<div align="center">

# Reservation System

**Desktop appointment manager built with Python's standard library (`tkinter` and `sqlite3`) with business-hour validation and overlap detection.**

![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-4B5563?style=flat-square)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Dependencies](https://img.shields.io/badge/Third--Party_Deps-None-0F172A?style=flat-square)

[What it does](#what-it-does) · [Run locally](#run-locally) · [Configuration](#configuration) · [Project structure](#project-structure)

</div>

---

Reservation System is a local desktop scheduling tool that creates, lists, and cancels customer appointments stored in SQLite (`reservations.db`). It uses only the Python 3 standard library, so no package installation is required.

## What it does

- **Desktop booking form.** `reservationSystem.py` opens a `560x470` `tkinter` window for entering customer name, phone number, date (`2024` through `2100`), start time in 15-minute increments, and duration (`15` to `480` minutes, default `60`).
- **Validation rules.** `reservation_service.py` rejects empty customer names, non-positive durations, timestamps in the past, and bookings that start or end outside business hours.
- **Overlap prevention.** The service compares every new booking interval against all stored reservations and raises `OverlapError` when two time windows intersect.
- **SQLite persistence.** The service creates the `reservations` table (`id`, `customer_name`, `phone`, `start_at`, `duration_minutes`) on first run and lists upcoming bookings in chronological order.

## Run locally

### Prerequisites

- Python 3 with `tkinter` installed (bundled with standard Windows and macOS Python installers)

### Start the app

```bash
git clone https://github.com/QuinOG/ReservationSystem.git
cd ReservationSystem
python reservationSystem.py
```

## Configuration

Edit the constants at the top of `reservationSystem.py` to change GUI scheduling defaults:

| Constant | Default | Purpose |
| --- | --- | --- |
| `BUSINESS_OPEN_HOUR` | `9` | Earliest booking hour (`09:00`). |
| `BUSINESS_CLOSE_HOUR` | `17` | Closing hour (`17:00`). |
| `DEFAULT_DURATION_MINUTES` | `60` | Default appointment length in minutes. |

`ReservationService` in `reservation_service.py` accepts custom `db_path`, `open_hour`, and `close_hour` arguments if imported directly from another Python script.

## Project structure

```text
ReservationSystem/
├── reservationSystem.py    Tkinter GUI window and event handlers
├── reservation_service.py  Reservation dataclass, validation, overlap checks, and SQLite layer
└── reservations.db         Local SQLite database file
```
