---
name: ui-visual-verification
description: Test a user-interface change in a real browser and collect screenshots, browser errors, and logs. Use for interface fixes, navigation, phone and desktop layouts, themes, signed-in states, page refreshes, or full user flows.
---

# Verify UI changes visually

1. Read the repository's run and test instructions. Confirm the target URL, environment, viewport
   matrix, user roles, and safe test data.
2. Start from a known state. Do not seed production or shared environments unless the user explicitly
   authorizes it.
3. Exercise the changed flow through the real browser. Include the relevant signed-in, signed-out,
   empty, error, loading, disabled, and success states.
4. Use hard refresh and direct navigation where persistence, routing, hydration, or authentication
   could differ from client-side navigation.
5. Inspect console errors, failed network requests, accessibility signals, and relevant server logs.
6. Capture screenshots before and after meaningful actions at representative narrow and wide
   viewports. For theme changes, capture every supported theme.
7. Check clipping, overflow, hierarchy, spacing, contrast, focus, keyboard access, motion, and
   content accuracy. A passing unit test does not prove these properties.
8. For motion or scrolling changes, reload at a saved reading position, scroll rapidly, and return
   through browser history. Watch complete animation cycles, resize, change theme, and test reduced
   motion. Check that hidden or offscreen effects pause and resume without jumping. A still image
   cannot establish frame timing or scroll stability.
9. If implementation is in scope, fix confirmed defects and rerun the entire affected flow. Replace
   stale screenshots with final evidence.

Report the flow and where you ran it, the states you saw, the screenshots, the errors found in the
console or logs, the fixes made, and what you did not check.
