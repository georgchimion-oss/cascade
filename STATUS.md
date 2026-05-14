# Cascade — Status (paused 2026-05-14)

> Project paused pending Thomas Semanchik's response to the share. Resume when reply lands.

## Current state — v4 SHIPPED

- **Live:** https://cascade.georg.miami
- **Repo:** local only (GitHub repo creation was declined; can flip later via `gh repo create georgchimion-oss/cascade --public --source=. --push`)
- **Folder:** `portfolio/cascade/` (graduated from `lab/cascade/` on 2026-05-14)
- **Stack:** Static HTML / vanilla JS / NASA satellite jpegs. Rsync deploy to VPS, wildcard nginx, Let's Encrypt SSL.

## Dataset

- 57 US public companies × 3 scenarios (Strait of Hormuz, Suez/Red Sea, Taiwan Strait)
- Every row backed by a verbatim SEC 10-K excerpt with a deep link to EDGAR
- Scoring: tri-axis (geographic / commodity / concentration, 0–3 each) → composite (0–9) + confidence tier
- Impact-type tag per row: SUPPLY_CHAIN / LOGISTICS / REGIONAL_OPS / MARKET_DEP

### Suez ranking is intuition-aligned
After v3 fix: AMZN #1, WMT #2, BBY #3 (biggest US importers at top). Earlier v2 had Best Buy at #1 due to disclosure-explicitness bias — corrected.

## Visual treatment (v4)

Dropped in via Claude Design handoff folder. Maritime war-room theme:
- Deep navy + signal-cyan + amber + crimson severity temperature
- Real NASA satellite imagery (MODIS Terra true-color + VIIRS Black Marble night lights) as scenario hero backgrounds
- Animated SVG vessel routes + chokepoint pulses + target reticles
- Tactical chrome (`OPS · 2026.05.13`, `§ 01` numbered sections, monospace data)
- Composite-score cells heat-shift cyan → amber → crimson as exposure grows

## What was sent to Thomas

> Draft message (Version A — exploratory) recommended. Includes the cascade.georg.miami URL, three scenarios description, methodology page link, free-vs-paid data inventory, honest framing that this is a static POC of the data approach (v2 would be live event input + Claude-driven NLP).

## Resume points (when Thomas replies)

### If Thomas wants v2 (live event input)
- Add input field on landing: "Describe the event"
- Pipeline: Claude reads event → infers affected regions + commodities → EDGAR full-text search → fetches matching 10-Ks → extracts verbatim risk language → scores and ranks → renders into existing UI
- ~1–2 days of focused work; data + UI infrastructure already exist
- Reserve in v2: GDELT 2.0 real-time event feed + ImportYeti tier-1 supplier validation + AISStream.io vessel-density overlay

### If Thomas wants more scenarios
- Easy adds: Panama Canal (drought/transit-fee), Bab-el-Mandeb (sub-scenario of Suez, could split), Bosphorus (Russia/Ukraine grain)
- Each scenario = ~10-15 new EDGAR full-text searches + hand-curate ~10-15 companies
- ~3-4 hours per scenario

### If Thomas wants a custom company list
- He picks tickers → we pull their 10-Ks → re-score against existing scenarios
- Pipeline already exists in `_backup/cascade-edgar/` (build_v2.py)

### If Thomas wants commercial / monetization
- Reserve flagged: paid tools to displace are Bloomberg SPLC, Sayari Graph, Panjiva, Lloyd's List Maritime
- The free-vs-paid moat is documented in PRD.md §4 + METHODOLOGY.md

## Known issues / follow-ups

- None blocking. Site is production-quality.
- Two excerpts (DK, XOM) were hand-patched after the strict extractor rejected them — see commit `v4: maritime war-room redesign`.
- GitHub repo not created. Slash-command to create: `gh repo create georgchimion-oss/cascade --public --source=. --push`
- v1 dataset is a 2026-05-13 snapshot. To refresh: re-run `_backup/cascade-edgar/build_v2.py` against new filings.

## Memory rule added this engagement

`feedback_semantic_test_data_outputs.md` — when shipping a data-driven artifact, grade each row against the user's actual question before declaring done. Visual QA proves pixels, not meaning.

## File map

```
portfolio/cascade/
├── STATUS.md             ← this file
├── PRD.md                ← comprehensive product requirements
├── METHODOLOGY.md        ← data sources + scoring rubric
├── README.md             ← short readme
├── CLAUDE.md             ← project context for Claude
├── index.html            ← landing page
├── scenario.html         ← per-scenario detail (?id=hormuz|suez|taiwan)
├── methodology.html      ← methodology page
├── assets/
│   ├── style.css         ← maritime war-room theme
│   └── sat/              ← 5 NASA satellite jpegs
├── data/
│   ├── scenarios.json
│   ├── companies.json
│   └── exposure-matrix.json
├── screenshots/          ← v3 + v4 evolution
└── _backup/              ← old versions + Claude Design handoff archive
```
