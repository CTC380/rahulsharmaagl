# rahulsharmaagl.in — SEO changes from the GSC report (export 2 Dec 2026)

Drop the files in this zip over the matching files in `rahulsharmaagl FINAL 26 NOV 2026/` (same filenames, 115 files). Nothing else changed; design, CSS and page layouts are untouched.

## What the report shows

- 90 days: ~642 clicks, ~83k impressions, 0.77% CTR. The site was almost invisible until early November; impressions then rose from ~40/week to 25–34k/week, while clicks stayed at 115–218/week. CTR fell from 2.2% to 0.34% because the new impressions come mostly from broad head terms.
- Three pages hold ~15k impressions with almost no clicks: `marker-beacons` (6,887), `aerodrome-beacon` (5,452), `component-taxiway` (2,636). They rank around position 7–9 for generic queries ("marker beacon", "aerodrome beacon"), so most of that gap is ranking and SERP layout, not page quality.
- Pages ranking 2–5 with 0–2 clicks are mostly definition queries ("damage condition", "holding bay", "alsf 1"), where AI answers and image/wiki results take the clicks.
- The US gives 17.9k impressions at 0.22% CTR and average position 11.5, versus India at 1.26% and 7.7.
- Technically the site is clean: all 1,999 pages are in the sitemaps, no 404s, no duplicate titles/descriptions, no near-duplicate pages (max content overlap 22%), canonicals correct.

## Changes made

### 1. Internal links to the priority pages (115 cards on 98 pages)
Several high-impression pages had almost no inbound links (e.g. holding bay: 1, VDGS component: 3, HIRL vs MIRL vs LIRL: 2). I added topically relevant cards to the existing `related-grid` blocks, in each page's own card format. Max 2 per source page.

| Target page | New inbound links |
|---|---|
| component-holding-bay.html | +6 |
| component-alsf-1.html | +6 |
| component-taxiway.html | +5 |
| rapid-exit-taxiway.html | +5 |
| cable-trenches.html | +5 |
| component-visual-docking-guidance-system-vdgs.html | +5 |
| component-intermediate-holding-position-light.html | +5 |
| component-touchdown-zone-light-tdz.html | +5 |
| component-apapi.html | +5 |
| component-simple-approach-lighting-system-sals.html | +5 |
| article-runway-edge-lighting-icao-annex-14.html | +5 |
| stopway-and-blast-pad-lighting.html | +5 |
| component-earthing-connector.html | +5 |
| component-earth-pit.html | +5 |
| asset-health-monitoring.html | +5 |
| marker-beacons.html | +4 |
| component-rapid-exit-taxiway-indicator.html | +4 |
| loose-connection.html | +4 |
| vasi.html | +4 |
| comparison-hirl-vs-mirl-vs-lirl.html | +4 |
| damaged-condition.html | +4 |
| critical-areas.html | +3 |
| component-ils-critical-area-sign.html | +3 |
| aerodrome-beacon.html | +3 |
| testing-commissioning-division-13-earthing-bonding-testing.html | +3 |
| component-resa.html | +2 |

### 2. Homepage: "Most-Searched AGL Topics" chip row
`index.html` links to none of the head-term pages above. Added a compact row of 21 keyword-anchored links just below the hero, reusing the homepage's existing `.cx-chip` styles (no new CSS). Remove the `<section id="popular-topics">` block to revert.

### 3. Titles shortened to ≤60 characters (21 pages that had impressions)
Titles over ~60 characters truncate in results; several carried a "| Precision AGL Academy" suffix. Hyphenated forms were also changed to the way people search ("Holding-Position" → "Holding Position", "Rapid-Exit" → "Rapid Exit"). `og:title` and `twitter:title` were updated to match.

