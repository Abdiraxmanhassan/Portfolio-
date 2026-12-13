# Hormuud University Attendance System

A Flask-based attendance management project with separate Admin and Teacher workflows.

## Source files included in the project package

- `app.py` — Flask application, authentication, attendance, reports and database logic
- `requirements.txt` — Python dependencies
- `render.yaml` and `Procfile` — deployment configuration
- `static/style.css` — application styling
- `static/hormuud-logo.svg` — university logo asset
- `templates/` — login, dashboard, students, teachers, attendance reports and settings pages
- `README_SOMALI.md` — Somali setup and deployment guide

## Security

No student database, PINs, passwords, TOTP secrets, or deployment environment secrets are included. Configure `SECRET_KEY`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `ADMIN_TOTP_SECRET`, and `DATABASE_URL` as private environment variables before deployment.

## Technologies

Python, Flask, SQLite/PostgreSQL, HTML, CSS.

## Live project

The deployed application is available at:
https://hormuud-attendance-cabdiraxman.affectionatedace8.chatgpt.site/

