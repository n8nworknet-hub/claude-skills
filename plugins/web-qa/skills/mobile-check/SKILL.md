---
name: mobile-check
description: Audit a web project's UI at mobile viewports to find layout bugs, cut-off elements, overflow issues, and z-index conflicts. Use when the user wants to check for responsive design errors or mobile usability issues.
---

# Mobile Check

Audit the project's UI at mobile viewports. Find layout bugs, cut-off elements, overflow issues, and z-index conflicts across all key pages.

## Steps

1. Identify the key pages or routes of the project (for example the home page, sign-in, and the main app screen). If unsure, ask the user for the main entry points or route structure.

2. Check these viewports in order:
   - **375px** (iPhone SE / small Android)
   - **390px** (iPhone 14)
   - **768px** (tablet)

3. For each viewport, use the available browser tooling in the session (such as Playwright, Chrome DevTools, or preview tools) to resize the window and take screenshots for each identified page/route.

4. For each screenshot, inspect for these specific issues:
   - Elements hidden behind fixed headers or bottom bars
   - Inputs that are hard to reach or not visible
   - Text overflowing containers
   - Tap targets smaller than 44×44 px
   - Unexpected horizontal scroll
   - On iOS, inputs with font-size under 16px trigger auto-zoom

5. For any issue found, use the session's browser tooling (e.g., DevTools Inspector) to read computed styles and identify the root cause (wrong height calculation, a rule losing on specificity, z-index conflict, `overflow: hidden` cutting content, etc.).

6. Report findings as a table:

| Page | Viewport | Element | Issue | Root Cause |
|------|----------|---------|-------|------------|
| ...  | ...      | ...     | ...   | ...        |

7. Ask the user: "Fix all issues automatically?" — if yes, apply CSS fixes directly to the relevant stylesheet(s).
