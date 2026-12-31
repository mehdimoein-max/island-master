# Changelog

## V10.0 Multi-Edition Release (2026-12-31)
- **Added Unified Edition Selector (`index.html`):** The main GitHub Pages URL now opens a fast, offline-ready launcher where players choose between Realistic (`real.html`), Clash (`clash.html`), and Lightweight Game (`game.html`), with automatic detection of shared `localStorage` saves.
- **Added Clash Edition (`clash.html`):** Stylized Clash-inspired 3D-rendered island & buildings on the full-screen WebGL ocean (~2.8 MB, 100% offline, CC BY 4.0 Sketchfab assets).
- **Added Lightweight Game Edition (`game.html`):** Fast-loading full-screen edition (~0.88 MB, 100% offline) ideal for older devices and low-bandwidth environments.
- **Updated Bilingual Docs:** Added an edition selector table and direct GitHub Pages links for all three editions in `README.md` and `README.fa.md`.

## V10.0 Realistic Visual Edition (2026-12-30)
- **Full-screen WebGL & 3D-rendered realistic island:** Replaced the static isometric SVG map with a full-screen animated WebGL ocean shader and realistic 3D-rendered island & building visuals (embedded offline as WebP, ~1.5 MB single file).
- **Minimal full-screen HUD:** Introduced floating HUD, circular metric rings, bottom dock, interactive map pins, compact action cards, and a slide-over guide (responsive for desktop and mobile).
- **In-game 3D asset credits:** Added CC BY 4.0 attribution list for the open Sketchfab 3D models inside the guide modal.
- **Engine continuity:** Preserves the complete Island Master V10.0 portfolio simulation engine, balance, mid-turn auto-save, and exportable reports.

## V10.0 (2026-12-28)
- **Mandatory deadlines enforced:** Late fulfillment of mandatory requirements no longer passes the mission victory gate and applies a fair score cap.
- **Exact Phase 1 timing (36-month projects):** Airport unlocks Phase 1 at month 18 (mid-Year 2) and earns prorated Phase 1 revenue for the remaining 6 months of that year.
- **Value-based upgrade & removal scoring:** `assessUpgrade` now accounts for Phase 1 works and reflects true strategic value added and opportunity cost; `assessRemove` properly deducts lost upgrade benefits.
- **Ethical PM trade-offs:** Replaced the "reduce safety testing" option in project challenges with a legitimate scope reduction trade-off.
- **Risk-weighted project challenges:** Year-end project challenge probability now scales with project duration/risk and difficulty level instead of triggering on every active project every year.
- **Mid-turn crash-safe auto-save:** `localStorage` now saves progress after every year-end scenario answer (preventing lost answers and reload retries).
- **Engine guards & shock clamping:** Added 48-month horizon and crash validation inside `commitBuild`, and clamped `S.shock` so metrics cannot accumulate invisible negative debt below 0.
- **Simulator re-balancing:** Tuned targets, level parameters, and core metrics across all 4 strategies × 3 levels for a smooth Easy → Medium → Hard progression.
- **Embedded offline font & Persian numerals:** Bundled Vazirmatn variable font (WOFF2) into both the game and exported HTML report; standardized Persian digit formatting and seed normalization.
- **Unified V10.0 versioning** across UI, exports, and reports.
