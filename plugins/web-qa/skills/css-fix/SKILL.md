---
name: css-fix
description: Diagnose and fix CSS specificity conflicts, cascade order issues, and layout bugs. Use when the user reports a visual styling problem or asks to debug a CSS issue.
---

# CSS Fix

Diagnose and fix a CSS problem. Traces specificity conflicts, cascade order issues, and layout bugs.

## Usage
```
/css-fix <description of the problem>
```
Examples:
- `/css-fix chat input hidden behind bottom nav`
- `/css-fix header not sticky on pricing page`
- `/css-fix logo text not showing on mobile dashboard`

## Steps

1. **Parse the problem** from `$ARGUMENTS`. Identify:
   - Which element is affected (selector, id, class)
   - What CSS property is wrong (display, position, height, z-index, overflow, etc.)
   - Which page/view it appears on

2. **Map the project's stylesheets**. Before diving into specific fixes, establish the context:
   - Identify which files contain the relevant styles.
   - Note any global breakpoints defined in the media queries.
   - Identify where theme overrides live (e.g., dark mode classes).
   - Understand the z-index layering system if applicable.

3. **Find all rules** that target the affected element:
   - Search for the element's class/id.
   - Search for the property in question.
   - Note the line number and specificity of each rule found.

4. **Calculate specificity** for each conflicting rule:
   - ID selectors: (1,0,0)
   - Class/attribute/pseudo-class: (0,1,0)
   - Element/pseudo-element: (0,0,1)
   - `!important` overrides all
   - When specificity is equal, the LATER rule in the file wins

5. **Identify the conflict**. Common culprits in CSS architecture:
   - A broad global selector (for example `body > *:not(...)`) silently overriding `position: fixed/sticky` on direct body children.
   - An `overflow` shorthand overriding `overflow-x` in the same rule block.
   - Inline `<style>` blocks beating the linked stylesheet without `!important`.
   - A later general rule overriding a theme override inside a media query.
   - Parent padding offsetting a child's height calculation.

6. **Apply the fix** — prefer the minimal change, in this order:
   - Reorder rules if cascade order is the issue.
   - Scope or narrow the rule that wins by mistake, or raise the specificity of the right one.
   - Add the element to a `:not()` exclusion list if a broad global rule is interfering.
   - Use `position: fixed` with explicit `top`/`bottom` values to escape container constraints.
   - Use `!important` only as a last resort, and say why it was needed.

7. **Verify** using browser DevTools, Playwright, or preview tools (if available in the session) to check computed styles on the affected element and confirm they are now correct.

8. Report what was wrong and what was changed, with line numbers.
