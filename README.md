# Secure Defence-Industry Social Network

A small Twitter-style social network **only for people who work in the defence industry**.
Its main focus is **access control**: making sure only the right people can get in, and
keeping a record of what they do once they are in.

## Features

**Access control (the core of the project)**

Getting an account takes four checks, and each one stops a different threat:

| Check | What it stops |
|---|---|
| 1. Sign-up only with an approved company email domain (e.g. `leonardo.com`), from a list admins can edit | Members of the public |
| 2. Email verification link | Someone typing another person's work email |
| 3. Manual admin approval | People with a valid email who still shouldn't have access |
| 4. Mandatory two-factor login (TOTP authenticator app) | Stolen or reused passwords |

All four are enforced on every request by one central middleware, so suspending a user or
removing their company's domain takes effect immediately.

**Social features:** posts (280 characters), follows, a feed of followed users, likes.

**Roles:** user, moderator (can remove any post), admin (approves users, manages domains,
reads the audit log).

**Security:**
- Audit log of logins, failed logins, posts, deletions and approvals, read-only for admins
- Rate limiting on login, 2FA, sign-up and posting
- Input validation through Django forms; Argon2 password hashing
- CSRF protection, strict Content-Security-Policy, secure session cookies
- No JavaScript, which keeps the attack surface small
- A permanent "Do not post sensitive information" banner

## Tech stack

Python 3.12 · Django 5.2 LTS · PostgreSQL 16 · Redis · Docker Compose on Linux ·
Django templates · django-otp (2FA) · django-ratelimit · Django's test runner

## Architecture

```
Browser (HTML forms only)
   │
   ▼
web: gunicorn + Django ──► db: PostgreSQL   (users, posts, audit log)
   │                  ──► redis             (rate-limit counters)
   └─ sends email ──────► mailpit           (catches emails in development)
```

## Project structure

| App | Responsibility |
|---|---|
| `accounts` | Custom user model, approved domains, sign-up, email verification, login, 2FA, access gate middleware |
| `posts` | Posts, follows, likes, feed and profile pages |
| `audit` | Append-only audit log and the `log_event()` helper |

## Testing

Every feature is covered by automated tests for both normal use and misuse, for example:
signing up with an unapproved or look-alike domain, reusing or tampering with a verification
link, logging in before approval, skipping the 2FA step, and deleting another user's post.

## Running it

Requires Docker.

```bash
cp .env.example .env
docker compose up --build
```

- App: http://localhost:8000
- Caught emails (Mailpit): http://localhost:8025

Run the tests:

```bash
docker compose exec web python manage.py test
```
