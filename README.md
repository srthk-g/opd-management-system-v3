# OPD Management System — Version 3

A Flask and SQLite hospital management system prototype with OPD appointments, patient records, doctor dashboards, bed bookings and inventory management.

## Features
- Patient registration and login
- Doctor login and appointment dashboard
- Appointment booking
- Doctor availability management
- Patient visit records
- Bed booking and availability
- Inventory and inventory-manager workflows

## Technology Stack
- Python and Flask
- SQLite
- HTML, CSS, JavaScript and Jinja templates
- Werkzeug password hashing with legacy hash migration

## Demo Login

The `init_db.py` seed script creates the following local demonstration accounts.

**Doctor accounts**

| Login ID | Doctor | Password |
|---|---|---|
| DOC001 | Dr. Anjali Sharma | `Doctor@123` |
| DOC002 | Dr. Ramesh Patel | `Doctor@123` |
| DOC003 | Dr. Priya Rao | `Doctor@123` |
| DOC004 | Dr. Imran Khan | `Doctor@123` |
| DOC005 | Dr. Sunita Mehta | `Doctor@123` |

**Patient accounts**

- Login ID: a seeded patient's phone number from the sample database.
- Password: `Patient@123`.
- Sample patient phone numbers are stored in `init_db.py`; use only the fictional/test records created in a fresh local database.

**Inventory manager accounts**

| Login ID | Password |
|---|---|
| admin | `Admin@123` |
| inventory1 | `Admin@123` |

There is no separate seeded administrator account in this version.

**Demo-only warning:** These are weak, public sample credentials. Use only with local demo data. Change or remove them before deployment. The `init_db.py` script deletes and recreates `hospital.db`; running it erases existing records. Never run it against a database you need to preserve.

## Run Locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python init_db.py
python app.py
```

Open `http://127.0.0.1:5000`.

## Environment Variables
- `SECRET_KEY`: Set a long random value; required in production.
- `DOCTOR_REGISTRATION_CODE`: Private registration code for new doctor accounts.

## Security Notes
This is an educational hospital-management prototype. Do not use real patient information or expose seeded demo accounts publicly.
