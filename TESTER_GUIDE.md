# ICR Tournaments: tester guide (beta 0.9)

Thank you for testing. This guide is for arbiters. You don't need to know anything about computers beyond
installing an app.

ICR Tournaments runs a chess tournament on one laptop. It works without the internet. You set up the
tournament, add players, pair, enter results, see standings and print.

**This is a beta.** It works, but it is new. At a real event, keep your usual system running alongside it
(see [TEST_EVENT_CHECKLIST.md](TEST_EVENT_CHECKLIST.md)). What isn't there yet: [KNOWN_LIMITS.md](KNOWN_LIMITS.md).

On a Mac the keys use **Cmd** (⌘). On Windows they use **Ctrl**. This guide writes **Cmd/Ctrl**.

## 1. Install

Download the installer from the
[Releases page](https://github.com/dwtDave/icr-tournaments-desktop-releases/releases/latest).

| Computer | File |
|---|---|
| Mac, macOS 13 Ventura or later (Apple silicon or Intel) | `ICR-Tournaments-<version>-mac-universal.dmg` |
| Windows 10 or 11, 64-bit | `ICR-Tournaments-<version>-windows-x64-setup.exe` |

The app is not signed with an Apple or Microsoft developer account. So your computer warns you the first
time you open it. This is expected. You do the steps below once per version.

### Mac

1. Open the `.dmg` file. Drag **ICR Tournaments** into **Applications**.
2. Open **ICR Tournaments** from Applications. macOS says it can't check the app. Click **Done** (or **Cancel**).
3. Open **System Settings → Privacy & Security**. Scroll down to the line about "ICR Tournaments".
   Click **Open Anyway**. Type your Mac password. Click **Open Anyway** again.
4. On macOS 13 or 14 you can also right-click the app in Applications, choose **Open**, then click **Open**.

After that the app opens normally.

### Windows

1. Run the `setup.exe` file.
2. If you see "Windows protected your PC", click **More info**, then **Run anyway**.
3. The app installs and starts. It is in the Start menu as **ICR Tournaments**.

## 2. Your first tournament in 10 minutes

You need: the tournament name and dates, and a few players (name, club, rating).

1. In the **Library**, click **New tournament** (or press **Cmd/Ctrl+N**).
2. Fill in **Name**, **Start date** and **End date**. **Venue**, **Organiser**, **Chief arbiter** and
   **Time control** are optional. They appear on printouts.
3. Under **Round dates and times**, check the rounds.
4. Under **Sections**, give the section a name (for example "Open"). Choose the **Format**: Swiss or round robin.
   Set the number of **Rounds**. Add more sections if you need them.
5. Check **Byes and missed rounds**. The defaults: a pairing bye is worth 1 point, a requested bye ½ point,
   at most 2 requested byes per player, not in the last round.
6. Click **Create tournament** (or **Cmd/Ctrl+Enter**). The tournament opens on **Entries**.
7. Add players with the quick-add row: type the name as "Surname, First name", press **Tab**, the club, **Tab**, the rating, then
   **Enter** (**Add player**). Name, club and rating are needed. FIDE ID, ICU number, sex, birth year and
   federation are optional. To bring in a list from a spreadsheet, use **Import entries…** in the File menu
   (**Cmd/Ctrl+I**): pick a CSV file or paste the rows.
8. The starting rank is by rating, then name. Until round 1 is published you can drag a player, or press
   **Alt+↑ / Alt+↓**, to change it.
9. Click **Round 1** in the left sidebar. Click **Make draft**. The app pairs the round (Swiss) or uses the
   round-robin table. Check the pairings. To change a pairing, click two names and use **Swap players**, or
   **Swap colours**.
10. Click **Publish round**. Round 1 is now fixed. The app keeps a snapshot of the tournament at this point.
11. Go to **Results** for the round. Type the result for each board (keys below). The app moves to the next board
    by itself.
12. When every board has a result, click **Finish round**. Then **Pair next round**, and repeat.
13. Look at **Standings** and **Cross table** in the sidebar at any time. Use **Print** for paper copies.
14. After the last round, click **Finish tournament…** in the sidebar. A finished tournament can't be changed.
    **Reopen tournament…** undoes that, after a confirm.

There is no Save button. Every change is saved on the laptop straight away. The status bar shows
"Saved hh:mm".

## 3. Keyboard keys

Press **Cmd/Ctrl+/** in the app to see all keys for the screen you are on.

**Everywhere**

| Key | What it does |
|---|---|
| Cmd/Ctrl+/ | Keyboard shortcuts |
| Cmd/Ctrl+, | Settings |
| Cmd/Ctrl+\ | Show or hide the side panel |
| Cmd/Ctrl+L | Open the library |
| Cmd/Ctrl+N | New tournament |
| Cmd/Ctrl+I | Import entries into this section |
| Cmd/Ctrl+O | Import tournament file |
| Cmd/Ctrl+P | Print |
| Cmd/Ctrl+Shift+E | Export PDF |
| Cmd/Ctrl+Z | Undo |
| Cmd/Ctrl+Shift+Z | Redo |
| Esc | Close a panel, cancel |
| Enter | OK in a confirm |

**Result entry**

| Key | What it does |
|---|---|
| 1 | White wins (1–0) |
| = | Draw (½–½) |
| 0 | Black wins (0–1) |
| F then 1 / F then 0 / F then = | Forfeit: white wins / black wins / neither |
| Esc | Cancel a forfeit |
| ↑ ↓, Home, End | Move between boards |
| Enter | Next board without a result |
| Backspace (⌫) | Clear the result |
| Cmd/Ctrl+Z | Undo the last result |
| Cmd/Ctrl+Shift+Z | Redo the last undone result |

**Pair round**

| Key | What it does |
|---|---|
| ↑ ↓ / ← → | Move between boards / white and black |
| Space or Enter | Pick the player for a swap |
| S | Swap the two picked players |
| C | Swap colours on the board |
| Esc | Clear the picks |
| Cmd/Ctrl+Z | Undo the last hand change |
| Cmd/Ctrl+Shift+Z | Redo |

**Entries**

| Key | What it does |
|---|---|
| ↑ ↓, Home, End | Select a player |
| Alt+↑ / Alt+↓ | Move starting rank up / down (before round 1 is published) |
| / or Cmd/Ctrl+F | Search players |
| Enter | Edit the selected player's name |
| Tab / Enter / Esc | Quick add: next field / add player / clear |
| Cmd/Ctrl+Z | Undo the last Entries change |

**Library:** ↑ ↓ to choose a tournament, **Enter** to open it.
**Standings and cross table:** ↑ ↓ for players, **[** and **]** for the previous / next round.
**Print:** ↑ ↓ for the print item, ← → for the round.

## 4. Print and Export PDF

1. Click **Print** in the sidebar.
2. Choose what to print: **Pairings**, **Result slips**, **Standings**, **Cross table** or **Entries list**.
   Pick the round.
3. Click **Print…** (or **Cmd/Ctrl+P**). Your computer's normal print window opens. Pages are A4.
4. To make a PDF file instead, click **Export PDF** (or **Cmd/Ctrl+Shift+E**). Choose where to save it.

Printouts are always light (white paper), even when your computer uses dark mode.

## 5. Backup and restore

The app keeps your tournaments on this laptop. Make extra copies. It takes a few seconds.

### Snapshots (automatic)

Each time you publish a round, the app keeps a snapshot. The last 20 per tournament are kept.

To go back to a snapshot: open the tournament, then **Settings → Snapshots**. Click **Restore** next to the
snapshot, then **Restore snapshot**. The app keeps a snapshot of now first, so you can come back.

### Copy snapshots to a Dropbox (or OneDrive) folder

1. Open **Settings → Snapshots**.
2. Under **Also copy snapshots to…**, click **Choose folder…**. Pick a folder inside Dropbox or OneDrive.
3. From now on each new snapshot is also saved there as a `.icrt` file. If a copy fails, the app tells you.

### Backup to a USB stick

1. Open the tournament. Open **Settings → Backup**.
2. Click **Export tournament file…**. Choose the USB stick. The file ends in `.icrt`.
3. Do this after every round at a real event.

The file holds the whole tournament: entries, pairings, results, history and snapshots.

### Restore from a file (USB stick or Dropbox)

1. Open **Settings → Backup**, or press **Cmd/Ctrl+O**.
2. Click **Import tournament file…**. Pick the `.icrt` file.
3. If that tournament is already on the laptop, choose **Replace** (the app keeps a snapshot first) or
   **Import as a copy**.

This is also how you move a tournament to another laptop.

## 6. If something goes wrong: Copy diagnostics

The app never sends anything by itself.

1. Open **Settings → Diagnostics**.
2. Click **Copy diagnostics**. It copies a short text: the app, system, PHP and pairing program versions,
   where the database is and its size, how many tournaments, players, games and snapshots it holds, the time
   zone, and the last 30 lines of the app's log. Emails, passwords, keys and your user folder name are taken
   out of the log lines. The log lines can still mention a player or a board (an error message can quote
   them): the text is shown under the button, so read it before you send it.
3. Paste it into a message to the organiser of this beta. Add a few words: what you did, what you expected,
   what happened. The round and the board help a lot.

If pairing fails, the **Pair** screen has its own **Copy diagnostics** button. It copies the same text plus
the pairing error.

## 7. Where your data is

| Computer | Folder |
|---|---|
| Mac | `~/Library/Application Support/icr-tournaments` |
| Windows | `%APPDATA%\icr-tournaments` |

**Settings → Data** shows the folder and has an **Open folder** button. Removing the app doesn't delete this
folder. Don't change the files in it by hand. Use **Export tournament file…** for copies.

## 8. Updates

The app doesn't update itself. It checks for a new version once a day when it starts (only when you are
online). When there is one:

- the **Library** shows a small **New version** label next to its title;
- inside a tournament, **Settings** in the sidebar has a blue dot.

Click either one. **Settings → Updates** opens. Click **Download**: the Releases page opens in your browser.
Install the new version over the old one. Your tournaments stay. You can also click **Check for updates**
there at any time.
