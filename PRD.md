# Cascade — Product Requirements Document

> **Status:** v1 POC — written 2026-05-13
> **One-liner:** When the world breaks, whose supply chain breaks with it?
> **Live:** https://cascade.georg.miami
> **Origin:** Conversation with Thomas Semanchik, 2026-05-13

---

## 1. Problem Statement

When a major global event happens — an Iran/Hormuz escalation, a Suez Canal blockage, a Taiwan Strait incident — investors, journalists, and operators all ask the same question within hours:

> "Whose supply chain just broke?"

The answer is somewhere in the union of:
- 10-K and 10-Q risk-factor disclosures
- Bills of lading and customs records
- Ship manifests and AIS positions
- Satellite imagery of ports and factories
- Trade-flow statistics
- Geopolitical event feeds

…but **no free, public, auditable tool stitches these together**. The expensive answer — Bloomberg SPLC, FactSet Supply Chain Relationships, Sayari Graph, Panjiva — runs five to six figures a year and is gated behind enterprise contracts.

Cascade is a POC that asks: **how much of that answer can you actually build with zero dollars and only free public data?**

The honest answer turns out to be "more than you'd think for tier-1, almost nothing for tier-2 and below" — and that gap is itself a key insight.

---

## 2. Primary User & Use Case

**Primary user:** a curious analyst, journalist, operator, or policy researcher who:
- Has just seen a breaking news event in a chokepoint region
- Wants to know which large US public companies are exposed
- Wants the answer in under 60 seconds, with linked SEC-filing evidence
- Doesn't have access to paid intelligence platforms

**Use case walkthrough:**

> "Iran just escalated against shipping in the Strait of Hormuz. I'm writing a piece due tomorrow. Which S&P 100 companies have material disclosed exposure to that chokepoint, and what exactly did they tell investors about it?"

Cascade answers that question by:
1. Showing a ranked list of companies with composite exposure scores
2. For each company, showing the exact quoted language from their 10-K risk factor disclosure
3. Deep-linking to the SEC filing itself, so the user can verify and quote
4. Being transparent about what's *not* captured (tier-2 suppliers, private companies, China customs data)

**Secondary use:** an enterprise risk team using this as a free-tier shadow to validate (or pressure-test) what their paid intelligence vendor is telling them.

---

## 3. Scope — v1 (locked)

### What ships in v1

A static single-page-app demonstrator at `cascade.georg.miami` with three pre-built scenarios:

| Scenario | Region | Affected Commodities | Why It Matters |
|---|---|---|---|
| **Strait of Hormuz Disruption** | Persian Gulf / Iran | Crude oil, LNG, refined products, petrochemicals | ~20% of global oil and ~20% of global LNG transit this 21-nm-wide chokepoint |
| **Suez / Bab-el-Mandeb Closure** | Red Sea / Egypt | Container freight, finished goods, vehicles, ag commodities | ~12% of global trade by value; Asia→Europe lifeline |
| **Taiwan Strait Blockade** | East Asia | Semiconductors, advanced packaging, ICT | TSMC fabs >60% of global foundry revenue, >90% of leading-edge nodes |

Each scenario surfaces **10–15 large US public companies** with:
- A composite exposure score (0–9)
- A confidence tier (explicit / implicit / inferred)
- Verbatim SEC filing excerpts as evidence
- A deep link to the actual EDGAR filing

### What does NOT ship in v1 (non-goals, documented for honesty)

- **No live data ingestion.** Scoring is hand-curated from EDGAR filings as of 2026-05-13.
- **No backend.** Static HTML + JSON + vanilla JS.
- **No automated NLP.** Risk-factor extracts were pulled by hand from EDGAR full-text search for v1.
- **No tier-2 or tier-3 supplier graph.** Cascade can see what a company *discloses*. It cannot see what their suppliers' suppliers depend on.
- **No vessel tracking visualization** (mentioned only in methodology).
- **No commercial path** in this document — pure POC framing.
- **No private companies.** Coverage is restricted to public filers.
- **No real-time event monitor.** GDELT integration is reserved for v2.

---

## 4. Data Sources — The Real Answer to Thomas's Question

This section is the comprehensive inventory Thomas asked for. Each source has: URL, access pattern, what it provides, cost, what gap it fills, and notes on v1 use.

