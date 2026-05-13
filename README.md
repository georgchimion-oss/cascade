# Cascade

> When the world breaks, whose supply chain breaks with it?

A POC that maps maritime-chokepoint disruptions (Strait of Hormuz, Suez/Red Sea, Taiwan Strait) to ranked exposure across S&P-large-cap public companies — using only free public data.

**Live:** https://cascade.georg.miami

## What it is

Three pre-built scenarios. ~30 US-listed public companies. ~30 verbatim 10-K filing excerpts pulled directly from SEC EDGAR. Every claim is deep-linkable to the actual filing on SEC.gov.

It is intentionally a POC, not a production tool. The strongest insight isn't the ranked list — it's the gap between what tier-1 supplier intelligence costs in commercial form (Bloomberg SPLC, Sayari, Panjiva: five-to-six figures annually) versus what's possible with $0 and a few hours of EDGAR scraping.

## What it isn't

- Not a tier-2/tier-3 supplier graph
- Not real-time
- Not investment advice
- Not a replacement for paid intelligence — it's a free-tier shadow of one

## Stack

Static single-file HTML + JSON + vanilla JS. No build step. No backend. `rsync` to a Nginx wildcard subdomain on a $6/mo DigitalOcean VPS.

## Files

| File | Purpose |
|---|---|
| `PRD.md` | Comprehensive product requirements doc |
| `METHODOLOGY.md` | Data sources, scoring rubric, caveats |
| `index.html` | Landing + scenario picker + chokepoints map |
| `scenario.html` | Per-scenario detail view |
| `methodology.html` | Methodology rendered as a styled page |
| `data/scenarios.json` | Three scenarios with regions, commodities, severity |
| `data/companies.json` | ~30 companies with CIK + 10-K URLs + verbatim quotes |
| `data/exposure-matrix.json` | Company × scenario scores (geographic / commodity / concentration / composite / confidence) |
| `assets/style.css` | Cascade-specific styles + inlined design tokens |

## Local dev

```bash
cd lab/cascade
python3 -m http.server 8000
open http://localhost:8000
```

## Deploy

```bash
rsync -az --exclude='.git' --exclude='screenshots' . root@159.89.185.96:/var/www/sites/cascade/
```

Live at https://cascade.georg.miami via wildcard nginx + Let's Encrypt wildcard SSL.

## Built by

[Georg Chimion](https://georg.miami) · originated from a conversation with Thomas Semanchik on 2026-05-13.
