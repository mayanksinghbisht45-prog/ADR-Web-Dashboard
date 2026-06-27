---
name: FastAPI root_path routing bug
description: Setting root_path in FastAPI strips the prefix before route matching, breaking all routes.
---
Do NOT set `root_path="/adr"` in the FastAPI constructor when routes already use explicit `/adr/` prefix in their handlers. Use `docs_url="/adr/docs"`, `redoc_url="/adr/redoc"`, `openapi_url="/adr/openapi.json"` instead. The `root_path` causes the proxy to strip the prefix before FastAPI sees it, so `/adr/reports/` becomes `/reports/` and matches, but the auto-generated OpenAPI schema breaks.

**Why:** Nginx/proxy passes the full path to uvicorn; root_path is for cases where the proxy rewrites the path before forwarding.