### 4.1 SEC EDGAR (the spine of v1)

**SEC EDGAR REST API** — `https://data.sec.gov/`
- **Access:** No API key. 10 req/sec rate limit. Required header: `User-Agent: Name email@domain.com`.
- **Key endpoints:**
  - `submissions/CIK{10-digit-padded}.json` — filing index for a company
  - `api/xbrl/companyfacts/CIK{CIK}.json` — all XBRL-tagged facts
  - `api/xbrl/companyconcept/CIK{CIK}/us-gaap/{Concept}.json` — single XBRL concept
- **Provides:** Authoritative financial filings (10-K, 10-Q, 8-K, Exhibit 21, etc.)
- **Cost:** Free.
- **Gap filled:** Ground truth for what a company has formally disclosed.
- **v1 use:** Source for every risk-factor excerpt in the dataset.

**EDGAR Full-Text Search** — `https://efts.sec.gov/LATEST/search-index?q=...&forms=10-K`
- **Access:** No key. Returns JSON of matching filings with text snippets.
- **Provides:** Search across the full text of 10-K (and other) filings — find every company that mentions "Strait of Hormuz", "Taiwan", "single source", etc.
- **Cost:** Free.
- **v1 use:** Used to identify the ~50-company corpus across the three scenarios.

**SEC Exhibit 21 (Subsidiaries of the Registrant)**
- **Access:** Filed annually with 10-K. Pull via EDGAR submissions index.
- **Provides:** Corporate tree for every US public company — parent → subsidiary, with country of formation.
- **Cost:** Free.
- **Gap filled:** Lets you map a US-listed ticker to all its global operating entities.
- **v1 use:** Used selectively to validate which companies have entities in affected regions.

#### ⚠️ A regulatory note worth highlighting

Pre-2020, SEC Regulation S-K Item 101(c) prescriptively required disclosure of "principal suppliers." The **2020 SEC Modernization** rule replaced this with a **principles-based materiality standard**. Translation: post-2020 10-Ks disclose only what is "material to understanding the business," and the prescriptive supplier-listing rule is gone.

**This matters for Cascade because:**
- Apple still names Foxconn-class concentration because the materiality threshold catches them. But many companies whose supplier concentration *would* have been disclosed under the old rule are now legally permitted to stay silent.
- Item 1A (Risk Factors) and Item 7 (MD&A) remain the practical homes for chokepoint and concentration language — but it's narrative prose, not structured tables.
- **No XBRL concept exists for "suppliers."** XBRL tags every revenue and segment number but does not tag supplier identity. Supplier extraction is fundamentally an NLP problem.

This regulatory shift is itself the strongest argument for tools like Cascade.

### 4.2 Ship tracking and AIS data

**AISStream.io** — `https://aisstream.io/`
- **Access:** Free WebSocket firehose of global AIS positions. Email signup required.
- **Provides:** Real-time vessel positions, MMSI, IMO, vessel type, heading, speed.
- **Cost:** Free.
- **Gap filled:** Live "where are the ships right now" data.
- **v1 use:** Not used. Reserved for v2 as the real-time disruption-detection trigger.

**NOAA / marinecadastre.gov**
- **Access:** Free historical bulk download of US AIS, going back to 2009. Daily zip files.
- **Provides:** Historical AIS for backtesting "what was at Port of Houston on 2024-03-26?"
- **Cost:** Free.
- **v1 use:** Cited in methodology page for historical screenshots only.

**AISHub** — `https://www.aishub.net/api`
- **Access:** Free, but you must contribute your own AIS receiver to get API access.
- **Cost:** Free with hardware contribution.
- **v1 use:** Not used. Hardware barrier disqualifies it for a desk-bound POC.

**MarineTraffic / VesselFinder APIs**
- **Access:** Paid. Free tiers are marketing — anything useful (port-call history, voyage history) is paywalled.
- **Cost:** $200–$2,000/month typical.
- **v1 use:** Not used. Documented as the next-tier upgrade.

**Lloyd's List Intelligence / S&P Global Maritime / Kpler**
- **Access:** Enterprise contracts.
- **Cost:** Five to six figures annually.
- **What you'd get:** Cargo-level intelligence, vessel ownership tracing, shadow-fleet detection, port-call analytics.
- **v1 use:** Documented as moat for paid commercial tools — explicitly not replicated.

