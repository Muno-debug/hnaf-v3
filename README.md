# HNAF v3 — Human Nexus Audit Framework

**A scored governance audit instrument for AI-assisted administrative decision systems in Zimbabwean public institutions.**

Live tool: HNAF v3.0 — initial public release (https://muno-debug.github.io/hnaf-v3/)

AI for Impact Challenge 2026 (AI4I) · POTRAZ · Track 4 — Deployment · Project #53 of 60 shortlisted
Team: **Munotidaishe Mantiziba** (team lead, framework owner) · Stanford Chimbunde · Ostern Fernando

---

## What it does

You run any AI-assisted decision-making system through five weighted accountability dimensions. HNAF returns a score out of 100, a risk-tiered verdict, a documented findings report and an exportable audit record.

| # | Dimension | Points |
|---|---|---|
| 1 | Human Override Capacity | 25 |
| 2 | Explainability & Transparency | 20 |
| 3 | Demographic Equity Testing | 20 |
| 4 | Appeal & Correction Mechanisms | 20 |
| 5 | Audit Trail & Accountability | 15 |

**Risk tiers** — the minimum score to deploy rises with the stakes:
`Tier 1` 80/100 (identity, liberty, healthcare, justice) · `Tier 2` 65/100 (financial services, employment, education access) · `Tier 3` 50/100 (general service delivery)

## Quantitative bias testing

The tool computes all three metrics from raw counts entered by the auditor:

- **Disparate Impact Ratio (DIR)** — four-fifths rule; flags below `0.80`
- **Statistical Parity Difference (SPD)** — flags absolute values above `0.10`
- **Local Language Parity (LLP)** — English vs Shona/Ndebele task success; flags gaps above `10` percentage points

A threshold breach is not an automatic failure. It is recorded as a mandatory documented finding requiring a time-bound mitigation plan — consistent with the proportionality standard in s.68 of the Constitution. For Tier 1 and Tier 2, an unresolved equity flag prevents the composite score reaching the tier minimum.

## Legal foundation

Every dimension traces to a Zimbabwean legal obligation, cited by section — not to an imported ethics framework.

- Constitution of Zimbabwe **s.51** — human dignity
- Constitution of Zimbabwe **s.68** — administrative justice; prompt written reasons
- Cyber and Data Protection Act **[Chapter 12:07] s.25** — rights over solely automated decisions
- Zimbabwe National AI Strategy 2026–2030, **Pillar 4** — algorithmic accountability, ethical AI, public trust

*Status: s.25(1) verified against the published Act text; ss.51 and 68 cross-checked against the official gazette. Final law-qualified sign-off is in progress and is disclosed as outstanding wherever a legal claim is made.*

## Architecture

Single-page application — HTML, CSS, vanilla JavaScript. **No server, no database, no runtime API calls, no build step, no dependencies.**

All processing is client-side. Audit content never leaves the auditor's device; GitHub Pages delivers the code only, one way. HNAF collects no citizen personal data — inputs are institutional descriptions and aggregate group counts. That is data sovereignty by architecture rather than by policy promise.

Scoring is **deterministic and rule-based by deliberate design**. A governance instrument whose own scoring could not be explained would fail the explainability standard it exists to enforce. Determinism also means there is no model to drift and nothing to retrain.

## Running it

**Hosted:** open the live URL in any modern browser. No login, no installation.
**Offline:** download `HNAF_v3.html` and open it from disk. Behaviour is identical; only the web fonts are unavailable, and the layout falls back cleanly.

### Safe test case

| Field | Value |
|---|---|
| System name | BSPZ Mutoko AI Resource Allocation Prioritisation Tool |
| Institution | Better Schools Programme Zimbabwe — Mutoko District Office |
| Sector | Education |
| Risk tier | Tier 2 (threshold 65/100) |
| Bias Calculator | comparison 12 approved of 40 · reference 18 approved of 40 |

Expected: DIR `0.67` and SPD `0.15`, both flagged.

## The audit record

Every completed audit exports as a single JSON object carrying the ruleset version (`hnaf_version`), the audit timestamp, the system and institution, tier and threshold, all five dimension scores, the sealed session log and the legal provisions applied. Because scoring is deterministic, any reviewer holding the record and the named version can recompute the result and verify it.

Naming convention: `HNAF_[Institution]_[System]_[YYYY-MM-DD].json`

## Pilot context

Better Schools Programme Zimbabwe (BSPZ), Mutoko District Office, Mashonaland East. A letter signed and stamped **23 July 2026** by the District Schools Inspector acknowledges the engagement and confirms willingness to participate in a formal scoping discussion regarding a potential pilot. It is **not** a formal partnership agreement and does not commit institutional resources — the letter states this on its face, and any formal pilot requires approval through the Ministry of Primary and Secondary Education.

## Versioning

Releases are tagged. The deployed page displays its version, and that version is written into every exported audit record — so an institution is judged against the ruleset that existed when it was audited, and a later rule change cannot retroactively invalidate a record.

Current release: **v3.0** (build 2026-07-29).

## Assets and licence

Original work of the HNAF team; no third-party framework dependencies at runtime. IBM Plex Mono / IBM Plex Sans under the SIL Open Font License, loaded from Google Fonts with local fallbacks. No API keys, tokens or credentials exist in this repository. Demonstration data is synthetic — no real personal or institutional data is included.

---

*HNAF is not competing with Zimbabwe's National AI Strategy. HNAF is what the strategy needs to work.*
