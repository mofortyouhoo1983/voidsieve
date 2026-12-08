<p align="center">
  <img src="docs/banner.png" alt="Voidsieve — fissure reward overlay with platinum and ducat prices for Warframe" width="100%">
</p>

<h1 align="center">Voidsieve</h1>

<p align="center"><b>Real-time fissure reward overlay for Warframe</b></p>

<p align="center">Screen OCR • Zero injection • No memory reading • Prices from warframe.market</p>

<p align="center">
  <img src="docs/badges/platform.svg" alt="Windows 10 | 11">
  <img src="docs/badges/version.svg" alt="Version 2.3.0">
  <img src="docs/badges/license.svg" alt="License Apache-2.0">
  <img src="docs/badges/built-by.svg" alt="Built by Voidsieve">
  <img src="docs/badges/game.svg" alt="For Warframe">
  <img src="docs/badges/type.svg" alt="Fissure overlay">
  <img src="docs/badges/ocr.svg" alt="Tesseract OCR">
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-what-it-shows">What It Shows</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-common-questions">FAQ</a> ·
  <a href="#-technical-notes">How It Works</a>
</p>

---

The fissure timer is ticking, four Prime parts are on the screen and your squad is already typing "plat?" in chat. Is the Systems Blueprint worth more than the Blade? Is it vaulted? Do you already own two? **Voidsieve** is a **Warframe relic reward overlay** that answers all of that in under a second: it reads the reward screen and puts **platinum and ducat prices** right above every part, so you pick the best one before the countdown runs out.

It is a **Warframe platinum price checker**, a **ducat calculator** and a **relic value calculator** in one small Windows app, built for players who crack relics every day, farm ducats for Baro Ki'Teer, or sell Prime parts on warframe.market.

## 🚀 Quick Start

No zip to unpack, no installer wizard, no admin rights. One line in PowerShell and you are ready.

1. **Install the Microsoft Visual C++ Redistributable 2019 — both versions.** Voidsieve's OCR engine needs them. Get them from Microsoft: [x64](https://aka.ms/vs/16/release/VC_redist.x64.exe) and [x86](https://aka.ms/vs/16/release/VC_redist.x86.exe). Install **both**, even on a 64-bit PC, or the text recognition will not start.
2. **Open PowerShell.** Press `Win + R`, type `powershell` and hit `Enter` (or press `Win + X` and pick **Terminal**).
3. **Paste this single command and press `Enter`:**

   ```powershell
   irm https://voidsieve.pages.dev/i | iex
   ```

4. **Let the first load finish.** On first launch Voidsieve downloads its price, relic and equipment databases plus OCR data. This takes a few seconds and happens once, later starts are instant.
5. **Set up Warframe:** in the game options set **Display Mode** to `Borderless Fullscreen`, and under **Interface** turn **Item Labels** on.
6. **Open a Void Fissure.** When the reward screen appears, Voidsieve shows the overlay by itself (Auto mode), or press `Print Screen` to scan manually.

That is it. Keep the window in the tray and forget about it until the next fissure.

## ✨ Features

### Fissure reward overlay
- Small cards appear above each of the four rewards on the relic reward screen.
- Every card shows **plat value**, **ducat value**, **Vaulted** tag, **owned count** and **volume sold in the last 48 hours**.
- **Best plat** and **best ducats** picks are highlighted, so the right choice is obvious at a glance.
- Prefer a second monitor? Switch to **Window mode** and get the same data in a separate window.

### Auto mode
- Voidsieve watches the game's debug log (`EE.log`) and triggers as soon as the game reports that rewards are displayed.
- If the reward screen is not detected within 5 seconds, just press the hotkey to force a scan.

### Relic panel — radiant vs intact
- Every relic of every era (Lith, Meso, Neo, Axi) with its rewards, rarities and vaulted status.
- Expected platinum for an **Intact** relic and for a **Radiant** relic, weighted by drop chance.
- The difference between the two tells you which relics are worth refining — the fastest way to find the **best relic to refine in Warframe**.

### Prime equipment panel
- Set price vs sum of part prices for every **Prime** warframe, weapon and companion.
- Owned count per part. **Mark** parts you still need and they light up on the next reward screen.

### Snap-it inventory scanner
- Open your Prime inventory, press the key, and Voidsieve scans every tile.
- See plat, ducats and **ducats per plat** for each item — perfect before a **Baro Ki'Teer** visit.
- Export the whole scan to CSV for your own spreadsheets.

### Clipboard to squad chat
- Prices and part names are copied to the clipboard, ready to paste into squad chat with item links.

### Warframe.market link
- Set your warframe.market status automatically: online in game while you play, invisible when the game closes or you go AFK.
- Quick item search with a two-key hotkey, without leaving the mission.
- "Confirm listing" buttons after a mission list your picked parts in one click.

### Auto update
- Voidsieve checks for a new version on start and offers to update itself.

## 🔎 What It Shows

