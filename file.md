# Spendly — Conversation Summary

## Setup Steps
1. Created a Python virtual environment: `python3.12 -m venv venv`
2. Installed dependencies into the venv (using `venv/bin/python3.12 -m pip install -r requirements.txt` to ensure they land in the venv rather than user site-packages):
   - flask 3.1.3
   - werkzeug 3.1.6
   - pytest 8.3.5
   - pytest-flask 1.3.0
   - plus transitive dependencies: blinker, click, itsdangerous, jinja2, markupsafe, packaging, pluggy, iniconfig
3. Ran the app: `venv/bin/python3.12 app.py` — serves at `http://127.0.0.1:5001` (debug mode on)
4. Initialized git repo (`git init`, default branch `master`)
5. Added `README.md` with `# spendly` heading, committed as first commit
6. Staged and committed the rest of the project (`.gitignore`, `app.py`, `database/`, `static/`, `templates/`)
7. Added remote `origin` → `https://github.com/ankitagrawal/spendly.git`
8. Pushed both commits to `origin/master`

## Project Structure
```
expense-tracker/
├── app.py                  # Flask app entry point — all routes defined here
├── requirements.txt        # Pinned dependencies
├── README.md
├── .gitignore
│
├── database/
│   ├── __init__.py         # Makes `database` a Python package
│   └── db.py                # Placeholder for SQLite connection/init/seed logic (not yet implemented)
│
├── templates/               # Jinja2 HTML templates
│   ├── base.html             # Shared layout
│   ├── landing.html
│   ├── login.html
│   └── register.html
│
├── static/
│   ├── css/style.css
│   └── js/main.js
│
└── venv/                    # Python 3.12 virtual environment (gitignored)
```

Notes:
- `app.py` is monolithic — routes defined directly, no blueprints yet.
- Placeholder routes exist for logout, profile, and expense add/edit/delete (marked "coming in Step N").
- `database/db.py` is currently just comments describing planned `get_db()`, `init_db()`, `seed_db()` functions — not yet implemented.

## Tech Stack
- **Backend:** Python 3.12, Flask 3.1.3, Werkzeug 3.1.6
- **Database:** SQLite (planned, not yet implemented)
- **Frontend:** Jinja2 templates, plain CSS, vanilla JS — no framework
- **Testing:** pytest 8.3.5, pytest-flask 1.3.0
- **Environment:** venv-based virtualenv, pinned via `requirements.txt`

This appears to be a guided, step-by-step learning project for building a full expense tracker (auth: register/login/logout/profile, plus expense CRUD) on Flask + SQLite.
