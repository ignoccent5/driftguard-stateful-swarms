# DriftGuard — Multi-Quarter Filing Drift Report

**Repository:** https://github.com/ignoccent5/driftguard-stateful-swarms  
**Live Dashboard:** https://ignoccent5.github.io/driftguard-stateful-swarms/  
**Task Config:** `tasks/guidance_drift/task.json`  
**Status:** Illustrative baseline template (replace excerpt quotes with verified Q1–Q6 filing runs before final judging)

---

## Executive Summary

DriftGuard tracks sequential disclosures across six quarters (`Q1`–`Q6`) inside a provenance-linked blackboard model instead of relying on single-pass chat summaries. In the baseline sample below, four structural drift patterns are logged:

| ID | Category | Severity | Edge Type | Core Shift |
| :--- | :--- | :--- | :--- | :--- |
| `DRIFT-01` | Softened Guidance | High | `contradicts_entries` | Margin outlook moves from steady expansion to conditional defense |
| `DRIFT-02` | New Risk Hedges | High | `supersedes_entries` | Tariff and cross-border logistics caveats added to risk factors |
| `DRIFT-03` | Omitted Commitments | Medium | `addresses_signals` | Prior infrastructure spend-reduction target disappears |
| `DRIFT-04` | Cross-Document Gaps | Medium | `contradicts_entries` | Call commentary stays upbeat while MD&A flags renewal friction |

---

## Detailed Findings

### DRIFT-01 — Margin Guidance Shifted to Conditional
- **Category:** Softened Guidance | **Severity:** High
- **Sources:** `Q3 FY26 Filing (Outlook)` → `Q4 FY26 Filing (Outlook)`
- **Relationship Edge:** `contradicts_entries`
- **Previous Wording:** *"Operating margins are expected to expand steadily through FY27."*
- **Current Wording:** *"Operating margins may remain pressured depending on input cost volatility."*
- **Analyst Takeaway:** Headline revenue framing can stay intact while margin conviction erodes.

### DRIFT-02 — New Tariff & Supply-Chain Caveat
- **Category:** New Risk Hedges | **Severity:** High
- **Sources:** `Q2 FY26 Filing (Risk Factors)` → `Q3 FY26 Filing (Risk Factors)`
- **Relationship Edge:** `supersedes_entries`
- **Previous Wording:** *"Component sourcing remains diversified across regional suppliers with minimal disruption risk."*
- **Current Wording:** *"Recent tariff adjustments and cross-border logistics delays may adversely affect gross margins."*
- **Analyst Takeaway:** Replaces a low-friction sourcing assumption with an explicit cost-shock vector.

### DRIFT-03 — Prior Capex Efficiency Milestone Dropped
- **Category:** Omitted Commitments | **Severity:** Medium
- **Sources:** `Q1 FY26 Shareholder Letter` → `Q4 FY26 Shareholder Letter`
- **Relationship Edge:** `addresses_signals`
- **Previous Wording:** *"On track to reduce infrastructure spend as a percentage of revenue by 250 bps by year-end."*
- **Current Wording:** *"No mention of the 250 bps infrastructure spend reduction target."*
- **Analyst Takeaway:** Silent omissions are easy to miss in diff tools that only highlight inline edits.

### DRIFT-04 — Earnings Call Tone Diverges from Formal Filing
- **Category:** Cross-Document Gaps | **Severity:** Medium
- **Sources:** `Q4 FY26 Earnings Transcript` → `Q4 FY26 Filing (MD&A)`
- **Relationship Edge:** `contradicts_
