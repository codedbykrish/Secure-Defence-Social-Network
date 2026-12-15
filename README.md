# Secure Defence-Industry Social Network

A small Twitter-style social network **only for people who work in the defence industry**.
Its main focus is **access control**: making sure only the right people can get in, and
keeping a record of what they do once they are in.

> **Status:** in active development. See the build order below for progress.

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

## Build order

Each step is finished with automated tests before the next one starts.

- [ ] 0. Docker Compose skeleton, Django project, Postgres
- [ ] 1. Custom user model with roles and approval status
- [ ] 2. Approved email domains, editable by admins
- [ ] 3. Sign-up with domain check
- [ ] 4. Email verification
- [ ] 5. Admin approval, login and the access gate middleware
- [ ] 6. Two-factor login
- [ ] 7. Audit log
- [ ] 8. Posts and the sensitive-information banner
- [ ] 9. Follows and profile pages
- [ ] 10. Feed
- [ ] 11. Likes
- [ ] 12. Moderator post removal and role checks
- [ ] 13. Rate limiting
- [ ] 14. Security hardening
- [ ] 15. Demo data

## Running it

Instructions will be added once the Docker setup (step 0) is in place.
