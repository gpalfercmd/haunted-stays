# Haunted Stays: Kiroween 2026, Costume Contest

## Context
Goal: submit a new spooky rental app to https://kiroween.devpost.com/.
Deadline: **Fri Dec 4, 2026, 2:00 PM PT** (no extensions). Today: Sat Nov 28.
Project folder is empty. Node 26, git and gh are installed; Kiro is not.

The project must be built **using Kiro** ("insufficient use" disqualifies) and judges verify each
entrant's role. So Kiro writes the specs and code; Claude Code only advises and reviews.
Disclose that help in the write-up.

## Check first (blockers)
- Eligibility: not open to residents of Quebec, Argentina, Brazil, Italy, Philippines, UAE or
  sanctioned countries, among others. Confirm your country on the rules page.
- Register on Devpost, install Kiro, sign in.
- Request the 4,000 credits (Resources tab) before **Dec 1, 12:00 PM PT**; review takes ~48 h,
  so do it today.

## Product (smallest complete version)
- Original name and brand; never the Airbnb name, logo or look.
- Browse ~12 fictional haunted houses (seeded JSON data), filter by fright level and price.
- House page: interactive floor plan with ghost sightings per room; fright meter replaces stars.
- Mock booking with date picker and price breakdown, saved in localStorage.
- Out: accounts, payments, backend, hosting a listing.
- Stack: Vite + React + TypeScript, static deploy on Vercel.
- Impact is the weak criterion for a fictional app. In the first spec, name the audience
  (for example haunted-attraction fans or venues) and make accessibility a stated feature.

## Kiro usage to show (kept in `/.kiro`, never gitignored)
- Steering: product, tech, and a spooky design-system document.
- Specs: one each for browse, floor plan, booking.
- Hooks: run tests on save; accessibility/contrast check on UI changes.
- Property-based tests (fast-check) for price totals, date ranges, fright score.
- One MCP server (for example browser testing) with a concrete use to report.
- Keep notes daily; they become the "how Kiro was used" write-up.

## Schedule
| Day | Work |
|---|---|
| Sat 28 | Blockers above, repo (`git init`, public GitHub, MIT license), steering docs |
| Sun 29 | Specs, scaffold, browse page, first deploy |
| Mon 30 | Floor plan page |
| Tue 1 | Booking, property tests |
| Wed 2 | Design polish, motion (respect reduced motion), mobile, accessibility |
| Thu 3 | Freeze; video under 3 min on YouTube (no copyrighted music), write-ups |
| Fri 4 | Submit early in the morning PT |

## Deliverables
Public GitHub repo with license shown in About and `/.kiro` at root; live URL (free until
Jan 29, 2027); English description; video; Kiro write-up; category selected.
Optional bonuses: blog post, social post starting with `#KiroweenHackathon26`.

## Verification
- Fresh clone: `npm ci && npm test && npm run build` passes.
- Live URL in a private window, desktop and mobile: browse, floor plan, booking, reload keeps booking.
- Keyboard-only pass and contrast check.
- Re-read the Submission Requirements against the final Devpost form.