### 4.3 Port, customs, and bills of lading

**Bills of lading are public under US law** at the ocean-cargo level (CBP vessel manifests). Importers can request confidentiality, but most do not. Internal CBP systems (ACE) are not offered as a public bulk feed; CBP releases manifest data to licensed bulk subscribers (Descartes, S&P/Panjiva, ImportGenius), who resell.

**ImportYeti** — `https://www.importyeti.com/`
- **Access:** Free web tier with usable search across US ocean imports. No proper API but scrapable.
- **Provides:** Importer ↔ foreign supplier pairs for US ocean shipments.
- **Cost:** Free (web tier).
- **Gap filled:** The closest free approximation of "who actually ships from where to whom."
- **v1 use:** Not directly integrated. Cited as the killer v2 feature for tier-1 supplier validation.

**ImportGenius / Panjiva / Descartes Datamyne**
- **Access:** Paid APIs.
- **Cost:** $300–thousands/month per seat.
- **v1 use:** Not used. Documented as the commercial alternative.

> ⚠️ **What's NOT public:** Air, truck, and rail manifests are not public records. China customs data is not publicly accessible at the granular level. The Cascade POC cannot see these.

### 4.4 Satellite imagery

**Copernicus Data Space Ecosystem** — `https://dataspace.copernicus.eu/`
- **Access:** Free with registration. STAC catalog + Sentinel Hub Process API.
- **Provides:** Sentinel-2 optical (10m, 5-day revisit) and Sentinel-1 SAR (cloud-penetrating, works at night).
- **Cost:** Free.
- **Gap filled:** Visual confirmation of disruption events — port congestion, vessel queues, factory damage.
- **v1 use:** Used for one or two illustrative stills on the methodology page.

**USGS EarthExplorer / Landsat 8-9** — `https://earthexplorer.usgs.gov/`
- **Access:** Free.
- **Provides:** 30m optical, 16-day revisit. Long historical baseline back to 1972.
- **Cost:** Free.

**NASA Earthdata + HLS (Harmonized Landsat-Sentinel)** — `https://www.earthdata.nasa.gov/data/projects/hls`
- **Access:** Free.
- **Provides:** Analysis-ready 30m product with ~1.6-day revisit.

**AWS Open Data registry** — `https://registry.opendata.aws/`
- Sentinel-2 and Landsat mirrored in S3 (free egress within AWS).

**Planet Labs / Maxar**
- **Access:** Paid. Planet has a research/NICFI free tier limited to tropical forests.
- **Cost:** Enterprise contracts.
- **v1 use:** Not used.

### 4.5 Trade and commodities

**UN Comtrade** — `https://comtradeapi.un.org/data/v1/`
- **Access:** Free with registration (500 calls/day at 100k records each; anonymous tier 1 req/sec at 500 records).
- **Provides:** HS-code-level bilateral trade flows. Country A → Country B → product → value/volume.
- **Cost:** Free.
- **Gap filled:** Second-order exposure mapping — "Iran exports X to country Y, which exports Z to these US companies."
- **v1 use:** Used in scenario writeups for commodity flow context.

**US Census USA Trade Online / Census API** — `https://api.census.gov/data/timeseries/intltrade/`
- **Access:** Free with API key.
- **Provides:** Monthly US imports/exports by HS code and port of entry.
- **Cost:** Free.
- **v1 use:** Cited in methodology page.

**Bureau of Labor Statistics (BLS)** — `https://api.bls.gov/publicAPI/v2/`
- **Provides:** Producer Price Index, import/export price indices.
- **Cost:** Free.

**World Bank Open Data** — `https://api.worldbank.org/v2/`
- **Provides:** ~16,000 country-level indicators.
- **Cost:** Free, no key.

**WTO Stats**
- **Provides:** Tariff and trade-policy data.
- **Cost:** Free.

### 4.6 Geopolitical event feeds

**GDELT 2.0** — `https://www.gdeltproject.org/data.html`
- **Access:** Free, no API key. CSV downloads every 15 minutes; BigQuery `gdelt-bq.public_data`; HTTP API for filtering.
- **Provides:** Event database (date, actors, location, event code, tone) + GKG (Global Knowledge Graph of entities, themes, tone).
- **Cost:** Free.
- **Gap filled:** The trigger signal — what events occurred where, when.
- **v1 use:** Cited as the v2 real-time trigger. v1 uses GDELT only for historical scenario context.

