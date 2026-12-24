# MediFlow Queue System

Project-Based Learning (PBL) web application exploring priority-based hospital queue management to replace manual paper tokens and strict first-come-first-serve waiting lines.

> **Attribution note:** This is an academic PBL prototype. Code across `app.py`, `routes/`, `services/`, and `models/` includes team work and assisted prototyping. All requirements documentation lives in [docs/srs.md](docs/srs.md).

## Problem and Goal

Manual hospital token registers make it difficult to account for clinical urgency, balance doctor load, and keep patients informed of expected wait times. MediFlow models a browser-based workflow with separate views for patients, doctors, admins, and hospital management.

## Key Artifacts

- [Software Requirements Specification (SRS)](docs/srs.md) — Purpose, scope, stakeholder context, functional requirements, and technical setup reference.

## Repository Structure

```text
mediflow-queue-system/
├── docs/          Software Requirements Specification (srs.md)
├── models/        SQLAlchemy data models
├── routes/        HTTP route handlers by role
├── services/      Queue, priority, scheduling, and analytics logic
├── sockets/       Real-time event handlers
├── static/        CSS and client-side JS assets
├── templates/     Role-based HTML templates
├── utils/         Helpers and decorators
├── app.py         Flask application factory / entry point
├── config.py      Environment-based configuration (dev defaults flagged below)
└── seed.py        Synthetic demo data generator
```

## Security & Configuration Note

`config.py` includes hardcoded development fallback strings for `SECRET_KEY` and `JWT_SECRET_KEY` so the prototype starts locally without extra setup. If deployed beyond local testing, set strong environment variables (`SECRET_KEY`, `JWT_SECRET_KEY`, `DATABASE_URL`) and enable secure/CSRF cookie settings under `ProductionConfig`.

## Local Setup (Reference)

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The local SQLite database (`mediflow.db`) is excluded via `.gitignore` and generated at runtime.
