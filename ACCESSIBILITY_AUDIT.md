# Accessibility review — 2026-11-28

## Source inspection evidence

The HTML includes a main content region, section headings, labelled form controls, fieldset/legend grouping for household considerations, skip navigation, live status regions for asynchronous updates, and accessible names for the scenario graphic. Decorative symbols are hidden from assistive technology in inspected markup. CSS includes responsive layout and reduced-motion handling (see `public/css/styles.css`).

## Not verified

No automated axe/Lighthouse accessibility scan, screen-reader session, browser keyboard-only walkthrough, zoom/reflow test, or manual contrast measurement was executed in this environment. The project must not be described as fully WCAG 2.2 AA compliant based on source inspection alone.

## Release follow-up

Run axe-core or equivalent against the running app, manually test all controls with keyboard only, verify visible focus and focus order, inspect chart text alternatives and dynamic announcements with a screen reader, and measure contrast for every text/state combination at 200% zoom and mobile viewport sizes.
