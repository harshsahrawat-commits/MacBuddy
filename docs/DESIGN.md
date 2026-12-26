---
purpose: How Mac Buddy looks, reads and behaves, and the principles behind it
read_when: Before building or changing a view, a message or Pebble
kind: living
verified: 2026-12-26 at 9bd1b9d
---

# Design principles: Mac Buddy

## The feel

A quiet companion: a calm dark-green panel that stays out of the way, and Pebble, a small character with a warm word when you look at it.

## Principles

1. **When charm and clarity pull apart, clarity wins.** Pebble is playful when things are normal; when memory runs short it states what was seen and what to do (`Sources/MacBuddyCore/Companion.swift`).
2. **When a pretty state and the true state pull apart, we show the true one.** Pebble's expression follows the advice engine, and recovery counts only after it was observed (`Companion.swift`, `docs/ARCHITECTURE.md`).
3. **When a compact view and the three main readings pull apart, the readings stay.** CPU, GPU and RAM are in the strip and in the expanded panel (`README.md`).
4. **When our style and a person's accessibility setting pull apart, their setting wins.** Reduce Motion stills Pebble; Reduce Transparency or higher contrast gives a solid background (`CompanionOverlay.swift`, `PebbleAvatar.swift`).
5. **When being noticed and being quiet pull apart, we stay quiet.** Notifications are silent, off until switched on, and can be snoozed (`README.md`, "Controls").
6. **When our layout and the person's placement pull apart, theirs stays.** Position, shape and opacity are remembered across updates (`OverlayPreferences.swift`).

## Fixed things

- **Colours and type:** `Sources/MacBuddy/ForestStyle.swift`, the Forest greens and the bundled Manrope font. There is one palette.
- **Pebble:** `Sources/MacBuddy/PebbleAvatar.swift`; its expressions and words are in `Companion.swift`.
- **The three views:** strip, expanded panel and dashboard, always called by these names.
- **README pictures:** made by `scripts/render-readme.py` from invented readings, never a real Mac's.

## Never

- A reading shown as zero because it is missing.
- An invented temperature band, or a promise about damage or a crash.
- Text that fades with the background.

## Read more

`README.md` (controls and pictures), `docs/VALIDATION.md` (what was checked by hand).

## Still open

Spoken VoiceOver, and a steady strip during a three-finger swipe, still need a check on a real Mac (`docs/KNOWN_ISSUES.md`).
