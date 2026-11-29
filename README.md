<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/pitchlens-logo-dark.svg">
  <img alt="Pitchlens — Every player, in focus." src="docs/brand/pitchlens-logo-light.svg" width="520">
</picture>

**Live scouting for Football Manager 27.** Search every player in your running save — free agents, transfer and loan
lists, expiring contracts, CA/PA, positions, preferred foot and full attributes — in a fast, modern web UI.

[Português](README.pt-BR.md) · [Technical notes](docs/TECHNICAL.md) · [Brand](docs/brand/README.md)

[![Download](https://img.shields.io/github/v/release/HerikR0drigues/pitchlens?label=download)](https://github.com/HerikR0drigues/pitchlens/releases/latest)
[![Tests](https://github.com/HerikR0drigues/pitchlens/actions/workflows/tests.yml/badge.svg)](https://github.com/HerikR0drigues/pitchlens/actions/workflows/tests.yml)
![Windows](https://img.shields.io/badge/platform-Windows-0078D6)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB)
![Dependencies](https://img.shields.io/badge/dependencies-none-success)
![License](https://img.shields.io/badge/license-MIT-8b5cf6)

![Pitchlens overview](docs/img/overview-dark.png)

</div>

## What it is

Pitchlens is a small local tool that **reads the memory of the running game** and shows every player of your current
save in a searchable table. It is in the spirit of classic scouting tools (Genie Scout, FM Scout), built from scratch,
open source and with **zero dependencies**: just Python and your browser.

- It **only reads** the game. It never writes to `fm.exe` or to your save file.
- Everything runs on **your PC** (`127.0.0.1`). No internet, no accounts, no telemetry.
- Data is always **live**: sign a player, advance a few days, click *Refresh from game*.

## Features

| | |
|---|---|
| ⚖️ **Compare players** | Put up to 3 players side by side — ratings, roles, wage, contract and every attribute, best value highlighted |
| 🟩 **Best XI** | Pick a club (or your shortlist) and a formation: the strongest line-up, backups and the weakest spots, with a *Find better* search for each |
| 📈 **Progress tracking** | CA/PA of your shortlisted and recently viewed players is recorded on every read, with a chart on the profile |
| ✎ **Notes** | Write notes on any player; they are searchable |
| 🧭 **Role ratings** | A 0–100 rating for 24 roles (winger, ball-playing defender, poacher…), best role for every player, filter and sort by role |
| 👯 **Similar players** | On every profile: the players with the closest attribute profile, with age, club and wage |
| 💵 **Estimated value** | A *Value (est.)* column next to the wage — Pitchlens' own estimate, since FM calculates the value on screen instead of storing it |
| 💰 **Wage, release clause, squad status** | In the table and on the profile, in £, €, $ or R$, per week or per month |
| 💸 **Good & cheap** | A *Cost* filter (free agent, pre-contract possible, listed for sale/loan, release clause) with wage and clause ceilings, and a *Good & cheap* list sorted by a score that mixes current ability and potential |
| 📋 **Ready-made lists** | Good & cheap, wonderkids, best free agents and players with a release clause |
| 🔁 **Loans** | Players on loan show where they are playing now (`Loan → Club`), with an *On loan now* filter; the best XI counts them for that club |
| 🤝 **Pre-contracts** | See who already signed for another club (`→ Club`, with the start date) and filter by it |
| 🖼️ **Player photos** | Uses your installed face pack automatically (initials when there is no photo) |
| 🔍 **Global search** | Typing a name or club searches every player in the save, whatever filters are on |
| 🔎 **Smart filters** | Competitions (pick several, e.g. Série C + Série D), continent (South America, Europe…), free agents, contract ending this season, transfer listed, loan listed, shortlist, nationality, sex, preferred foot |
| 📊 **Ability ranges with histograms** | CA, PA, growth margin (PA − CA) and age, each with a live distribution chart |
| ⚽ **Position picker** | Click positions on a pitch; choose *Natural*, *Accomplished* or *Unconvincing* familiarity |
| 🧾 **Player profile** | Radar of key areas, position map, preferred foot, all technical/mental/physical/goalkeeping and hidden attributes |
| ⭐ **Shortlist** | Star players and filter by them; saved in your browser |
| 📅 **In-game date** | Detected from the save, so ages and "contract ends this year" are always right |
| 🌗 **Dark & light themes** | Plus English / Português UI (auto-detected, switch any time) |
| 📤 **CSV export** | Export the filtered list (name, age, nation, club, contract) to Excel / Google Sheets |
| 🔗 **Direct links** | Every player has a link (`?p=<id>`) you can share or bookmark |

![Player profile](docs/img/player-dark.png)

| Best XI (with the weakest spots) | Compare players |
|---|---|
| ![Best XI](docs/img/best-xi.png) | ![Compare](docs/img/compare.png) |

![Role filter: wingers, sorted by role rating](docs/img/roles-light.png)

## Requirements

- **Windows 10/11**
- **Football Manager 27** (tested with the Steam version, build 27.0.x)
- **Python 3.10 or newer** — get it from [python.org](https://www.python.org/downloads/) or the Microsoft Store.
  No packages to install. If Python is missing, Pitchlens tells you and opens the download page.

## Getting started

1. Download **`Pitchlens-x.y.z.zip`** from the [latest release](https://github.com/HerikR0drigues/pitchlens/releases/latest) and extract the whole folder.
   (Or **Code → Download ZIP** / `git clone` for the development version.)
2. Open Football Manager 27 and **load your save**.
3. Double-click **`Pitchlens.exe`**.
4. Pitchlens opens in its own window, like any desktop app (no console, no browser).
   The first read of your save takes 15–35 seconds.
5. Click **Refresh from game** whenever you want fresh data. Closing the window closes Pitchlens.

On the first run Pitchlens also creates a **Pitchlens** shortcut on your Desktop and in the Start Menu. When a new
version is out, a green **New version** button appears in the top bar (Pitchlens only asks GitHub's public releases
page; nothing is downloaded or installed by itself).

> **"Windows protected your PC"?** Pitchlens.exe is small and not code-signed (its source is in
> [`launcher/`](launcher/Pitchlens.cs), and you can rebuild it with `launcher\build.bat`). Click
> **More info → Run anyway**. Windows only asks the first time.

The window uses **Microsoft Edge WebView2**, the web engine that already ships with Windows 10/11
(the `runtime/` folder holds Microsoft's small, signed WebView2 SDK files). Without it, Pitchlens opens in your
default browser instead.

<details>
<summary>Developer / terminal mode</summary>

- `py scout.py` — start the server and open it in your default browser.
- `py scout.py --no-browser --port 9000` — only start the server, on another port.
- `Pitchlens.pyw --server --port N` is what the window starts in the background (with `pythonw`, so no console).
- Logs of the desktop mode: `%LOCALAPPDATA%\Pitchlens\pitchlens.log`.

</details>

## Light theme, in Portuguese

![Light theme](docs/img/overview-light.png)

## How it works

The game keeps every player in memory as an object of the same C++ class. Pitchlens opens the `fm.exe` process with
read-only rights, finds all those objects through their *vtable* pointer and decodes the fields it needs (name,
ability, contract, positions, attributes…). The full method and the memory map are in
**[docs/TECHNICAL.md](docs/TECHNICAL.md)**.

## FAQ

**Is it safe for my save?** Yes. The process is opened with `PROCESS_VM_READ` only, so the tool cannot change the game.

**Does it work if my game is in another language?** Yes. Pitchlens reads numbers and IDs, not text, so any game
language works. Names of nations and clubs appear as the game stores them (in your game's language); everything
else (attributes, positions, menus) follows the Pitchlens language you pick (English or Portuguese).

**Does it work online / with mods?** It works with any single-player save, with or without database mods.

**A game update broke it.** The app tries to rediscover the player class automatically. If fields still look wrong,
please open an issue — [docs/TECHNICAL.md](docs/TECHNICAL.md) explains how to re-map them.

**Why are a couple of attributes 1 point off?** FM stores attributes on a 1–100 scale and the screen shows 1–20;
the rounding used here may differ by one point on a few values.

**Antivirus warning?** Reading another process's memory is what memory scanners do, so some antiviruses may flag it.
The source is fully open; read it before running if you prefer.

## Contributing

Issues and pull requests are welcome: new filters, translations (`web/i18n.js`), mapping more fields
(wages, values, reputation) or support for new game builds.

## Disclaimer

Pitchlens is an unofficial fan project. It is **not affiliated with, endorsed by or connected to Sports Interactive
or SEGA**. "Football Manager" is a trademark of Sports Interactive / SEGA. Use at your own risk.

## License

[MIT](LICENSE). `runtime/` contains Microsoft WebView2 SDK files redistributed under their own BSD-style license
([runtime/WebView2-LICENSE.txt](runtime/WebView2-LICENSE.txt)).
