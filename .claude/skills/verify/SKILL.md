---
name: verify
description: Check a change to Mac Buddy by building it, running its check scripts and looking at the changed view. Use before each commit, before opening or merging a pull request, and whenever asked to verify or test a change. Says what a Mac runs and what a cloud session does instead.
---

# Check a change to Mac Buddy

`CONTRIBUTING.md` explains each script; this says which to run and when. First see where you are: `uname -sm` prints `Darwin arm64` on an Apple-silicon Mac.

## On an Apple-silicon Mac

**Before each commit (light):**

```
./scripts/build.sh && ./scripts/check.sh
```

When a view changed, also draw it with made-up readings and look at the picture:

```
mkdir -p tmp/renders
"dist/Mac Buddy.app/Contents/MacOS/MacBuddy" --render-overlay tmp/renders/panel.png
```

Add `--collapsed` for the strip, or `--render-scene <name>` for another view (`CONTRIBUTING.md`, "Optional diagnostics", lists the names). A picture shows the layout, not clicks, dragging or live readings.

**Once, before merging (full):** the two above, then

```
./scripts/scheduler-check.sh
python3 scripts/install-checks.py       # add --native when scripts/install-lifecycle.swift changed
"dist/Mac Buddy.app/Contents/MacOS/MacBuddy" --runtime-checks
```

To try the app itself, use the separate copy that `python3 scripts/build-overlay-ui-check.py` builds: it keeps its own temporary history and preferences. Read what `CONTRIBUTING.md` says about it first.

## In a cloud session

The app cannot be built here: there is no macOS and no Swift. The pull request's check does it on GitHub's Mac, in about three minutes.

**Before each commit (light):** for a changed shell script, `apt-get install -y zsh` once, then `zsh -n <script>`; for a changed Python script, `python3 -m py_compile <script>`. For Swift and C there is nothing to run, so read the change again and push it to the pull request's branch.

**Once, before merging (full):** the check "ARM64 build and isolated checks" on the pull request's last commit:

```
gh api repos/harshsahrawat-commits/MacBuddy/commits/<sha>/check-runs --jq '.check_runs[] | [.name, .status, .conclusion] | @tsv'
```

It builds the app and runs the full check above, except two things. It does not run `install-checks.py --native`, so a change to `scripts/install-lifecycle.swift` still needs that on a Mac: a green check has only compiled it. And it draws no pictures. So a change to how a view looks still needs someone on a Mac to draw it and look: where either was not done, say so in the pull request.

## What passing looks like

- Every script ends without an error, or the check on GitHub is green on the very commit to be merged.
- Existing history and preferences still open, and a reading that is not available still says so.
- The pull request says what was run, on which Mac and macOS or on GitHub's, each passed or failed. What could not run is written as not run.

## Traps

- **`swift test` is not the way in** (`CONTRIBUTING.md`): the checks are a program of their own, which `check.sh` runs.
- **Green on GitHub is not a real Mac.** Its machine shows nothing about sensors, dragging, fullscreen, VoiceOver or reconnecting a display (`docs/KNOWN_ISSUES.md`).
- **Never check against a person's own data.** `--diagnose`, `scripts/audit-history.py`, `scripts/measure.sh` and `scripts/stability.sh` read real processes or the real history; the last two are long and run only when asked. None of their output goes into this public repository.