**ACLED (Armed Conflict Location & Event Data)** — `https://acleddata.com/`
- **Access:** Free for academic/non-commercial after registration.
- **Provides:** Verified political-violence and protest events. Higher signal-to-noise than GDELT but slower (weekly update).
- **Cost:** Free (non-commercial).
- **v1 use:** Mentioned in methodology page only.

**News APIs (NewsAPI, GNews, TheNewsAPI)**
- **Access:** Free tiers ~100 req/day, ~30-day lookback only.
- **Cost:** Free tier limited; paid for serious use.
- **v1 use:** Not used.

**Common Crawl** — `https://commoncrawl.org/`
- **Access:** Free firehose if you have compute.
- **v1 use:** Not used. Cited as the option for self-hosted news ingestion.

### 4.7 Corporate hierarchy / supply-chain graph

**GLEIF LEI (Legal Entity Identifier)** — `https://www.gleif.org/`
- **Access:** Free bulk download of LEIs and parent relationships.
- **Provides:** Authoritative entity resolution + parent/subsidiary links for every LEI-registered legal entity worldwide.
- **Cost:** Free.
- **v1 use:** Reserved for v2 — would tie a ticker to all related entities, then match against supplier mentions.

**Wikidata SPARQL** — `https://query.wikidata.org/sparql`
- **Access:** Free, no key.
- **Provides:** Parent/subsidiary, owned-by, industry, HQ-country triples for major public companies.
- **Cost:** Free.
- **Limitations:** Sparse for private companies and foreign subsidiaries.

**OpenCorporates API** — `https://api.opencorporates.com/`
- **Access:** Free tier capped at 500 calls/month — too low for crawling. Bulk file paid.
- **v1 use:** Not used.

**Bloomberg SPLC, FactSet Supply Chain, S&P Capital IQ, Sayari Graph**
- **Access:** Enterprise paid.
- **Cost:** Five to six figures annually.
- **What they have that Cascade does not:** Tier-2 and tier-3 supplier graphs, China customs data ingestion, sanctions-and-ownership tracing, real-time AIS overlay, news-event entity resolution.
- **v1 use:** Documented as the moat. Cascade does not attempt to replicate.

---

## 5. Scoring Methodology

Each (company × scenario) pair receives:

| Dimension | Scale | What it measures |
|---|---|---|
| **Geographic exposure** | 0–3 | Does the 10-K explicitly mention the affected region (Item 1A Risk Factors or Item 7 MD&A)? |
| **Commodity exposure** | 0–3 | Does the company depend on a commodity that transits the chokepoint? |
| **Concentration / single-source** | 0–3 | Does the company disclose concentration on a supplier or supplier region in scope? |
| **Composite** | 0–9 | Sum of the three dimensions |
| **Confidence tier** | Explicit / Implicit / Inferred | How directly does the filing language support the score? |

**Confidence tiers in detail:**

- **Explicit** — The 10-K names the specific region or chokepoint by name and describes the dependency. Highest confidence.
- **Implicit** — The 10-K names a region or product class that *includes* the chokepoint but does not call it out by name. Medium confidence.
- **Inferred** — The score relies on industry knowledge or commodity flow data plus a thin disclosure. Lowest confidence — flagged in the UI.

**For v1, all scores are hand-curated.** The PRD does not pretend otherwise. v2 would automate scoring via Claude running over the EDGAR full-text index for a wider corpus.

---

## 6. User Experience

### `index.html` — Landing

- **Hero:** project name, one-liner ("When the world breaks, whose supply chain breaks with it?"), built-by credit, GitHub link
- **Chokepoints map:** SVG world map highlighting five maritime chokepoints (Hormuz, Bab-el-Mandeb, Suez, Malacca, Panama) — three are clickable in v1
- **Scenario cards:** three cards linking to `scenario.html?id=hormuz|suez|taiwan`
- **Methodology link**
- **Honest footer:** "Built as a POC. Data current as of 2026-05-13. Not investment advice."

### `scenario.html` — Per-scenario view

