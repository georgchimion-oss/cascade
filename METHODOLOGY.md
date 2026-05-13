# Methodology

> How Cascade maps a global event to public-company exposure, what data feeds the answer, and what the POC deliberately doesn't try to do.

---

## 1. The pipeline (v1)

```
Scenario definition          (hand-authored: 3 maritime chokepoints)
        ↓
Corpus selection             (EDGAR full-text search + curated S&P-100 names)
        ↓
Filing retrieval             (SEC EDGAR REST API — most recent 10-K per company)
        ↓
Keyword & language extraction (verbatim excerpts; sentence-window extraction)
        ↓
Three-dimensional scoring     (geographic / commodity / concentration, 0–3 each)
        ↓
Composite + confidence tier   (0–9 sum; explicit / implicit / inferred)
        ↓
Static render                 (cascade.georg.miami)
```

Every step in v1 is hand-curated. v2 replaces the hand-curation with Claude-driven NLP extraction.

---

## 2. Scoring rubric

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Geographic exposure** | No regional mention | Region implied via broader geography | Region named in segment data or general risk language | Region named explicitly in 10-K Item 1A or Item 7 |
| **Commodity exposure** | No commodity dependency | Generic commodity exposure | Specific commodity transits the chokepoint | Critical / single-commodity dependency on chokepoint flow |
| **Concentration / single-source** | No concentration disclosed | General supplier-concentration language | Specific supplier or supplier region named | Disclosed single-source dependency or material concentration risk |

**Composite score** = geographic + commodity + concentration (0–9).

### Confidence tiers

- **Explicit** — The 10-K names the specific region, chokepoint, or supplier by name and describes the dependency. Highest evidence quality.
- **Implicit** — The 10-K names a region or product class that *includes* the chokepoint but does not call it out by name. Medium confidence.
- **Inferred** — The score relies on industry context plus a thin disclosure. Lowest confidence — flagged in the UI.

### A worked example

**Par Pacific Holdings (PARR), 2025 10-K:**

> "The Russia-Ukraine war, the Israel-Palestine conflict, the political activity in Venezuela, Houthi-related disruptions in the Red Sea, and tensions involving Iran and the Strait of Hormuz have all continued to disrupt global trade patterns, increase crude oil price volatility, and, at times, increase freight costs and delivery times."

- Geographic = 3 (names Iran + Strait of Hormuz explicitly)
- Commodity = 3 (crude oil — exactly what transits the chokepoint)
- Concentration = 2 (refining is single-source dependent on crude feedstock supply)
- **Composite = 8**, **Confidence = Explicit**

By contrast, ExxonMobil's 2025 10-K does not use the phrase "Strait of Hormuz" anywhere. Its Middle East presence is described through Saudi-joint-venture segment data plus general "geopolitical" risk-factor language. That earns implicit confidence at the same geographic level — a different evidence quality despite higher absolute exposure.

This contrast is the most important insight from the v1 corpus.

---

## 3. Data sources used in v1

### SEC EDGAR REST API — `https://data.sec.gov/`

- No API key. Required `User-Agent` header: `Name email@domain.com`. Rate limit: 10 req/sec.
- Used endpoints:
  - `submissions/CIK{padded-CIK}.json` → recent filings index
  - Filing landing pages → primary 10-K document
- Every excerpt in the v1 dataset is pulled directly from `https://www.sec.gov/Archives/edgar/data/...`.

### EDGAR Full-Text Search — `https://efts.sec.gov/LATEST/search-index?q=...&forms=10-K`

- Used to identify the candidate corpus per scenario.
- Search queries used:
  - Hormuz: `"Strait of Hormuz"` (110 hits across 2024–2026)
  - Suez/Red Sea: `"Red Sea" "Suez"`
  - Taiwan: `"Taiwan" "single source"`

### Geographic context

- **UN Comtrade** — `https://comtradeapi.un.org/data/v1/` — used for commodity trade-flow context in scenario writeups (not surfaced per-company in v1).
- **US Census USA Trade Online** — referenced for HS-code import flows.

### Visual material

- **Copernicus Sentinel-2** imagery is cited in this page for illustrative chokepoint snapshots. v1 ships with static SVG geometry only — full satellite tiles deferred to v2.

