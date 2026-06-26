# Skin Cancer & Sunscreen: 50 Years of Data

A small, self-contained data deep-dive into two questions:

1. **What have skin-cancer (melanoma) rates done over the past ~50 years?**
2. **How does that track with sunscreen usage and sales?**

The aim here is to **present interesting data from multiple independent sources and leave the open questions open** — not to argue a thesis. Charts are built from the raw data files in this repo so anyone can check or rebuild them.

**Live report:** _(GitHub Pages link added once published)_

---

## What's inside

```
.
├── index.html                 # The report — a single, self-contained page (Chart.js via CDN)
├── data/                       # Every series behind every chart (CSV + JSON)
│   ├── us_melanoma_seer.csv             # US incidence + mortality, annual 1975–2023 (SEER)
│   ├── australia_melanoma.csv           # Australia incidence + mortality (AIHW / Cancer Australia)
│   ├── uk_melanoma_england.csv          # England incidence, European-standardised (CRUK / NCRAS)
│   ├── norway_melanoma.csv              # Norway incidence (Cancer Registry of Norway)
│   ├── us_sunscreen_use_nhanes_nhis.csv # Measured US sunscreen-use prevalence
│   ├── us_sunscreen_adoption_proxy.csv  # Interpolated US adoption proxy (clearly labelled)
│   ├── sunscreen_us_market.csv          # US sunscreen/sun-care sales (US Census + IBISWorld)
│   ├── global_suncare_market.csv        # Global sun-care market size
│   └── sunscreen_timeline.json          # Sunscreen invention/adoption milestones
└── sources/
    └── sources.md             # Full citations, links, and methodology caveats
```

## The data, in one paragraph

Across the **US, England, Australia and Norway** — four independent cancer registries — age-standardised melanoma **incidence has risen dramatically over the last half-century** (roughly 3× in the US, +164% in the UK since the early 1990s, +120% in Australia since 1982, and more than 7× in Norway). Over the same decades, **sunscreen went from a niche tanning aid to a daily-use product**, and both measured usage and market size climbed steadily. Yet **melanoma mortality has not followed incidence** — it stayed roughly flat for decades and has recently fallen. The report lays these series side by side and lets the reader sit with the questions that raises.

## Open questions the data raises (deliberately left open)

- How much of the incidence rise is *more disease* versus *more diagnosis* (screening, biopsy thresholds, thin/in-situ lesions)?
- Why has mortality stayed flat while incidence tripled?
- Why are the youngest cohorts in some countries the first to plateau or decline?
- What can — and can't — an ecological (population-level) correlation actually tell us about cause and effect?

## Data sources

| Domain | Source | Notes |
|---|---|---|
| US incidence & mortality | NCI **SEER** Cancer Stat Facts: Melanoma | Complete annual series 1975–2023; gold standard |
| Australia | **AIHW** / Cancer Australia (NCCI); Cancer Council Australia | Incidence + mortality, ICD-10 C43 |
| UK / England | **Cancer Research UK**; NCRAS; Rashid et al. 2021; UEA 2025 | European age-standardised |
| Norway / Nordics | **Cancer Registry of Norway**; NORDCAN | Long series from the 1950s |
| Sunscreen use | **CDC NHIS / NHANES** (via NCI Cancer Trends Progress Report) | Measured prevalence, 2000–2023 |
| Market size | Grand View Research; GlobalData; IBISWorld; US Census ASM | Definitions vary; order-of-magnitude only |

Full links and per-figure citations are in [`sources/sources.md`](sources/sources.md).

## Methodology notes

- All rates are **age-standardised per 100,000** unless stated. Standardisation removes the effect of population ageing, so the rate trends are *not* explained by an older population.
- Cross-country series use **different standard populations** (US 2000; England/Norway European; Australia Australian), so absolute heights are **not** directly comparable — the **trajectories** are the point.
- Australia/UK/Norway are anchored to published period values and interpolated between them for plotting.
- The **sunscreen-adoption line is an illustrative interpolated proxy** built from NHIS/NHANES survey anchors plus market history — it is *not* a measured annual series and is labelled as such on the chart.
- Market figures mix "sunscreen", "sun care" and "sun protection skin care" definitions across vendors; treat them as order-of-magnitude.

## View it locally

It's a single static file with no build step. Either open `index.html` directly, or serve the folder (so the relative links to `data/` and `sources/` resolve):

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## License & attribution

- **Underlying data** is from public health agencies (SEER, AIHW, CRUK/NCRAS, Cancer Registry of Norway, CDC) and is largely public domain or freely citable — please credit the original sources listed in `sources/sources.md`.
- **This compilation, the report, and the code** are released under **CC BY 4.0** — reuse freely with attribution.

> This is an epidemiological data synthesis for general interest, **not medical advice**.
