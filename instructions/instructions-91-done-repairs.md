# Finished tasks: repairs

> **Scope:** what was repaired in `idrm-dashboard` before it was parked.  
> **Owner of:** the record of these finished tasks.  
> **See also:** [index of finished tasks](instructions-90-done-index.md) · [open tasks](instructions-10-tasks-index.md)

> **History.** Written as things stood on the day; file and line numbers may have moved. XD-nn: `idrm-mvp/docs/review/05-cross-folder-discrepancies.md`.

### TG-50 Make `idrm-dashboard` import

The classes live in `app/models/risk.py`, but the code imports `app.models.finding`, which does not exist. Rename the file or change the imports.

- **Read:** `app/models/__init__.py`
- **Done when:** `python -c "import app.models"` succeeds.
- **Evidence:** XD-40

### TG-51 Make `idrm-dashboard` start

`build_cache()` reads `current_app` before there is one. Pass the app in, or wrap the call in `with app.app_context():`.

- **Read:** `app/__init__.py:20-40` · `app/extensions.py:75-125`
- **Done when:** `create_app("testing")` returns.
- **Evidence:** XD-41

### TG-53 Stop three commands from destroying or blocking the database

`make test-pg` points at the development database and then drops every table. The first Docker start also runs `99_reset.sql`, which drops what was just loaded. `db-create` signs in as a role that Docker does not create. **Until this is fixed, do not run `make test-pg`.**

- **Read:** `Makefile:28-45` · `Makefile:98-110` · `Makefile:195-202` · `docker-compose.yml` · `sql/99_reset.sql`
- **Done when:** Tests refuse any database not named `*_test`; a fresh Docker start keeps its tables; `make setup` finishes.
- **Evidence:** XD-43 XD-44

### DB-1 Add the vision posters

Done 2026-12-28: 44 pictures in `posters/`, with a page that says which product they show.

## Log: what was run

- 2026-12-23 — TG-53 done, with TG-50 and 51, which `make setup` needed to finish. Run on a throwaway PostgreSQL: the old `test-pg` took a loaded database from 14 tables to 0, the new one refuses any name not ending in `_test`; a fresh Docker start keeps 14 tables; `make setup` finishes (package install skipped).
