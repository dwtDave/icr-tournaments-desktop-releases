# ICR Tournaments

ICR Tournaments is a desktop app for chess arbiters. It runs Swiss (FIDE Dutch pairings) and round-robin
tournaments: entries, pairings, results, standings, tiebreaks, printouts and TRF export. It works offline and keeps
your tournaments on your own computer.

**This is a beta (version 0.9).** It works, but it is new. For a real event, keep your usual system running
alongside it.

This repository only holds the installers and the tester pack. There is no source code here.

## What's in this beta

- **Set up** a tournament with one or more sections: Swiss (FIDE Dutch) or round robin.
- **Entries:** type players in, or import a CSV file or paste from a spreadsheet. Late entries, withdrawals,
  requested byes.
- **Pair** each round, check the draft, change it by hand, publish it.
- **Results** by keyboard (1, = and 0; F for forfeits), with undo.
- **Standings** with FIDE tie-breaks, and a **cross table**.
- **Print** on A4 or **Export PDF**: pairings, result slips, standings, cross table, entries list.
- **TRF export** for FIDE rating reports.
- **Safe data:** everything saves as you go, a snapshot after every round, backup to a USB stick or a Dropbox
  folder.

**Not there yet:** publishing to the website ("Coming soon"), more than one laptop on the same tournament, TRF
import, automatic updates. The Windows version hasn't been tried on a real Windows PC yet. Full list:
[Known limits](KNOWN_LIMITS.md).

## Tester pack

- [Tester guide](TESTER_GUIDE.md): install, your first tournament in 10 minutes, keyboard keys, printing, backup,
  what to do when something goes wrong.
- [Known limits](KNOWN_LIMITS.md): what isn't there yet.
- [Test event checklist](TEST_EVENT_CHECKLIST.md): running the app next to your usual system at a club event.

## Download

Get the newest version from the [Releases page](https://github.com/dwtDave/icr-tournaments-desktop-releases/releases/latest).

| Computer | File |
|---|---|
| Mac, macOS 13 Ventura or later (Apple silicon or Intel) | `ICR-Tournaments-<version>-mac-universal.dmg` |
| Windows 10 or 11, 64-bit | `ICR-Tournaments-<version>-windows-x64-setup.exe` |

`SHA256SUMS.txt` lets you check that a download is complete and unchanged (see the end of this page).

The app is not signed with an Apple or Microsoft developer account, so your computer warns you the first time you
open it. The steps below get past that warning. You only need to do this once per version.

## Install on a Mac

1. Open the `.dmg` file and drag **ICR Tournaments** into **Applications**.
2. Open **ICR Tournaments** from Applications. macOS says it can't check the app. Click **Done** (or **Cancel**).
3. Allow it to open:
   - **macOS 15 Sequoia or later:** open **System Settings → Privacy & Security**. Scroll down to the message about
     "ICR Tournaments" and click **Open Anyway**. Enter your password, then click **Open Anyway** again.
   - **macOS 13 Ventura or 14 Sonoma:** in Applications, right-click (or Control-click) **ICR Tournaments**, choose
     **Open**, then click **Open**. The **Open Anyway** button in System Settings → Privacy & Security works too.

After that, the app opens normally.

## Install on Windows

1. Run `ICR-Tournaments-<version>-windows-x64-setup.exe`.
2. If you see "Windows protected your PC", click **More info**, then **Run anyway**.
3. The app installs for your user account and starts. It is in the Start menu as **ICR Tournaments**.

## Update

The app doesn't update itself. It checks once a day when it starts. When a new version is out, the Library
shows a **New version** label and, inside a tournament, **Settings** in the sidebar has a blue dot; click either one. **Settings →
Updates → Download** opens the Releases page. **Check for updates** there checks at any time.

1. Optional but sensible: export your tournaments first (**Settings → Backup → Export tournament file**).
2. Download the new installer for your computer.
3. Install it over the old version:
   - **Mac:** drag the new **ICR Tournaments** into Applications and choose **Replace**. Do the "Open Anyway" step
     again for the new version.
   - **Windows:** run the new setup file (click **More info → Run anyway** again if asked).

Your tournaments stay where they are. They live in your user data folder, not in the app:

- Mac: `~/Library/Application Support/icr-tournaments`
- Windows: `%APPDATA%\icr-tournaments`

Removing the app doesn't delete them.

## Check a download (SHA-256)

Download `SHA256SUMS.txt` into the same folder as the installer.

**Mac** (Terminal):

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

It prints `OK` next to the installer's name.

**Windows** (PowerShell):

```powershell
cd $HOME\Downloads
Get-FileHash .\ICR-Tournaments-<version>-windows-x64-setup.exe -Algorithm SHA256
```

Compare the long hash it prints with the line for that file in `SHA256SUMS.txt` (upper or lower case doesn't
matter). If they differ, delete the file and download it again.

## Problems

In the app, **Settings → Diagnostics → Copy diagnostics** copies the app and system details (no player data).
Paste them into a message to whoever gave you the app, with a short note on what happened: the round, the board,
what you expected and what you saw. Nothing is sent automatically.
