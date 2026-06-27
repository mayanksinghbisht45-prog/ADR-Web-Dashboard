---
name: PostgreSQL dialect handling
description: The ADR app connects to PostgreSQL (via DATABASE_URL env var), not SQLite, even in dev.
---
The DATABASE_URL env var points to a Replit-managed PostgreSQL instance. SQLite's `strftime('%Y-%m', col)` is not available — use SQLAlchemy's `extract('year', col)` and `extract('month', col)` which work on both SQLite and PostgreSQL. For raw SQL queries in analytics routes, use the ORM approach with `extract()` + `func.sum(case(...))` instead of raw SQL with database-specific functions.

**Why:** When running the seed/update scripts from the shell, they connect via SQLAlchemy to the same DATABASE_URL, which may be Postgres. Assuming SQLite leads to `UndefinedFunction: strftime` errors at runtime.

**How to apply:** Any time-based grouping or filtering should use `extract("year", col)`, `extract("month", col)`, and Python's `timedelta` for cutoff calculations.
