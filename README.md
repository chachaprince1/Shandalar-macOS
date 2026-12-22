# Shandalar for macOS

Classic **Shandalar / ManaLink 1.3.2** (the Home of the Underdogs version) as a normal Mac app. No Windows setup, no emulator settings: download, open, play.

There are two versions. Both are complete, finished releases, and you can install both.

## Download (version 1.2)
### ➜ [Download Shandalar Basic 1.2](https://github.com/chachaprince1/Shandalar-macOS/releases/download/v1.2.0/Shandalar-macOS-basic-1.2.0-universal.zip)
The original game as you remember it, in its original 4:3 picture, with bug fixes and a handful of small conveniences.

### ➜ [Download Shandalar Pro 1.2](https://github.com/chachaprince1/Shandalar-macOS/releases/download/v1.2.0/Shandalar-macOS-pro-1.2.0-universal.zip)
Everything in Basic, plus **widescreen**, a **30,000-card library** and **five decks**.

Each download is one ZIP of about 690 MB. Use the links above (or the files under **Assets** on the release page), not GitHub's "Source code" archives. You can install both; they keep separate saves.

Release page: [Shandalar for macOS 1.2](https://github.com/chachaprince1/Shandalar-macOS/releases/tag/v1.2.0)

## Basic or Pro?

| | Basic | Pro |
|---|---|---|
| Original game, cards and rules | ✓ | ✓ |
| Fixes for original-game crashes and freezes | ✓ | ✓ |
| Small conveniences (bulk sell, Attack with All, save before Arzakon…) | ✓ | ✓ |
| Original 4:3 picture | ✓ | ✓ |
| Widescreen (1360×768) | | ✓ |
| 30,000-card library and five decks | | ✓ |

Neither version adds cards, changes the AI or changes how Magic plays. These are quality-of-life updates to the original game. (Looking for new cards? That's [Korath Plus](https://github.com/chachaprince1/Korath-Plus), a separate project.)

## How to install

1. Click a download link above and double-click the ZIP to unzip it.
2. Double-click **Shandalar** (or **Shandalar Pro**). When it offers to move itself to your Applications folder, click **Move to Applications**.
3. If macOS says it can't check the app, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. The app is not notarized by Apple, so macOS asks this once.
4. The first start takes a minute or two to prepare. When you're done playing, **quit from inside the game** so it saves and shuts down normally.

Needs **macOS 14 or later**. Made and tested on Apple Silicon; Intel support is included but untested.

## In both Basic and Pro

**Fixes for bugs in the original game**
- **Freeze when entering a town** late in a campaign (only the town picture showed, no menu) ([issue #6](https://github.com/chachaprince1/Shandalar-macOS/issues/6)).
- **Game closing with a `faces\-01.pic` error** when a wandering creature vanished next to you.
- **Game closing when a spell has about 60 or more legal targets.**
- **Journal screen reading past the end of a full journal.**

**Small conveniences**
- **Bulk sell:** right-click a card in the town deck editor to sell unused copies, sell extras and keep one, or sell all unused cards. A Yes/No box shows the count and the gold first, and cards in your saved decks are never sold.
- **Attack with All / Undeclare All:** on the attack step, right-click an empty part of the table (or the attack box to undo). Double-click one declared attacker to take just that one back.
- **Town deck guard:** leaving town with a deck below the duel minimum asks "Stay in town" or "Leave anyway".
- **Save before Arzakon:** the game saves automatically before the final fight. Your own save slots aren't touched.
- **Return to Main Menu** from the town menu (it saves first, like Quit).
- **Room for more wins and journal entries** (up to 64,000 each; the screens still show the original amounts).
- **Card pictures appear right away** in the shop and deck editor, and the journal buttons respond to the first click.
- **Automatic speed for slower Macs:** if your Mac can't keep up, the next start runs a little slower so sound and movement stay smooth. Hold **Option** while opening the app to pick a speed yourself.

## Pro only

- **Widescreen (1360×768).** A button on the main screen switches between the original 4:3 picture and widescreen (the game restarts). The world map, towns, villages, castles, duels and other screens are widened to fill the screen.
- **30,000-card library** (the original game stops at 500).
- **Five decks** in the town deck editor instead of three.

Widescreen uses the free **VBEMP 9x** display driver by **bearwindows** ([bearwindows.zcm.com.au](https://bearwindows.zcm.com.au)) inside the bundled Windows 98. Thank you!

Widescreen needs more computer power. On slower Macs, busy world-map scenes with lots of trees can stutter. The original 4:3 mode is always one click away.

## Your saves

**Yes, you can install Basic 1.2 right over your older version.** Quit the game, replace the old app with the new one, and your campaign will be there when you open it.

**Pro is a separate app, so it doesn't replace Basic.** The first time you open it, it asks if you want to bring your Basic campaign over. Your Basic campaign stays where it is, so you can keep playing both.

Saves are kept outside the app, in `~/Library/Application Support/Shandalar Basic` and `~/Library/Application Support/Shandalar Pro`. Please don't copy a Pro save into Basic: cards past 500 and the extra decks would be lost.

Before every launch, both apps make a verified backup of your campaign and keep the three newest. If the game's files ever go missing or get damaged, just open the app again and it restores the newest backup.

## Known issues

- After closing the deck editor in a village, the screen can stay black. One click brings the picture back.
- After choosing "Stay in town" in the deck guard box, the village menu shows over the wrong picture until the next screen. The menu still works.
- Pro, widescreen: the green pre-duel screen gets a cleaner widened picture in 1.2.1.

## Found a bug?

I'll keep fixing reported bugs. Please [open an issue](https://github.com/chachaprince1/Shandalar-macOS/issues) (or comment on Reddit) with: Basic or Pro, your Mac model and macOS version, what happened and whether it happens every time. The file `~/Library/Application Support/Shandalar Basic/Logs/diagnostics.txt` (or `Shandalar Pro/Logs/…`) helps; check it for personal details before posting.

---
SHA-256
- `Shandalar-macOS-basic-1.2.0-universal.zip`: `5d99d30bb0b55fc2f556144f0e3653c05560f37cd74a198a0ccf84b1671c9745`
- `Shandalar-macOS-pro-1.2.0-universal.zip`: `9a89c3bb98e52dc89ea496ec636c998d1489bddfbb93b43d33f328d23e687f7f`

## What version of Shandalar is this?

This follows the classic MicroProse progression:

**Original Shandalar → Spells of the Ancients → Duels of the Planeswalkers → ManaLink 1.3.2**

So this is more than the original 1997 release.

* **Spells of the Ancients** adds additional cards and features.
* **Duels of the Planeswalkers** includes the earlier material and expands the game further.
* **ManaLink 1.3.2** is Mok's unofficial update, which adds bug fixes, compatibility improvements, and exposes some additional cards already implemented by MicroProse.

This is the familiar **HOTU "vanilla+" version of classic Shandalar**.

It is not one of the later community builds that adds Ice Age, Mirage, or thousands of newer cards.

## What this macOS version does

The Shandalar gameplay and card data are left unchanged.

The macOS package provides the surrounding compatibility environment needed to run the old Windows game reliably on Apple Silicon.

Current features include:

* Launches as a normal macOS application
* No separate Windows installation required
* Installs the required Windows Sound Blaster driver
* Waits for DirectSound to become ready before launching Shandalar
* Disables obsolete Windows 98 startup/Welcome audio that can interfere with game sound
* Uses the native Metal presenter (1024×768 in 4:3; 1360×768 in Pro widescreen)
* Shows a continuous Shandalar startup image and keeps Windows desktop icons and taskbar out of normal startup/play
* Uses a non-blocking startup path so the Windows guest cannot stall on synchronous registry imports
* Runs at one fixed game speed per session, stepping down automatically on Macs that can't keep up
* Suppresses the disruptive Windows 98 post-crash ScanDisk screen after an abnormal prior exit, while retaining verified image backups
* Automatically applies the required audio repair to existing installations
* Preserves affected files with SHA-256-backed-up migration behavior
* Automatically creates verified campaign backups
* Automatically recovers from a missing or incomplete live runtime image

## Signing

This release is **locally/ad-hoc signed**.

It is **not currently notarized with an Apple Developer ID**.

## Project lineage

**MicroProse Shandalar
→ Spells of the Ancients
→ Duels of the Planeswalkers
→ ManaLink 1.3.2
→ Home of the Underdogs release
→ Shandalar for macOS**

## Scope

This build supports the supplied **HOTU / ManaLink 1.3.2** release only.

It is intentionally not a universal Windows 98 compatibility environment or multi-version Shandalar launcher.

## Release history

### 1.2 (Basic and Pro)

* First release with two versions: **Basic** (original 4:3) and **Pro** (adds widescreen, a 30,000-card library and five decks).
* Both fix four original-game bugs: the late-campaign town freeze, the `faces\-01.pic` closing error, the 60+ targets crash and the full-journal overrun.
* Both add bulk sell, Attack/Undeclare All, a town deck guard, save before Arzakon, Return to Main Menu, room for more wins and journal entries, instant card pictures in the shop and deck editor, and automatic speed for slower Macs.

### 1.1.4 (Basic)

1.1.4 speeds up card-art decoding and color conversion automatically. First-load times fell 18–29% across four thumbnail/preview sizes on the local M4 Pro. A large preview fell from 449 to 316 ms. All 64 paired renders matched the original pixels, and 124 additional color-conversion checks passed. Gains on other Macs remain unmeasured. Existing Basic campaigns receive a verified, backed-up helper update.


### 1.1.3 (Basic)

* Expected fix for the sound-stutter/movement-lag tradeoff: lower-overhead DOSBox-X, original 100,000-cycle speed and faster bounded card-image reads, applied automatically without a toggle. Local testing was smooth; affected M1 Max confirmation is pending.
* Adds Previous/Next pages to long adventure reward/buy-any-card lists; the overflowing Red → Summon picker was reproduced and user-tested.
* Preserves the original HotU game files and Basic campaign, with verified pre-upgrade backup. Clean install and 1.1.2 upgrade boot/shutdown tests passed.

### 1.1.2 — Build 21 (Basic)

* Uses reporter-tested 60,000 cycles by default for audio headroom; previous 100,000 and extra-headroom 40,000 remain optional.
* One app with a remembered native Performance menu; changes apply next launch, not during live play.
* Adds local clock diagnostics without recording audio or claiming automatic stutter detection.
* Prevents the obsolete Windows daylight-saving prompt through a backed-up one-time guest update, verified after normal exit. Your Mac clock/time zone is not changed.
* Preserves original game bytes, save location and bundled Windows image. No HD assets, extra cards or walking-speed patch.

### 1.1.1 — Build 18 (Basic)

* Fixes the false `MAGIC3.fce` original-file error after saving and reopening (GitHub #3/#4 and Reddit).
* Preserves numbered campaign portraits in place and includes them in checksum-verified save imports. No save reset, guest migration or change to original game assets.
* Keeps all 1.1.0 runtime/configuration/asset hashes unchanged. Does not claim a new audio or lair-reveal fix.

### 1.1.0 — Build 17 (Basic)

* Combines the work since public 1.0.9: one continuous cursor-free loading image, hidden DOS/Windows/emulator chrome, original skull icon on black, and quiet normal shutdown.
* Fixes the closing overlay covering a live duel and a false original-file check on a generated statistics-screen cache.
* Separates Basic saves/runtime data from legacy/HD installations, with verified save/deck import and original installed-game checks.
* Adds single-session protection, responsive startup preparation, traceable packaging, and native ARM routing even when the Mac launcher starts under Rosetta.
* Preserves original game assets and 1024×768 Metal presentation. No HD assets or additional cards.
* Local duel testing, clean shutdown, reopen and package checks passed. M1 Max/Sequoia audio and physical Intel performance remain unverified; no new lair-reveal fix is claimed.

### 1.0.9 — Build 10 (Basic)

* Fixes the `EXC_BAD_ACCESS (SIGBUS)` crash report that could appear after quitting the game. Opening Shandalar straight from the unzipped download made macOS run it from a temporary read-only App Translocation mount, which macOS then discarded while the launcher was still shutting the guest down.
* Shandalar now detects a translocated launch before doing anything else, offers to move itself into your Applications folder, clears the quarantine flag that caused the translocation, and relaunches from there.
* Normal launches also clear a leftover quarantine flag, so a copy moved by hand stops translocating too.
* On older builds, moving `Shandalar.app` into Applications by hand avoids the same crash.
* No change to the guest image, DOSBox-X configuration, or the supplied HOTU / ManaLink 1.3.2 payload.

### 1.0.8 — Build 9 (Basic)

* Uses `core=normal` with `cycles=fixed 100000` to reduce pacing jitter during Shandalar's guest-side five-colour lair-entry pixel reveal.
* Corrects the earlier diagnosis: this reveal is not `Mtgend.avi`; the original `Dungeon*.spr` assets remain intact.
* Migrates Windows 98 `MSDOS.SYS` from `AutoScan=1` to `AutoScan=0` after creating a verified pre-migration backup, preventing the blue post-crash ScanDisk screen from interrupting launch.

### 1.0.7 — Build 8 (Basic)

* Fixed the slow/apparently stuck boot caused by blocking `regedit /s` startup imports under Windows 98 emulation.
* Startup presentation and startup-audio muting now run through direct Win32 helpers; the original game files remain unchanged.
* Keeps the native Metal/fullscreen 1024×768 presentation, universal Apple Silicon/Intel launcher, Shandalar boot logo and wallpaper, hidden desktop chrome, audio repair, verified backups, and 1,275-file HotU/ManaLink 1.3.2 payload.

### 1.0.6 — Build 7

* Adjusted the separate timed lair-entry Indeo AVI path by disabling render-on-demand and host-vsync pacing. The five-colour reveal is a guest-side software effect and is addressed separately in 1.0.8.

### 1.0.2 — Build 3

* Added Windows Sound Blaster driver setup
* Added DirectSound readiness check before game launch
* Disabled Windows 98 loading/Welcome music that could interfere with game audio
* Added one-time audio repair for existing installations
* Added SHA-256-backed-up migration behavior
* Added automatic campaign backups
* Added automatic recovery from missing or partial runtime images
* Verified application bundle and release packaging