---

## 4. Data sources NOT used in v1

| Source | Why deferred | Reserved for |
|---|---|---|
| **GDELT 2.0** | Real-time triggering not needed for static demo | v2 — "live event → scenario auto-fire" |
| **ImportYeti** | Scraping introduces fragility; rate-limited for free | v2/v3 — tier-1 supplier validation |
| **AISStream.io** | Real-time AIS not needed for cached scenarios | v3 — chokepoint vessel-density overlay |
| **ACLED** | Registration barrier; weekly cadence | v2 — geopolitical violence overlay |
| **NOAA historical AIS** | Useful for backtesting only | v3 — historical disruption screenshots |
| **GLEIF LEI** | Entity resolution not needed at v1 scale (~30 names) | v2 — entity disambiguation across 500+ filers |
| **Wikidata SPARQL** | Sparse for non-US subsidiaries | v2 — foreign-supplier graph expansion |
| **Bloomberg SPLC / FactSet SCR / Sayari / Panjiva** | Paid; the moat | Never matched in v1 — Cascade deliberately stops at the free-data ceiling |

---

## 5. The Reg S-K caveat

In 2020, SEC Regulation S-K Item 101(c) was modernized away from a prescriptive "name your principal suppliers" rule toward a **principles-based materiality standard**.

The practical effect for Cascade:

- Some public companies that *would have* disclosed supplier identity under the old rule are now legally permitted to stay silent.
- Risk-factor disclosures (Item 1A) and MD&A (Item 7) remain the practical homes for chokepoint language — but it is unstructured prose, not tagged data.
- **No XBRL concept tags supplier identity.** Supplier extraction is fundamentally an NLP problem.

This shift is exactly why Cascade names the dimensions of *what's disclosed vs. what's hidden* as a feature rather than a footnote.

---

## 6. Known limitations

1. **Coverage is shallow.** v1 has 30 companies. Full-S&P-500 coverage would require automated extraction.
2. **No tier-2 or tier-3 visibility.** If a public company's tier-1 supplier is a private foreign manufacturer dependent on a chokepoint, that chain is invisible in EDGAR.
3. **Historical bias.** Filings reflect *what management chose to disclose at the time of filing*. Companies that survived prior disruptions disclose differently than those that didn't.
4. **EDGAR full-text search has recall gaps** for image-based PDFs and older filings.
5. **Maritime chokepoints are easier to model than non-maritime risks.** A semiconductor shortage triggered by a Taiwan earthquake is well-captured; an undersea-cable cut affecting fintech infrastructure is harder.
6. **Survivorship bias in companies named.** Companies failing under prior disruption stop filing — the surviving disclosures may understate true historical exposure.

---

## 7. What changes in v2

| Aspect | v1 (now) | v2 (proposed) |
|---|---|---|
| Corpus | 30 hand-picked | Full S&P 500 (~500 filings) |
| Extraction | Hand-curated quotes | Claude-driven NLP over EDGAR full-text |
| Scoring | Hand-assigned 0–3 per dimension | Claude scoring + human review checkpoints |
| Trigger | Pre-built scenarios | Live GDELT event detection → auto-scenario |
| Visualization | Static SVG map | AISStream.io vessel-density overlay + Sentinel-1 SAR for active disruption |
| Output | Static HTML | Static HTML + email/Slack alerts when watched scenario triggers |

---

## 8. Reproducibility

Every excerpt in `data/companies.json` includes:

- `cik` — SEC central index key
- `filing_url` — direct deep link to the document on SEC.gov
- `filing_date` — when the 10-K was filed
- `excerpts[scenario].excerpt` — verbatim quote
- `excerpts[scenario].keyword` — the keyword that triggered the extraction

To reproduce a quote: fetch the `filing_url`, search for the `keyword`, find the surrounding paragraph. Every claim in Cascade is traceable back to a public SEC filing.

---

## 9. Disclaimers

- **Not investment advice.** Cascade is a research/journalism tool, not a portfolio-construction signal.
- **Data current as of 2026-05-13.** Filings will update; this static snapshot will not.
- **No warranty.** Best-effort accuracy; users should always verify against the linked source.
