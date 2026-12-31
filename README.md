<div align="center">

# Island Master (V10.0) · PMPiran
**An interactive educational simulation for Project Portfolio Management (PfMP)**

[فارسی](README.fa.md) · [Start / Choose Edition](https://mehdimoein-max.github.io/island-master/) · [Realistic](https://mehdimoein-max.github.io/island-master/real.html) · [Clash](https://mehdimoein-max.github.io/island-master/clash.html) · [Game](https://mehdimoein-max.github.io/island-master/game.html) · [Changelog](CHANGELOG.md)

</div>

## Choose your visual edition

All three editions run the **exact same Island Master V10.0 portfolio engine**, rules, balance, save/resume, and report exports — pick the visual style that fits your device and taste:

| Edition | Link | Style & Highlights |
| --- | --- | --- |
| **Start / Edition Selector** | [Open (`index.html`)](https://mehdimoein-max.github.io/island-master/) | Clean landing page letting players choose between all three visual editions (with shared auto-save detection). |
| **Realistic Edition** *(recommended)* | [Play (`real.html`)](https://mehdimoein-max.github.io/island-master/real.html) | Full-screen animated WebGL ocean with realistic 3D-rendered island and buildings (~1.5 MB, 100% offline). |
| **Clash Edition** | [Play (`clash.html`)](https://mehdimoein-max.github.io/island-master/clash.html) | Stylized, vibrant Clash-inspired 3D-rendered island and buildings on a full-screen WebGL ocean (~2.8 MB, 100% offline). |
| **Game Edition** *(lightweight)* | [Play (`game.html`)](https://mehdimoein-max.github.io/island-master/game.html) | Fast-loading, lightweight full-screen game edition (~0.88 MB, 100% offline) — ideal for older devices or low-bandwidth classrooms. |

## Overview

**Island Master** is a 4-year, single-file educational simulation designed for Project Portfolio Management (PfMP) workshops and self-study. Players manage a limited budget and annual construction capacity across an island, aligning projects with one of four strategic missions while navigating risk-weighted project challenges and annual macro events.

- **100% self-contained & offline-ready:** Every edition bundles HTML, CSS, JavaScript, graphics, and the embedded **Vazirmatn** font into a single standalone HTML file — no server, build step, or internet connection required.
- **Minimal full-screen interface:** Floating HUD, circular metric rings, bottom construction dock, interactive map pins, and a slide-over guide keep the island front and center on both desktop and mobile.
- **Interface language:** Currently **Persian (RTL)** with built-in Persian numeral formatting and deterministic scenario seeds for fair classroom competition.

## Core Portfolio Mechanics

| Mechanic | Educational Focus |
| --- | --- |
| **4 Strategic Missions** | Balanced Island, Economic Powerhouse, Living Paradise, and Green & Resilient Island — each with distinct weights, targets, and mandatory requirements. |
| **3 Difficulty Levels** | Easy, Medium, and Hard — simulator-tuned so difficulty progresses cleanly across all 12 strategy/level combinations. |
| **Mandatory Deadlines** | On-time delivery of mandatory requirements is strictly enforced for mission victory, reinforcing strategic alignment. |
| **Schedule Crashing** | Fast-track 18–36 month projects at launch or mid-construction by trading budget and capacity for time. |
| **Phased Delivery (Phase 1)** | Long projects (24–36 months) unlock 40% benefits and revenue at the exact 50% completion milestone. |
| **6-Month Tactical Upgrades** | Optimize completed assets in later years to close remaining strategic gaps. |
| **Portfolio Synergies** | Complementary assets (e.g., Solar + Factory, Water + Farm, School + Innovation Hub) unlock bonus value and revenue. |
| **Risk-Weighted Challenges** | Year-end project issues scale with project duration/complexity and present realistic scope, schedule, and cost trade-offs. |
| **Auto-Save & Exportable Report** | Crash-safe `localStorage` auto-save (including mid-turn challenges) plus downloadable `.txt` and print/PDF-ready `.html` reports. |

## Run Locally & Deploy

- **Play locally:** Download and open `index.html` (selector) or launch `real.html`, `clash.html`, or `game.html` directly in any modern browser.
- **Host on GitHub Pages:** Push this repository to GitHub and enable **Settings → Pages → Deploy from branch (`main` / `root`)**.

## Repository Map

- `index.html` — unified start & visual edition selector page.
- `real.html` — Island Master V10.0 · **Realistic Edition**.
- `clash.html` — Island Master V10.0 · **Clash Edition**.
- `game.html` — Island Master V10.0 · **Lightweight Game Edition**.
- [README (English)](README.md) · [راهنمای فارسی](README.fa.md).
- [Change history](CHANGELOG.md) · [تاریخچه تغییرات](CHANGELOG.fa.md).
- [Prioritized roadmap](docs/ROADMAP.md) · [نقشه راه فارسی](docs/ROADMAP.fa.md).
- `.nojekyll` — disables Jekyll processing for faster GitHub Pages deploys.

## Maintainer, Credits & License

- **Maintainer:** Mehdi Moein · [PMPiran](https://pmpiran.com/) · [LinkedIn](https://www.linkedin.com/in/mehdi-moein/) · [Instagram](https://www.instagram.com/pmpiran/) · [Telegram](https://t.me/PMPclub)
- **Font credit:** Embeds [Vazirmatn](https://github.com/rastikerdar/vazirmatn) by Saber Rastikerdar, licensed under the **SIL Open Font License 1.1 (OFL-1.1)**.
- **3D visual assets credit:** Realistic and Clash editions render and edit open Sketchfab 3D models licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (full per-model creator credits are listed inside the in-game guide).
- **Code license:** No open-source license has yet been assigned. Public visibility does not itself grant unrestricted reuse. Obtain maintainer approval until a license is chosen.
