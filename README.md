<div align="center">

# Island Master (V10.0) · PMPiran
**An interactive educational simulation for Project Portfolio Management (PfMP)**

[فارسی](README.fa.md) · [Play Online](https://mehdimoein-max.github.io/island-master/) · [Changelog](CHANGELOG.md)

</div>

## Overview

**Island Master** is a 4-year, single-file educational simulation designed for Project Portfolio Management (PfMP) workshops and self-study. Players manage a limited budget and annual construction capacity across an island, aligning projects with one of four strategic missions while navigating risk-weighted project challenges and annual macro events.

- **100% self-contained & offline-ready:** HTML, CSS, JavaScript, isometric SVG map, and the embedded **Vazirmatn** font are all bundled into a single `index.html` file — no server, build step, or internet connection required.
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

- **Play locally:** Open `index.html` directly in any modern browser.
- **Host on GitHub Pages:** Push this repository to GitHub and enable **Settings → Pages → Deploy from branch (`main` / `root`)**.

## Repository Map

- `index.html` — complete self-contained Island Master V10.0 simulation.
- [README (English)](README.md) · [راهنمای فارسی](README.fa.md).
- [Change history](CHANGELOG.md) · [تاریخچه تغییرات](CHANGELOG.fa.md).
- [Prioritized roadmap](docs/ROADMAP.md) · [نقشه راه فارسی](docs/ROADMAP.fa.md).
- `.nojekyll` — disables Jekyll processing for faster GitHub Pages deploys.

## Maintainer, Credits & License

- **Maintainer:** Mehdi Moein · [PMPiran](https://pmpiran.com/) · [LinkedIn](https://www.linkedin.com/in/mehdi-moein/) · [Instagram](https://www.instagram.com/pmpiran/) · [Telegram](https://t.me/PMPclub)
- **Font credit:** Embeds [Vazirmatn](https://github.com/rastikerdar/vazirmatn) by Saber Rastikerdar, licensed under the **SIL Open Font License 1.1 (OFL-1.1)**.
- **Code license:** No open-source license has yet been assigned. Public visibility does not itself grant unrestricted reuse. Obtain maintainer approval until a license is chosen.
