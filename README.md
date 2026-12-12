# CareAnYHow !! — Netlify update

This package is based on the current public Netlify deployment, preserving its WOW visual effects and existing app sections.

## Changes in this update
- Reframed cure/diagnosis language as educational self-checks and habit guidance.
- Removed hard-coded sample success stories and placeholder vote totals.
- Made the feedback wall explicitly local to each browser; existing locally saved visitor notes are retained while old sample entries are removed.
- Added optional Formspree delivery while preserving immediate local saving. Replace `YOUR_FORM_ID` in `index.html` with your Formspree form ID to enable remote submissions; until then, feedback remains local with a graceful fallback.
- Added a mobile-only swipe hint, fading right edge, and sticky navy DAY column to the 30-day tracker.
- Kept the existing CareAnYHow !! / Powered by AnYHoww!! branding and did not add a Netlify badge.

## Publish

https://manisaineeli.github.io/CareAnYHow-/

Upload the extracted folder containing `index.html` through Netlify's manual deploy flow, or configure this folder as the publish directory in your Netlify site. This static app needs no build command.
