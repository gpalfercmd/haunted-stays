# Prompts to send to Kiro, in order

Drafted with Claude Code as advice. Disclose that in the write-up.
After each step: review the output, commit it, and add a line to `KIRO-NOTES.md`.

## 1. Steering

```text
Create steering documents in .kiro/steering/ for a new app called "Haunted Stays",
built for the Kiroween 2026 hackathon, Costume Contest category.

- product.md: browse about 12 fictional haunted houses, filter by fright level and
  price, view a house with an interactive floor plan and ghost sightings per room,
  use a fright meter instead of star ratings, and make a mock booking saved in
  localStorage. No accounts, payments or backend. Ask me who the audience is.
- tech.md: Vite, React, TypeScript, static deploy on Vercel, seeded JSON data,
  Vitest with fast-check for price totals, date ranges and fright score.
- design.md: original spooky visual identity (no third-party brands), color and type
  tokens, motion that respects reduced motion, WCAG AA contrast, keyboard support.

Do not write application code yet.
```

## 2. Spec: browse

```text
Create a spec named "browse-houses". Users see about 12 fictional haunted houses from
seeded JSON, filter them by fright level and nightly price, and open one. Include the
empty result state, keyboard use, and a documented rule for computing the fright score
from a house's data. Mark the properties to cover with property-based tests.
Write requirements, design and tasks; wait for my review before coding.
```

## 3. Spec: floor plan

```text
Create a spec named "floor-plan". A house page shows an interactive floor plan; choosing
a room lists its ghost sightings. Every room must be reachable by keyboard and have a
text alternative, and it must work on a phone. Write requirements, design and tasks;
wait for my review before coding.
```

## 4. Spec: booking

```text
Create a spec named "mock-booking". Users pick check-in and check-out dates, see a price
breakdown and confirm a pretend booking stored in localStorage. No payments or personal
data. Reject past dates and check-out on or before check-in; survive missing or corrupt
stored data. Add property-based tests for date ranges and price totals.
Write requirements, design and tasks; wait for my review before coding.
```

## 5. Hooks

```text
Create two agent hooks: run the tests when a source file is saved, and review UI changes
for contrast, keyboard access and reduced motion when a component or stylesheet is saved.
```

## 6. MCP

```text
Configure a browser-testing MCP server in .kiro/settings/mcp.json, with no secrets in the
file. Then use it to run browse, floor plan and booking end to end and report failures.
```
