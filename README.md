# DriftGuard

> **Stateful Multi-Quarter Filing Diff Engine built on Irys Stateful Swarms & Blackboard MCP**

**DriftGuard** turns sequential corporate earnings filings, shareholder letters, or policy documents into an auditable change log. Instead of relying on stateless one-shot summaries that smooth over subtle wording shifts, DriftGuard uses a persistent, provenance-tracked JSON blackboard so every observation, risk-factor rewrite, and cross-quarter contradiction stays linked to its exact source passage.

---

## Why DriftGuard?

- **Stateless AI smooths over drift.** When you summarize 6 quarters of filings in a single chat, models compress context and miss quiet edits—like softened demand language, newly conditional margin caveats, or dropped commitments.
- **Persistent state pays for understanding once.** Built on [Irys Stateful Swarms](https://github.com/dl1683/irys-stateful-swarms) and `@iqidis/blackboard-mcp`, findings accumulate in a typed, plain-JSON blackboard (`.blackboard/`) with zero hosted database required.
- **Auditable provenance.** Every flagged shift links back to its source document, section, and relationship (`supports_entries`, `contradicts_entries`, `supersedes_entries`, `addresses_signals`).

---

## What It Catches

| Drift Category | What Changes Across Quarters | Example Signal |
| :--- | :--- | :--- |
| **Softened Guidance** | Confident targets shift to conditional phrasing | *"on track to"* → *"subject to macro conditions"* |
| **New Risk Hedges** | Quietly inserted legal, supply-chain, or regulatory caveats | New appendix clause on tariff/FX exposure |
| **Omitted Commitments** | Prior-quarter milestones silently disappear | Previously tracked KPI dropped without explanation |
| **Cross-Document Gaps** | Press release narrative diverges from formal filing text | Optimistic transcript vs. cautious risk-factor section |

---

## 3-Command Quickstart

### Option A: Zero-Cost Start with Blackboard MCP (Claude Code / Codex)

Give your MCP-capable agent persistent, typed blackboard state in seconds—no extra API calls or database needed:

```bash
# 1. Add the Blackboard MCP server in your project root
claude mcp add blackboard -- npx @iqidis/blackboard-mcp

# 2. Drop sequential filings (Q1–Q6 PDFs/Markdown) into source_documents/
mkdir -p source_documents

# 3. Ask your agent to run the DriftGuard task and export an interactive HTML/Markdown report
