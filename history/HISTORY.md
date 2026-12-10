# Project History / Session Handoff

This file is the running log of what has been built, changed, verified, and what is still open.

**For agents:** read this file at the start of every session, then append a dated entry at the end
when you finish a task. Keep it current — it is the handoff between sessions.

- Repo: `https://github.com/Usman-Builds/moodora-mood-based-quotes`
- Branch: `main`
- Last updated: 2026-12-11

## How to maintain this file

Goals: a new session should be able to continue in under 2 minutes, and this file must never become
a stale, bloated second README.

1. **Read before changing code.** Then confirm anything important against the actual files /
   `git log` — this file is state, the code is truth.
2. **Update at the end of every session.** Append one dated entry under "Session log" (newest last) and
   refresh the sections above it if they changed (status, known issues, next steps, signing).
3. **Keep entries short.** Goal → changes → verification → open issues. No command dumps, no narration.
4. **No secrets.** Never write passwords, tokens, or keystore contents here. Paths only
   (e.g. "password lives in `android/keystore.properties`, gitignored").
5. **No duplication.** How-to lives in `docs/`, rules live in `AGENTS.md`, current state lives here.
   Link instead of restating.
6. **Commit it with the work.** A log that only exists locally is invisible to the next session.
7. **Size is enforced automatically.** `scripts/history-compact.js` archives all but the newest 2
   entries into `history/archive/YYYY-MM.md` once the log passes 12 entries / 250 lines / 48 KB, and
   gzips old archives when `history/` passes 200 KB. This runs on every commit via the tracked
   `.githooks/pre-commit` hook (installed by `npm run prepare`; manual run: `npm run history:compact`).
   Check it with `npm run history:compact -- --dry-run`. Do not hand-edit archives: they are immutable.
8. **Don't fix history.** If an earlier entry is wrong, correct the current status sections and note
   the correction in the new entry; leave old entries as written.

Entry template:

```md

> Older sessions are archived in `history/archive/` (`.md.gz` files are compressed; decompress with `gzip -d`).

### 2026-11-04 — Play Console listing + store assets
- Built signed `app-release.aab` (versionCode 1) for Play internal testing; walked through Play Console forms
  (app access: none restricted, ads: yes, IARC: all No, target age 13+, data safety: AdMob data types).
- Privacy policy published via GitHub Pages from separate repo `Usman-Builds/moodora-privacy-policy`.
- Added `store-assets/`: 512 icon, 1024x500 feature graphic, 5 framed 1080x1920 phone screenshots (from real
  release-build captures in `store-assets/raw/`; emulator test-ad banner replaced with the empty ad slot), description.
- Open: in-app privacy link, splash typo, NOESIS header (see Known issues).

### 2026-12-11 — Play Console notices, small-screen layout, 1.0.1 bundle
- Goal: fix Play warnings (0% obfuscation, deprecated edge-to-edge) and text wrapping on small screens.
- Changed: R8 + `shrinkResources` on; keep rule for Room database constructors (without it the release app
  crashes at launch in WorkManager); removed `statusBarColor`/`navigationBarColor` from themes; mood cards stack
  icon over title when narrow, one-line titles; quotes screen compact mode + scrollable card; versionCode 2;
  `/release_apk/` ignored.
- Verified: `npm run verify`; mapping.txt shows ~91% classes renamed; release APK on emulator at 320dp and
  1080x2400: launch, banner, interstitial, process-death restore, no crashes.
- Open: upload AAB; RN-internal deprecated edge-to-edge calls remain.
