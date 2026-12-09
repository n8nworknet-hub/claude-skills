---
name: dark-theme-audit
description: Finds light-colour leaks (white or light backgrounds, dark text, light borders) inside a dark theme across CSS, HTML and JavaScript, and proposes fixes with the project's own dark tokens. Use when the user asks to audit dark mode or reports white flashes or light panels in a dark UI.
---

# Dark Theme Audit

Scan the project for "light color leaks" — white or light backgrounds/colors appearing inside the dark theme context where they shouldn't.

## Steps

1. **Identify the Dark Theme Mechanism**:
   Determine how the project activates the dark theme. Look for:
   - A class such as `.dark` or `[data-theme="dark"]` on `html` or `body`.
   - A media query `@media (prefers-color-scheme: dark)`.
   
   Read the CSS variables or color tokens defined within this dark context to understand what constitutes a "dark" background/text/border.

2. **Scan Stylesheets for Light Colors**:
   Search all CSS/SCSS files for patterns that indicate light colors, which are potential leaks if they apply globally or without proper scoping:
   - `background: #fff` / `background: white` / `background: #ffffff`
   - `background: #f8fafc` / `background: #f9fafb` / `background: #f1f5f9` (slate grays)
   - `color: #111` / `color: #000` / `color: black`
   - `background: var(--color-white)` / `background: var(--color-surface)` (if these resolve to light colors in dark mode)
   - `border-color: #e2e8f0` / `border-color: #e5e7eb`

3. **Check for Dark Context Protection**:
   For each match, check if it is wrapped in or preceded by a dark-context selector:
   - `.dark .xxx { ... }` or `[data-theme="dark"] .xxx { ... }` ← Safe
   - `@media (prefers-color-scheme: dark) { ... }` ← Safe
   - Inside a block that already has a dark override later in the file ← Check carefully
   
   Flag as a **leak** if the rule applies globally (no dark parent selector) AND no override exists later in the file.

4. **Scan HTML Files for Inline Styles**:
   Check HTML templates for inline `style="background: #fff"` or similar on elements that should be dark:
   - Look for cards, panels, inputs, and containers inside the dark theme scope.

5. **Scan JavaScript Files for Dynamic Styles**:
   Check JS files for dynamically set light styles:
   - `element.style.background = '#fff'`
   - `element.style.cssText = '...background:#fff...'`
   - Check common offenders like popups, modals, or tooltips.

6. **Report Findings**:
   Output a list in the following format:

   ```
   LEAK: styles.css:214 — .card { background: #f9fafb } — no dark override found
   LEAK: settings.html:57 — inline style="background: white" on .panel
   LEAK: menu.js:88 — tooltip.style.cssText contains 'background:#fff'
   OK:   styles.css:902 — [data-theme="dark"] .card { background: var(--surface-dark) }
   ```

7. **Propose Fixes**:
   For each leak, propose a fix that reuses the project's own dark tokens identified in Step 1:
   - Add `[data-theme="dark"] .xxx { background: var(--dark-bg) !important }`
   - Or scope the original rule with the dark parent selector.
   - Or change inline JS to use dark color variables.

8. **Ask**: "Fix all leaks automatically?" — if yes, apply the fixes using the project's dark tokens.
