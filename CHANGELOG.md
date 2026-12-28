# Changelog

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
