---
purpose: What Mac Buddy is for and the principles that settle a product choice
read_when: Before planning or changing what the app does
kind: living
verified: 2026-12-26 at 9bd1b9d
---

# Product principles: Mac Buddy

## Who it is for

People with an Apple-silicon Mac, first of all an M4 MacBook, who run heavy work and want to know how their Mac is coping before it slows down. They build the app themselves from this source.

## What it must do well

- Show processor (CPU), graphics (GPU) and memory use at a glance, from a small floating strip.
- Say when something needs attention, what was observed, and what the person could do.
- Keep a history on the Mac that can be read later or saved as a PDF report.

## Principles

1. **When helping and taking over pull apart, we give advice.** The app links to Activity Monitor and never quits a process (`README.md`, "What it does").
2. **When a gap and a guess pull apart, we show the gap.** A missing temperature says "unavailable", never zero, and a missing minute stays a gap in the chart (`README.md`, `docs/ARCHITECTURE.md`).
3. **When a dramatic warning and an exact one pull apart, we choose exact.** Heat wording follows macOS's own state; there are no invented danger temperatures (`README.md`, "Understanding the readings").
4. **When a new feature and staying local pull apart, we stay local.** No account, analytics, network request or AI service (`docs/PRIVACY.md`).
5. **When space and someone's history pull apart, we keep the history.** At 100 MiB recording pauses and says why; nothing is erased silently (`README.md`, "Privacy and local data").
6. **When more features and lightness pull apart, we stay light.** The app watches the Mac's load, so it must add little (`docs/KNOWN_ISSUES.md` holds the measurements).

## What it is not

- Not a cleaner, an optimiser, a fan controller or a full process inspector.
- Not a ready-made download yet, and not proven beyond one M4 MacBook Air.

## Read more

`README.md`, `docs/ARCHITECTURE.md`, `docs/KNOWN_ISSUES.md`, `docs/VALIDATION.md`.

## Still open

- A signed, ready-to-run download (`docs/DISTRIBUTION.md`).
- The memory peak above 100 MiB that remains unexplained (`docs/KNOWN_ISSUES.md`).
