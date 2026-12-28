# Prioritized Roadmap · Island Master

This document captures planned improvements and feature ideas to consider after **V10.0**.

---

## Priority 1 — Bilingual Support & UX Polish (Target: V11)

- **Full Bilingual Interface (Persian / English):** Add complete English localization alongside Persian with instant RTL/LTR switching without reload (matching the `poker` repository pattern), browser-saved language preference, and localized events, challenges, and exported reports.
- **More Minimal Default UI:** Show only the map, 5 core metrics, and End Year button by default, tucking secondary panels (timeline, synergies, decision log) into an expandable details view.
- **Same-Year Undo:** Allow canceling a newly started build within the current year before ending the turn without the 60% sunk-cost penalty.
- **Pre-Turn Cash Forecast:** Display projected end-of-year cash and shortfall warnings before confirming "End Year".
- **Facilitator Guide & Sample Scenario:** Add an instructor guide and a ready-to-run classroom scenario for PfMP workshops.

---

## Priority 2 — Deeper Portfolio Management Features (Target: V12)

- **Portfolio Option Comparison:** Compare 2–3 candidate portfolios side by side (value, cost, risk) before committing.
- **Dedicated Portfolio View:** Standalone dashboard showing project status, budget commitments, benefit realization %, and selection/termination rationale.
- **Baseline vs. Actual Tracking:** Record schedule/cost baselines, actuals, and variances in the final report, and keep completed upgrades visible in the Gantt timeline history.
- **Strategic Pivot (Advanced Mode):** Allow re-evaluating strategy after a major shock in Hard mode while keeping strategy fixed in Easy/Medium.
- **Explicit Game Modes:** Separate Tutorial (guided Year 1), Classic, and Exam/Challenge mode (hiding per-move decision quality scores until the end).
- **Expanded Event Pool:** Grow annual macro events from 6 to 10–12 for higher replayability.

---

## Priority 3 — Architecture, Automated QA & Competition (Long-Term)

- **Modular Codebase:** Separate game engine, project data, and UI modules while keeping a single-file offline build output for distribution.
- **Automated Browser QA & CI:** Add Playwright smoke tests (desktop, mobile, keyboard navigation, and PDF report print) on GitHub Actions.
- **Verified Classroom Leaderboards:** Explore lightweight backend or verifiable report tokens (binding seed, level, mission, and version) if official rankings are needed.
- **License Selection:** Finalize code licensing terms.
