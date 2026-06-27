---
name: FastAPI root_path + explicit route prefix gotcha
description: root_path in FastAPI strips the prefix from incoming requests before route matching, causing 404 when routes are also defined with that prefix.
---

When FastAPI is mounted behind a reverse proxy with a path prefix (e.g. `/adr`), there are two valid patterns:

1. **root_path only** — set `root_path="/adr"` in FastAPI constructor, define routes WITHOUT the prefix (e.g. `@app.get("/healthz")`). FastAPI strips the prefix automatically.
2. **Explicit prefix only** — do NOT set `root_path`, define routes WITH the prefix (e.g. `@app.get("/adr/healthz")`).

**Why:** `root_path` causes ASGI to strip the prefix from the incoming `PATH_INFO` before route matching. If you also hardcode the prefix in the route paths, the stripped path won't match the route — resulting in 404s.

**How to apply:** In this project, we chose "explicit prefix only" (option 2). Set `docs_url="/adr/docs"`, `redoc_url="/adr/redoc"`, `openapi_url="/adr/openapi.json"` in the FastAPI constructor but do NOT set `root_path`. All routes use the `/adr/` prefix explicitly (router prefix `/adr/reports`, standalone routes `/adr/healthz`, etc.).
