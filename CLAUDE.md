# Cascade

> Lab project at `lab/cascade/`. See `/Coding/ROADMAP.md` for status.

**One-liner:** When the world breaks, whose supply chain breaks with it?

A POC that maps maritime-chokepoint disruptions (Hormuz, Suez, Taiwan Strait) to ranked exposure across S&P large-cap public companies, using only free public data (SEC EDGAR, GDELT, UN Comtrade, GLEIF).

## Origin

2026-05-13 conversation with Thomas Semanchik about supply-chain impact analysis. Thomas asked: which companies' supply chains are exposed to specific global events? Built as a static demonstrator with three pre-built scenarios.

## Stack

- Static HTML / CSS / vanilla JS
- No build step
- Imports `georg-design-system.css` tokens (cyan accent `#06B6D4`, Space Grotesk + DM Sans)

## Deploy

```bash
rsync -az --exclude='.git' . root@159.89.185.96:/var/www/sites/cascade/
```

Live URL: https://cascade.georg.miami

## Files

- `PRD.md` — comprehensive product requirements doc (the deliverable for Thomas)
- `METHODOLOGY.md` — data sources, scoring rubric, caveats
- `index.html` — landing + scenario picker
- `scenario.html` — per-scenario view (`?id=hormuz|suez|taiwan`)
- `methodology.html` — methodology rendered as a page
- `data/scenarios.json` — three scenario definitions
- `data/companies.json` — curated ~50 companies with EDGAR risk-factor extracts
- `data/exposure-matrix.json` — company × scenario scores + evidence pointers
