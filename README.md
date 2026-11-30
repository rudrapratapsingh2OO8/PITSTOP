# PITSTOP 🚗🔧

**Personal In-home Technician Service and Time-Optimised Platform**

PITSTOP is a Flask web app that lets car owners book in-home car servicing. Pick the services your car needs, choose a date, and the app shows only the time slots where a technician is actually free. It then assigns a technician automatically and saves the booking.

> Built as a first-year CS project to practise Python, Flask, and front-end fundamentals.

<!-- Add a screenshot or GIF here, e.g.: ![PITSTOP home page](screenshots/home.png) -->

---

## Features

- **Customer registration**: name, phone, car model and car number are saved, and returning customers (matched by phone number) are updated instead of duplicated.
- **7 in-home services**, each with a fixed price and duration (oil change, coolant top-up, brake inspection, battery check, air filter, tyre rotation, car wash).
- **Full package**: select everything and get a **15% discount**.
- **Live bill and slots**: the booking page updates the estimated bill, total time, and available start times as you tick services, with no page reload.
- **Automatic technician assignment**: the first free technician out of 5 is assigned, and double-booking is prevented.
- **Manage bookings**: view bookings by phone number or booking ID, modify a booking, or cancel it.
- **Validation on both sides**: the browser gives instant feedback, and the server re-checks everything before saving.
- **Polished UI**: animated landing page, responsive layout, custom SVG icons.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python 3, Flask (3.0+), Jinja2 templates |
| Frontend | HTML5, CSS3, vanilla JavaScript (`fetch` API) |
| Storage | JSON files (no database needed) |

## Project structure

```
pitstop_garage/
├── pitstop_server.py          # Flask app: all routes and business logic
├── pitstop_requirements.txt   # Dependencies (Flask>=3.0)
├── start_pitstop.bat          # Windows one-click launcher
├── pit_views/                 # HTML templates
│   ├── pit_frame.html         #   shared navbar + footer
│   ├── pit_icons.html         #   SVG icons, logo, car
│   ├── pit_home.html          #   landing page
│   ├── pit_reserve.html       #   booking page
│   └── pit_orders.html        #   "My bookings" page
├── pit_assets/
│   ├── css/pit_theme.css      # All styling
│   └── js/
│       ├── pit_motion.js      #   scroll and animation effects
│       └── pit_reserve.js     #   live bill and slots on booking page
└── pit_data/                  # Saved records (JSON)
    ├── pit_customers.json
    ├── pit_technicians.json
    └── pit_bookings.json
```

## Getting started

**Requirements:** Python 3.8+ and `pip`.

### Windows (easiest)
Double-click `start_pitstop.bat`. It creates a virtual environment the first time, installs Flask, and opens the app in your browser.

### Manual setup (any OS)

```bash
# 1. Go into the project folder
cd pitstop_garage

# 2. Create and activate a virtual environment
python -m venv pit_env
pit_env\Scripts\activate          # Windows
# source pit_env/bin/activate     # macOS / Linux

# 3. Install dependencies
pip install -r pitstop_requirements.txt

# 4. Run the app
python pitstop_server.py
```

Then open **http://127.0.0.1:5000** in your browser.

## How it works

1. **Select services**: `select_services()` returns the chosen services (or all of them for the full package). `calculate_bill()` adds up prices and applies the 15% package discount.
2. **Total duration**: the job length is the sum of the selected services' durations.
3. **Find free slots**: `free_slots()` checks every 30-minute start between 9:00 AM and 6:00 PM. A start time is offered only if the whole job fits before closing, is not in the past, and at least one technician is free.
4. **Check availability**: `check_availability()` compares time ranges and rejects a technician if an existing *confirmed* booking overlaps (`start < other_end and other_start < end`).
5. **Assign technician**: `assign_technician()` picks the first free technician.
6. **Save**: `create_booking()` stores the booking with an ID like `PS-A7K29` and status `Confirmed`. Cancelling sets the status to `Cancelled`, which frees the technician's time again.

### Routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | Landing page |
| GET / POST | `/book` | Create a booking, or modify one with `?edit_id=PS-XXXXX` |
| POST | `/api/slots` | JSON API returning the live bill, free slots, and technician roster |
| GET | `/bookings` | View bookings, optionally filtered with `?q=<phone or booking ID>` |
| POST | `/cancel/<booking_id>` | Cancel a booking |

### Services and pricing

| Service | Price | Duration |
|---|---|---|
| Engine oil change | ₹1,200 | 45 min |
| Coolant top-up | ₹400 | 20 min |
| Brake inspection | ₹600 | 30 min |
| Battery check | ₹300 | 20 min |
| Air filter replacement | ₹500 | 25 min |
| Tyre pressure and rotation | ₹700 | 40 min |
| Car wash | ₹500 | 40 min |

Full package (all 7): 15% off. Operating hours: 9:00 AM to 6:00 PM.

## Limitations and future improvements

- Data is stored in JSON files, so a database (SQLite or PostgreSQL) would be better for many users.
- No login or authentication yet; bookings are looked up by phone number.
- No payment integration, and no SMS or email confirmations.
- Technician working hours are fixed (9 to 6) for everyone.
- Planned ideas: an admin dashboard, ratings and reviews, and automated tests with `pytest`.

## Author

**Your Name**: [GitHub](https://github.com/your-username) · [LinkedIn](https://linkedin.com/in/your-profile)

## License

This project is for learning purposes. Add a license (e.g. MIT) if you plan to share or reuse it.
