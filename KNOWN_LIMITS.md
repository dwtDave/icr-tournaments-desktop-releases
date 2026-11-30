# Known limits in beta 0.9

These are known. You don't need to report them. If you hit something that is not on this list, please report
it (see "Copy diagnostics" in the [tester guide](TESTER_GUIDE.md)).

## Not there yet

- **Publish is "Coming soon".** The Publish screen and Settings → Publish are greyed out. Nothing goes to the
  website yet. Players can't see pairings or results online from this app.
- **One laptop per tournament.** Two arbiters can't work on the same tournament at the same time. To move a
  tournament to another laptop, use **Settings → Backup → Export tournament file…** and
  **Import tournament file…** on the other laptop. Don't keep working on both copies.
- **No TRF import.** You can't load a tournament from a TRF file. Players come in by typing, a CSV file or
  pasting from a spreadsheet. TRF **export** works (Settings → TRF export).
- **No automatic update.** The app tells you when a new version is out (a **New version** label in the Library,
  a blue dot on Settings, and Settings → Updates). You download and install it yourself.
- **No rating lookup.** Type the ratings yourself. The app doesn't fetch ICU or FIDE ratings.
- **Swiss (FIDE Dutch) and round robin only.** No knockout, no team events.
- **No logo on printouts.**
- **Mac and Windows only.** macOS 13 Ventura or later, Windows 10 or 11 (64-bit). No Linux, no Windows on ARM.

## Warnings when you install

- **Mac:** macOS says it can't check the app. Use **Open Anyway** in System Settings → Privacy & Security.
- **Windows:** "Windows protected your PC". Click **More info**, then **Run anyway**.

The app isn't signed with a paid Apple or Microsoft developer account. You see the warning again for each new
version. Steps: [tester guide, section 1](TESTER_GUIDE.md#1-install).

## Windows is not checked yet

The Windows version has been built but not yet tried on a real Windows PC. Pairing a Swiss round, printing and
Export PDF on Windows are the first things to check. If you test on Windows, please tell us whether
**Make draft** in round 1 works.

## Things that work differently from what you might expect

- **A round can only be paired when every game in the earlier rounds has a result.**
- **A hand-changed draft that fails the pairing check can't be published.** Warnings can be published anyway;
  errors can't. Swap back, or delete the draft and make a new one.
- **Starting rank is locked once round 1 is published.** Late entries go in at their rating position. Changing
  a player's rating later doesn't change the starting rank.
- **Redo** (Cmd/Ctrl+Shift+Z) works in Results and Pair round only. Elsewhere Undo works, Redo says "Nothing to
  redo".
- **Tie-break order:** you can reorder the tie-breaks or reset them. You can't add other tie-breaks. The order is
  locked when the tournament is finished.
- **A finished tournament can't be changed.** Use **Reopen tournament…** in the sidebar first.
- **TRF export:** FIDE ratings are left blank (FIDE fills them in from the FIDE IDs). Only the chief arbiter's name
  is in the file; there is no place for arbiters' FIDE IDs yet.
- **The data folder is fixed.** You can't move it. To keep a second copy elsewhere, use Settings → Snapshots
  → **Also copy snapshots to…**, or export the tournament file.
- **Big download:** about 275 MB on a Mac and 150 MB on Windows.
