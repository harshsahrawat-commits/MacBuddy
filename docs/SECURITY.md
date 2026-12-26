---
purpose: What Mac Buddy protects, from whom, and what is not a worry
read_when: Before changing saved history, preferences, the installer, the readers of the Mac or anything that could leave the Mac, and before reviewing such a change
kind: living
verified: 2026-12-26 at 9bd1b9d
---

# Threat model: Mac Buddy

To report a security problem, follow [SECURITY.md](../SECURITY.md) at the top of this repository. This page tells whoever changes the code what to protect. It never loosens a rule: where it and `CLAUDE.md` or the shared rules differ, the stricter one holds.

## What we protect

1. **A person's saved history and preferences.** They show when and how someone uses their Mac, and cannot be rebuilt once lost.
2. **What is running on their Mac:** the names of their processes.
3. **Their working app.** An update must never leave them without one.
4. **People who build from this source.** What is on `main` runs on their Mac.

## From whom

- A change that sends something off the Mac, or saves more than `docs/PRIVACY.md` says.
- A faulty update or installer that overwrites or empties a person's data.
- A contribution or build step that brings in code nobody read.
- Someone's own logs or reports, posted in an issue or committed by mistake.

## What must always hold

- The app makes no network request and needs no account (`docs/PRIVACY.md`).
- It reads counters and process names, never screens, typing, documents or command lines, and process names are not saved to history (`docs/PRIVACY.md`).
- It never quits another process, and it changes a macOS setting only when the person turns on its switch (`CLAUDE.md`).
- Old preferences and history still open after a change, with a test (`CLAUDE.md`).
- The installer builds first, puts the previous app back when a replacement fails, and leaves personal data alone (`scripts/install.sh`, checked by `scripts/install-checks.py`).
- No outside Swift packages, and every GitHub action is fixed to one exact version (`Package.swift`, `.github/workflows/ci.yml`).
- Personal data stays out of the repository. `.gitignore` blocks databases, logs and memory captures everywhere; pictures, PDF reports and `--diagnose` output are checked by eye before a commit.

## Not a worry

No exceptions are recorded here. The app's limits are in [SECURITY.md](../SECURITY.md) and `docs/PRIVACY.md`.

## When unsure

Keep the data on the Mac, leave the person's files untouched, and ask the owner.
