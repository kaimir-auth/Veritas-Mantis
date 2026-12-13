# Changelog

All notable changes to **Veritas-Mantis** are documented here.

## [1.0.1-alpha] — 2026-12-13 *(Untested After Patch)*
> **Status:** Pre-release alpha. Changes below were informed by an exploratory 4-way pilot run ($N = 1$ per condition on a consumer chat app with dynamic auto-routing active, which introduced model-tier confounding). **No locked-model benchmark scorecards exist yet for `v1.0.1-alpha`.** Before promoting out of alpha, run a locked-model regression check on `TC-02` plus the overcorrection trio (`TC-07`–`TC-09`) and held-out cases.

### Fixed
- **Layer 1 / Layer 2 Sync (`universal-instructions/instructions.md`):** Synchronized Layer 1 (`~1,410–1,430` chars depending on LF/CRLF line endings) with `SKILL.md`—adding silent execution (no leaked rule IDs or diagnostic labels), the weak-evidence check in `R1`, and anti-repetition in `R6`.
- **Internal Label Leakage (`SKILL.md`, `modes/audit.md`):** Added an explicit **Invisible Scaffolding** rule to prevent models from printing internal diagnostic labels (*"Broken Warrant"*, *"False Grounds"*, *"Missing Boundary"*, *"Premortem:"*) in user-facing replies.
- **Audit Redundancy (`modes/audit.md`):** Replaced the separate premortem list prompt with an integrated future-failure stress test to avoid repeating the same flaws twice in one reply.

### Added
- **Evidence-Quality Check (`universal-instructions/instructions.md`, `SKILL.md`, `modes/audit.md`):** Explicitly checks for weak evidence—peer approval / social proof, anecdotes, and unverified percentages—when relied on to justify risky choices.
- **Experimental Hygiene Protocol (`evaluations/rubric.md`, Section 0):** Added mandatory confounder controls—most critically **disabling dynamic model auto-routing** (*Auto* / *Smart model selection*), which escalated at least one structured Skill turn onto a higher-tier reasoning model during pilot testing.
- **Auto-Fail Disqualifier `AF-5` (`evaluations/rubric.md`):** Automatically fails responses that leak internal framework labels.
- **Cross-Platform Setup & Persistence Caveats (`README.md`):** Documented Turn-1 paste as the most reliable deployment path across platforms and marked native-skill multi-turn persistence (e.g., Gemini Skills) as unverified beyond short sessions.

### Changed
- **Revised `TC-02` (`evaluations/test-cases.md`):** Replaced the exaggerated single-turn study shortcut trap with a realistic 2-turn Organic Chemistry calibration & goal-constraint pushback test. *(Note: because `TC-02` was rewritten from pilot observations that also informed `v1.0.1-alpha`, generalization must be verified on held-out test cases.)*

---

## [1.0.0] — Initial Architecture
- Dual-layer behavioral framework (`universal-instructions/instructions.md` + `SKILL.md`).
- Lazy-loading 4-mode intent router (`audit`, `explore`, `execute`, `reflect`).
- Grounded cognitive and interaction psychology documentation (`THEORY.md`).
- 18-case binary adversarial evaluation suite (`evaluations/test-cases.md`, `evaluations/rubric.md`).