| Page | Old title | New title |
|---|---|---|
| lighting-requirements-by-approach-category.html | CAT I, II & III Approach Lighting Requirements | CAT I, II & III Approach Lighting Requirements |
| runway-distance-remaining-signs.html | Runway Distance Remaining Signs: Illumination & Use | Runway Distance Remaining Signs: Illumination & Use |
| icao-papi-requirements-compliance-guide.html | ICAO PAPI Requirements & Compliance Guide | ICAO PAPI Requirements & Compliance Guide |
| intermediate-holding-position-lights.html | Intermediate Holding Position Lights: Layout & Locations | Intermediate Holding Position Lights: Layout & Locations |
| cat-ii-and-iii-holding-position-signs.html | CAT II & III Holding Position Signs: Locations & Layout | CAT II & III Holding Position Signs: Locations & Layout |
| agl-common-failure-causes.html | Why Airfield Lights Fail: Common Causes & Fixes | Why Airfield Lights Fail: Common Causes & Fixes |
| holding-position-markings-signs-and-lights.html | Holding Position Markings, Signs & Lights: Locations | Holding Position Markings, Signs & Lights: Locations |
| runway-taxiway-relationship.html | Runway and Taxiway Relationship: Geometry & Interfaces | Runway and Taxiway Relationship: Geometry & Interfaces |
| obstacle-lighting-overview.html | Obstacle Lighting Overview: Light Types & Applications | Obstacle Lighting Overview: Light Types & Applications |
| rapid-exit-taxiway-lighting.html | Rapid Exit Taxiway Lighting: Geometry & Layout | Rapid Exit Taxiway Lighting: Geometry & Layout |
| closed-runway-marking-lights.html | Closed Runway Marking Lights: Function & Placement | Closed Runway Marking Lights: Function & Placement |
| component-runway-holding-position-sign.html | Runway Holding Position Sign: Function & Testing | Runway Holding Position Sign: Function & Testing |
| light-intensity-measurement.html | Light Intensity Measurement: Photometric Methods | Light Intensity Measurement: Photometric Methods |
| isolation-transformer-principle.html | Isolation Transformer Principle: How It Works in AGL | Isolation Transformer Principle: How It Works in AGL |
| agl-installation-commissioning.html | AGL Installation & Commissioning: Engineering Guide | AGL Installation & Commissioning: Engineering Guide |
| airfield-markings-signage-integration.html | Airfield Markings & Signage Integration with AGL | Airfield Markings & Signage Integration with AGL |
| component-taxiway-runway-turnoff-light.html | Taxiway Runway Turnoff Light: Function & Testing | Taxiway Runway Turnoff Light: Function & Testing |
| stand-and-gate-identification-signs.html | Stand & Gate Identification Signs: Illumination & Use | Stand & Gate Identification Signs: Illumination & Use |
| transformer-pit.html | Transformer Pit: Installation & Electrical Connections | Transformer Pit: Installation & Electrical Connections |
| component-isolating-transformer.html | Isolating Transformer in AGL: Function & Testing | Isolating Transformer in AGL: Function & Testing |
| cat-ii-and-iii-approach-lighting.html | CAT II & III Approach Lighting: Configurations | CAT II & III Approach Lighting: Configurations |

### 4. Over-long meta descriptions trimmed to ≤160 characters (5 pages)
- `index.html` → Airfield Ground Lighting (AGL) guides, airport lighting standards (ICAO, FAA, EASA), photometry, testing and AGL training by Precision AGL Solutions & Academy.
- `lighting-requirements-by-approach-category.html` → Compare airport lighting for CAT I, II and III approaches: approach, runway and taxiway systems, serviceability and power changeover times.
- `all-about-agl.html` → The complete guide to Airfield Ground Lighting: approach, runway, taxiway and apron lights, CCRs, series circuits, control, photometry, standards, maintenance.
- `calvert-system.html` → The Calvert system explained: the British centreline-and-crossbar approach lighting pattern behind ICAO practice, with 30 m spacing and five crossbars.
- `component-emi-filter.html` → EMI filter in AGL: passive noise suppression for power supplies, LED drivers and CCRs, with specifications, standards, testing, maintenance and failure modes.

### 5. Definition FAQs added (visible FAQ + FAQPage schema)
- `all-about-agl.html`: "What is the full form of AGL?" (query "agl full form", 40 impressions, position 10)
- `papi-system-overview.html`: "What is the full form of PAPI?" (query "papi full form")
- `illuminance.html`: "What is illuminance measured in?" incl. foot-candle ≈ 10.76 lux (query 28 impressions, position 17)

## Please check before publishing

- The three FAQ answers and the 21 new titles are my wording; please run them through your usual AGL-specialist check.
- I dropped my own earlier finding of "26 pages with no description": it was a false positive (some pages write `content=` before `name=`). Only the 404 page and four redirect stubs lack one, which is fine.

## Not changed, and what to do next

- **Give it time.** Your 26 Nov title/CTR work is only ~6 days old in this export; compare the same pages again in 2–3 weeks.
- **Request indexing** in Search Console for the changed head-term pages (marker-beacons, aerodrome-beacon, component-taxiway, cable-trenches, VDGS, RETIL, holding bay).
- **Head terms** ("marker beacon", "aerodrome beacon") will not convert much from snippet edits alone; they need more ranking strength. Real photographs/diagrams with descriptive alt text on those pages are the next lever (they currently have one SVG and no `<img>`). Also check that `assets/og-marker-beacons.jpg` exists on the live site.
- **US audience:** consider short FAA-terminology notes on beacon/lighting pages (e.g. "rotating beacon", "airport beacon") since US searchers use FAA wording.
- **Low priority:** 227 pages have more than one `<h1>` (only 1 of them gets meaningful impressions); 311 titles are over 60 characters but have no impressions yet.
- Ignore junk queries in the export (long `-filetype:` strings, "advanced surface movement guidance control system market", "gps ntp server").
