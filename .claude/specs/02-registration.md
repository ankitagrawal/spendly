# Spec: Registration

## Overview
This step implements real user registration for Spendly. The `/register` route currently only renders `register.html` on GET; it does not accept form submissions or create users. This feature wires the existing registration form up to the database layer built in Step 1 (`database/db.py`), so new visitors can create an account with a name, email, and password, with the password stored as a secure hash and never in plain text.

## Depends on
Step 1 (database setup) — requires `get_db()`, `init_db()`, and the `users` table to already exist and work, which they do.

## Routes
- `GET /register` — render the registration form — public (already exists, unchanged)
- `POST /register` — create a new user from submitted form data — public

## Database changes
No database changes. The existing `users` table (`id`, `name`, `email`, `password_hash`, `created_at`) already supports registration as-is.

## Templates
- **Create:** none
- **Modify:** `templates/register.html` — display validation/error messages already supported via `{% if error %}`; no structural changes expected unless error messaging needs more detail

## Files to change
- `app.py` — update `/register` route to accept `POST`, validate input, insert the user, and redirect on success

## Files to create
None

## New dependencies
No new dependencies.

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only
- Passwords hashed with werkzeug (`generate_password_hash`)
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Validate required fields (name, email, password) server-side even though the form has `required` attributes
- Reject registration if the email already exists (catch the `UNIQUE` constraint or check first) and re-render `register.html` with an `error` message, preserving entered values where reasonable
- Enforce a minimum password length of 8 characters server-side (the placeholder text already advertises this)
- On success, redirect somewhere sensible (e.g. to `/login`) — do not leave the user on a POST response

## Definition of done
- [ ] Submitting the registration form with valid name/email/password creates a row in `users` with a hashed (not plaintext) password
- [ ] Submitting with an email that already exists shows an error on `register.html` and does not create a duplicate row
- [ ] Submitting with a missing field (name, email, or password) shows an error and does not create a row
- [ ] Submitting with a password shorter than 8 characters shows an error and does not create a row
- [ ] After successful registration, the browser is redirected (not left on a raw POST response)
- [ ] App starts and runs without errors after the change
