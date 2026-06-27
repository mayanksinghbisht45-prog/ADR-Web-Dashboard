---
name: Orval baseUrl must match Python API path prefix
description: The baseUrl in orval.config.ts controls the prefix prepended to all generated API call URLs; it must match the proxy path for the target service.
---

In `lib/api-spec/orval.config.ts`, the `output.baseUrl` field is hardcoded to a string (e.g. `"/adr"`). This value is baked into every generated URL in `lib/api-client-react/src/generated/api.ts`.

**Why:** The default value is `"/api"` which routes to the Node.js api-server. The Python ADR API lives at `/adr` in the proxy, so the baseUrl must be changed to `"/adr"` and codegen must be re-run (`pnpm --filter @workspace/api-spec run codegen`) for the client to call the right service.

**How to apply:** Whenever the Python API's proxy path prefix changes, update `baseUrl` in orval.config.ts and re-run codegen.
