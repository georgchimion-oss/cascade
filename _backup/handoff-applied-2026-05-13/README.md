# Cascade — UI redesign drop-in

Drop these files into lab/cascade/ (overwriting existing files of the same name).

## What's new

- **index.html** — rewritten. Maritime war-room hero, night-lights world map, dossier-style scenario cards.
- **scenario.html** — rewritten. Real NASA satellite imagery hero per chokepoint, animated vessel routes, target reticle, cascade-style row reveals.
- **methodology.html** — restyled with the new dark tactical theme. Numbered sections, tactical chrome.
- **assets/style.css** — entirely new dark theme: deep navy ground, signal-cyan + amber + crimson severity temperature, Space Grotesk + IBM Plex Sans + JetBrains Mono + Newsreader.
- **assets/sat/** — five NEW NASA Worldview snapshots (public domain, no API key needed). Sources:
  - hormuz.jpg, suez.jpg — MODIS Terra true color, 2024-06-01
  - taiwan.jpg — Blue Marble shaded relief / bathymetry composite
  - world-night.jpg — VIIRS Black Marble (night lights)
  - global.jpg — Blue Marble shaded relief (full world, currently unused but useful)

## What's unchanged

- data/scenarios.json, data/companies.json, data/exposure-matrix.json — read as-is.
- All SEC excerpts are still verbatim, every row deep-links to SEC.gov.
- Mobile-readable at 375px.

## Design direction

Bloomberg Terminal × Stratfor × NYT data journalism. Severity drives color temperature (cyan modeled → amber high → crimson extreme). Animated chokepoint pulses on the world map. Drawn vessel routes with flowing dash animation. Cascade-effect row reveals when scenarios open.

## Regenerating satellite imagery (optional)

The chokepoint hero images come from NASA Worldview Snapshots. Example URL:

```
https://wvs.earthdata.nasa.gov/api/v1/snapshot?REQUEST=GetSnapshot&TIME=2024-06-01&BBOX=22,52,30,60&CRS=EPSG:4326&LAYERS=MODIS_Terra_CorrectedReflectance_TrueColor&FORMAT=image/jpeg&WIDTH=2400&HEIGHT=900
```

BBOX is lat_min,lon_min,lat_max,lon_max.
