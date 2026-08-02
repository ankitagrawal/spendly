# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly — a guided, step-by-step learning project for building a full expense tracker (auth: register/login/logout/profile, plus expense CRUD) on Flask + SQLite. Many pieces are intentionally left as placeholders for the student to implement step by step — don't assume unimplemented routes/functions are bugs.

## Commands

```bash
# Activate the venv (Python 3.12) before running anything
source venv/bin/activate

# Install/update dependencies
venv/bin/python3.12 -m pip install -r requirements.txt

# Run the app (serves at http://127.0.0.1:5001, debug mode on)
venv/bin/python3.12 app.py

# Run tests
venv/bin/python3.12 -m pytest
```

There is no build/lint step — this is a plain Flask + Jinja2 + vanilla JS project.

## Architecture

- `app.py` — monolithic Flask entry point; all routes are defined directly here (no blueprints). Includes real routes (`/`, `/register`, `/login`, `/terms`, `/privacy`) and explicit placeholder routes for `/logout`, `/profile`, and expense add/edit/delete, each returning a plain string like `"Add expense — coming in Step 7"` until implemented.
- `database/db.py` — intended to hold `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (creates tables with `CREATE TABLE IF NOT EXISTS`), and `seed_db()` (sample dev data). Currently unimplemented — only descriptive comments exist.
- `templates/` — Jinja2 templates. `base.html` is the shared layout (navbar, footer, font/CSS/JS includes) that other templates extend via `{% block content %}` etc.
- `static/css/style.css` and `static/js/main.js` — plain CSS and vanilla JS, no frontend framework or bundler.
- SQLite database file (`expense_tracker.db`, gitignored) is planned but not yet created/used.

## Conventions

- No blueprints — keep new routes in `app.py` unless/until the project explicitly moves to a modular structure.
- Templates extend `base.html`; follow its existing block structure (`title`, `head`, `content`, `scripts`).
- When implementing a placeholder route (e.g. expense CRUD, logout, profile), replace the `"... — coming in Step N"` string return with the real implementation rather than leaving both in place.
