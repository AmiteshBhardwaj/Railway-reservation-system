# Railway Reservation Management System (1BCS303)

A Railway Reservation Management System built with **MySQL**, **Python (Flask)**, and **HTML/CSS/JavaScript** for the Database Management Systems (`1BCS303`) course project.

---

## Project Structure

```text
Railway-reservation-system/
├── app.py                   # Flask REST API & web server (explicit parameterized MySQL queries)
├── db.py                    # MySQL connection helper & friendly error translator
├── init_db.py               # One-command database + seed data initializer
├── requirements.txt         # Python dependencies
├── .env.example             # Sample MySQL connection settings
├── sql/
│   ├── 01_schema.sql        # 3NF 7-table schema, PK/FK/UNIQUE/CHECK constraints & indexes
│   ├── 02_seed_data.sql     # Sample stations, trains, classes, upcoming schedules & bookings
│   └── 03_queries.sql       # Analytical & reporting SQL queries (JOINs, GROUP BY, subqueries, EXPLAIN, transactions)
├── templates/
│   └── index.html           # Web portal (Book, PNR/Cancel, CRUD, ER Diagram, SQL Reports)
├── static/
│   ├── css/style.css
│   └── js/app.js
├── docs/
│   ├── PROJECT_REPORT.md    # Project report (Requirements, ER, Normalization, Queries, App)
│   ├── ER_DIAGRAM.md        # Mermaid ER diagram + entity/cardinality specification
│   └── er_diagram.html      # Printable standalone ER diagram (open in browser -> Print/PDF)
└── tests/
    └── test_app.py          # Automated Flask API & SQL static validation tests
```

---

## Quick Setup Guide (On Any Laptop with MySQL / XAMPP)

### Step 1: Start MySQL
- **If using XAMPP (Windows/Mac):** Open XAMPP Control Panel and click **Start** on **MySQL** (default user: `root`, empty password).
- **If using MySQL Server / Workbench:** Ensure the MySQL service is running and note your `root` password.

### Step 2: Configure Environment
Copy `.env.example` to `.env` and edit `DB_PASSWORD` if your MySQL `root` user has a password:

```bash
cp .env.example .env
```
*(On Windows PowerShell: `copy .env.example .env`)*

### Step 3: Install Python Packages
```bash
pip install -r requirements.txt
```

### Step 4: Initialize Database & Sample Data
Run this single command (no manual SQL import needed, though you can also run `sql/01_schema.sql` and `sql/02_seed_data.sql` in MySQL Workbench if you prefer):
```bash
python init_db.py
```

### Step 5: Start the Web Application
```bash
python app.py
```
Open **`http://127.0.0.1:5000`** in your browser.

---

## Running Automated Tests
```bash
pytest -v
```