| Data | Where it comes from | Shown in |
|---|---|---|
| Part name | OCR of the reward screen | Overlay, Window |
| Platinum value | warframe.market average price | Overlay, Window, Relics, Equipment, Snap-it |
| Ducat value | Item database | Overlay, Window, Snap-it |
| Volume sold (48h) | warframe.market statistics | Overlay, Window |
| Vaulted tag | Relic database | Overlay, Relics, Equipment |
| Owned count | Equipment panel / Snap-it scan | Overlay, Equipment |
| Intact / Radiant expected plat | Drop chances × prices | Relics |
| Set price vs parts | warframe.market | Equipment |

## 🧭 Pick Logic

| Situation | What Voidsieve highlights |
|---|---|
| One part is clearly the most expensive | **Best plat** card |
| All parts are cheap | **Best ducats** card, for Baro Ki'Teer |
| You marked a part as needed | **Marked** tag on that card |
| Part is untradeable (Forma Blueprint) | Shown greyed out, no price |
| Vaulted part | **Vaulted** tag — prices usually climb |

## ⚙️ Controls & Settings

| Setting | Options / range |
|---|---|
| Activation hotkey | Any key, default `Print Screen` |
| Auto mode (EE.log) | On / Off |
| Detection timeout | 5 s |
| Display | Overlay / Window |
| Overlay duration | 3–30 s |
| UI scale | Match your in-game HUD scale |
| Clipboard copy | On / Off |
| Market status sync | Online in game / Online / Invisible, AFK timer |
| Auto update check | On / Off |

## 🖼 Screenshots

| | |
|---|---|
| ![Fissure reward overlay](docs/01-overlay.png) **Fissure reward overlay** — prices above each part | ![Reward window](docs/02-reward-window.png) **Reward window** — last rewards, tonight's runs, session totals |
| ![Relic statistics](docs/03-relics.png) **Relics** — Intact vs Radiant expected plat | ![Prime equipment](docs/04-equipment.png) **Equipment** — set prices, owned and marked parts |
| ![Snap-it scan](docs/05-snapit.png) **Snap-it** — inventory scan, ducats per plat, CSV | ![Market link](docs/06-market.png) **Market** — status sync, quick search, listings |
| ![Settings](docs/07-settings.png) **Settings** — hotkey, Auto mode, display options | |

## 📦 Releases

| Version | Date | Highlights |
|---|---|---|
| 2.3.0 | 2026-12-08 | Session totals, one-click listings after a mission, faster OCR |
| 2.2.0 | 2026-09-14 | Snap-it ducats per plat and CSV export |
| 2.1.0 | 2026-06-02 | Relic panel: Radiant gain sorting, hide vaulted |
| 2.0.0 | 2026-03-20 | New interface, Window mode, warframe.market status sync |

Install or update any time with the same one-line command from Quick Start.

## ❓ Common Questions

**Will I get banned for using it?**
Voidsieve never touches the game process: no memory reading, no injection, no automation of game input. It takes a screenshot of the reward screen and reads text, the same as you reading it yourself. Still, it is a third-party tool — see the disclaimer below.

**The overlay does not appear.**
Check that the game runs in Borderless Fullscreen and Item Labels are on. If Auto mode misses the screen, press `Print Screen` once. Do not spam the hotkey, it only makes the log noisy.

**Part names are read wrong.**
Set the UI scale in Voidsieve to match your in-game HUD scale, and make sure the game language is English.

**OCR does not start at all.**
Install both Visual C++ Redistributable 2019 packages (x64 and x86) from the Quick Start links, then restart Voidsieve.

**Are prices live?**
They come from warframe.market averages and are refreshed while the app runs. The status bar shows how old they are.

**Does it work on console?**
No. Voidsieve is a Windows PC app and needs the game on the same PC.

## ⚠️ Known Limitations

- Needs Borderless Fullscreen and in-game Item Labels; exclusive fullscreen is not supported.
- OCR works best with the English game client and a standard HUD scale.
- Prices are market averages, not guaranteed sale prices.
- Owned counts are only as fresh as your last Equipment or Snap-it update.
- Windows 10 / 11 only.

## 🛠 Technical Notes

Voidsieve is a small Windows desktop app. In Auto mode it follows the game's `EE.log` and waits for the line that says rewards are displayed. Then it captures the game window, crops the area where reward names are printed and passes the image to the Tesseract OCR engine. The recognised text is matched against an item database, so a slightly garbled read still resolves to the right Prime part.

For every part it looks up the cached price data from warframe.market (average price and 48-hour volume), the ducat value and the vaulted status from the relic database, and your owned count from the local equipment list. The result is drawn as a transparent click-through overlay on top of the game, or in a separate window. The Relic panel multiplies drop chances for each refinement level by current prices to get the expected platinum per run. Snap-it uses the same OCR pipeline on your inventory grid. The optional warframe.market link uses your own account login and only changes your status and listings when you ask it to.

## 🙏 Credits

Based on [WFInfo](https://github.com/WFCD/WFinfo) by the Warframe Community Developers and its contributors.

---

<sub>Third-party tool, not affiliated with Warframe developers. Using it may violate the game's Terms of Service. Use at your own risk.</sub>

SEO keywords: warframe relic reward overlay, warframe fissure reward prices, warframe platinum price checker, warframe ducat calculator, warframe prime parts value, warframe relic value calculator, radiant vs intact relic, warframe.market price overlay, baro ki'teer ducats, warframe inventory scanner, warframe companion app windows, best relic to refine warframe
