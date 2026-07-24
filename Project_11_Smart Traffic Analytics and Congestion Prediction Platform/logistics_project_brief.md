# Logistics & Delivery Analytics Platform

## What this project actually is

A backend system simulating a delivery company's operations — orders, drivers, vehicles, customers — enriched with real external data (weather, fuel prices, public holidays) to answer analytical questions like "does rain slow down deliveries" or "are fuel costs eating into delivery efficiency during holiday periods."

This is a Data Engineering-flavored project: multi-source ETL, relational modeling, scheduled ingestion, SQL analytics, and an API layer — not just another CRUD app.

---

## Why this project, not something else

- Demonstrates real DE skills: multi-source ingestion, ETL, scheduling, relational design — not just "connect frontend to backend"
- Ties to your own career interest — logistics/delivery is a genuinely active hiring sector, especially Middle East
- Avoids the trap of expensive/rate-limited live traffic APIs by using real free data (weather, fuel, holidays) plus deliberately simulated data (orders, GPS) — same approach real DE teams use when a production data source isn't available yet: build around interfaces, swap in real feeds later.

---

## Data sources — confirmed real and free

| Source | What it provides | Notes |
|---|---|---|
| OpenWeatherMap | Temperature, rainfall, humidity, wind speed | You already have a key from the weather pipeline project |
| data.gov.my (fuelprice dataset) | Weekly RON95, RON97, diesel prices | Official Malaysian government data, free, no key needed |
| Malaysia public holiday API | National holiday calendar | Free JSON, no signup |

**Simulated (deliberately, not a shortcut):**
- Delivery orders, customers, drivers, vehicles, GPS/route data — no free legitimate live feed exists for students, so this is generated synthetically. Built so a real feed could swap in later without changing the architecture.

---

## Finalized schema (from your ERD)

**Entities:**
- `customers` — customer_id (PK), name, phone, address, city, created_at
- `drivers` — driver_id (PK), name, phone, license_number, status, created_at
- `vehicles` — vehicle_id (PK), plate_number, type, capacity_kg, fuel_type
- `locations` — location_id (PK), name, city, lat, lon
- `orders` — order_id (PK), order_weight_kg, scheduled_delivery_time, created_at, actual_delivery_time, current_status, pickup_location_id (FK), dropoff_location_id (FK), assigned_driver (FK), assigned_vehicle (FK), customer_id (FK)
- `order_status_history` — status, changed_at, notes, order_id (FK) — one order has many history rows
- `weather_readings` — weather_reading_id (PK), temperature, rainfall, humidity, wind_speed, recorded_at, location_id (FK)
- `holidays` — holiday_id (PK), date, holiday_name, is_public_holiday — **no FK to orders**, joined by date at query time
- `fuel_prices` — fuel_id (PK), fuel_type, price, effective_date — **no FK to orders**, joined by date at query time

**Key relationships:**
- One location → many orders (as pickup), separately one location → many orders (as dropoff) — two distinct relationships, same table
- One location → many weather readings
- One order → many status history rows (audit trail, not a single status column)
- One customer/driver/vehicle → many orders

---

## Tech stack

| Layer | Choice |
|---|---|
| Database | PostgreSQL |
| API framework | FastAPI |
| ORM | SQLAlchemy |
| Validation | Pydantic |
| Ingestion | Python + `requests` |
| Scheduling (MVP) | cron / Windows Task Scheduler |
| Scheduling (stretch) | Apache Airflow |
| Containerization | Docker |
| ML (stretch, optional, cut first if time runs short) | Random Forest / XGBoost for congestion or delay prediction |

---

## Realistic roadmap (8-10 weeks, not the original optimistic 6)

**Week 1 — Database foundation**
- Convert the finalized ERD into `CREATE TABLE` statements yourself
- Seed reference data: a handful of locations, sample customers/drivers/vehicles
- Get schema running clean end to end (test every FK actually resolves)

**Week 2 — Simulated data generator**
- Write a Python script generating realistic fake orders (weighted toward business hours, realistic weight/distance ranges, believable status progression)
- Populate `order_status_history` properly — each order should move through multiple believable status changes, not just end in "delivered" instantly

**Week 3 — Real data ingestion #1: Weather**
- Adapt your existing weather ingestion script to this schema
- Confirm it runs cleanly against real `locations` rows

**Week 4 — Real data ingestion #2 & #3: Fuel prices + holidays**
- Two more small ingestion scripts, both simpler than weather (less frequent updates)
- Confirm both integrate against real `locations`/dates without conflicts

**Week 5 — Scheduling**
- Get all three ingestion scripts running on a schedule (cron or Task Scheduler is fine — don't feel obligated to reach for Airflow yet)
- Add basic logging so failures are visible, not silent

**Week 6 — SQL analytics**
- Write the actual interesting queries: does rain correlate with delivery delay, which routes are slowest, does fuel price fluctuation track with order volume, delivery performance around public holidays
- This is where the project stops being "just a database" and starts answering real questions

**Week 7-8 — FastAPI layer**
- Endpoints exposing orders, drivers, vehicles, locations
- Analytical endpoints built on top of your Week 6 queries (not just raw table dumps)
- Filtering, pagination, proper error handling — same patterns as SENTINEL/weather API

**Week 9 — Docker + polish**
- Containerize the API
- Clean README, architecture diagram, documented setup steps

**Week 10 — Stretch goals (only if time allows)**
- Airflow instead of cron
- Basic ML prediction endpoint (delay prediction, congestion-style classification)
- Skip both without guilt if the core system isn't fully solid yet — a complete 8-week version beats an unfinished 10-week one

---

## Ground rules going forward

- Build things yourself first, get stuck, then ask — same pattern as the ERD process. It worked; stick with it.
- Don't start Week N+1 without a working Week N deliverable.
- ML and Airflow are optional stretch goals, not core requirements — cut them first if the schedule gets tight, not the core pipeline.
- Rotate any API keys/passwords before this ever gets pushed to a public repo — same reminder as every past project.
