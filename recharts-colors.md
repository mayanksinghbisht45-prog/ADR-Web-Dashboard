---
name: Recharts SVG color handling
description: CSS variables don't resolve inside SVG elements used by Recharts.
---
Recharts renders charts as SVG. SVG `fill` and `stroke` attributes do not resolve CSS custom properties like `hsl(var(--primary))`. Always use hardcoded hex colors (e.g., `#2563eb`) in Recharts `fill`, `stroke`, `Cell fill`, and `Legend` colors.

**Why:** The browser resolves CSS vars in stylesheets, but SVG attribute values are not CSS properties — they don't trigger CSS var resolution.

**How to apply:** Define a `const C = { blue: "#2563eb", teal: "#0d9488", ... }` object at the top of any chart-heavy component and reference it everywhere.