- **Header:** scenario name, region, commodities, severity badge
- **Context paragraph:** 2–3 sentences explaining the scenario and stakes
- **Map zoom:** focused on the affected region
- **Exposure table:** ranked by composite score
  - Columns: rank, ticker, company name, sector, composite score, confidence tier, top evidence excerpt (truncated)
  - Each row expandable to show the full evidence quote and a deep link to the SEC filing
- **Inline explainer:** "How we scored this" — collapsible

### `methodology.html` — Methodology & sources

- The content of `METHODOLOGY.md` rendered as a styled page
- Data source table with URLs
- Scoring rubric with worked examples
- Caveats and limitations section
- "What v2 looks like" teaser

---

## 7. What's Disclosed vs. What's Hidden

This is the section that earns the POC its credibility. Cascade is honest about its blind spots:

### What Cascade can see
- ✅ Public US company 10-K and 10-Q disclosures
- ✅ Filings-disclosed tier-1 supplier concentrations (when material per Reg S-K)
- ✅ Geographic and commodity exposure language in risk factors and MD&A
- ✅ Corporate subsidiary trees via Exhibit 21
- ✅ Historical AIS positions of ocean vessels
- ✅ Country-level bilateral trade flows via UN Comtrade
- ✅ Geopolitical events via GDELT (in v2)

### What Cascade explicitly cannot see in v1
- ❌ **Tier-2 and tier-3 suppliers.** If Company A's supplier is Company B and B's supplier is Company C, the C → A dependency is invisible.
- ❌ **Private companies.** No filing → no disclosure → no visibility.
- ❌ **China customs at the granular level.** Bulk data is not publicly accessible.
- ❌ **Real-time cargo manifests.** Bills of lading lag and are not surfaced live for free.
- ❌ **Foreign filers' non-US disclosures.** A Korean or Japanese supplier's local filings are not in EDGAR.
- ❌ **Anything the company chose not to disclose** under post-2020 principles-based Reg S-K.

**The gap between (what Cascade sees) and (the truth) is the moat for paid commercial tools.** Cascade does not try to close that gap for free — it makes the gap visible.

---

## 8. Beyond v1 (roadmap, no commitment)

### v2 (live + scaled)
- Real-time GDELT polling for new chokepoint events
- Claude-driven NLP extraction of supplier mentions across the full S&P 500 (~500 companies' 10-Ks)
- Automated re-scoring on each new annual filing
- ImportYeti scrape for tier-1 supplier validation
- Email/Slack alerts when a watched scenario triggers

### v3 (visualization + breadth)
- Live AIS overlay for affected chokepoints via AISStream.io
- Sentinel-1 SAR snapshots of disruption zones
- Wikidata-driven entity resolution to expand foreign-supplier coverage
- Optional paid-tier integration (Panjiva or ImportYeti pro) for users who want tier-2 visibility

---

## 9. Open Questions and Limitations

1. **The Reg S-K materiality threshold** means companies with real exposure may legally stay silent. Cascade cannot find what isn't disclosed.
2. **Hand-curation does not scale.** v1 covers ~50 companies. v2 needs Claude-driven extraction to grow this 10×.
3. **EDGAR full-text search has known recall gaps** — older filings, irregular formatting, and image-based PDFs are not always indexed.
4. **GDELT noise is high.** Production use requires entity disambiguation and tone-based filtering.
5. **Maritime chokepoint scenarios are easier than non-maritime ones.** A semiconductor shortage triggered by a Taiwan earthquake is well-captured; an undersea cable cut affecting financial infrastructure is harder to model.
6. **Survivorship bias:** companies that *survived* prior disruptions disclose differently than ones that didn't. Filings reflect what management chose to share.

---

## 10. Acceptance Criteria for v1

- ✅ Three scenarios live, each with at least 10 companies
- ✅ Every company row has at least one verbatim 10-K excerpt
- ✅ Every excerpt deep-links to a real SEC filing
- ✅ Methodology page exhaustively lists data sources with URLs
- ✅ Site loads on cascade.georg.miami over HTTPS
- ✅ Mobile-readable at 375px
- ✅ Uses georg-design-system tokens (cyan accent, Space Grotesk + DM Sans, dark default)
- ✅ Site auto-registered in #ships and ROADMAP.md via deploy hook
