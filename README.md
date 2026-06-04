# Assam Assembly Election Portal 🗳️

An interactive data visualisation and political analysis portal for the **Assam Legislative Assembly Elections — 2021 & 2026**.

🔗 **Live Demo**: [Deploy on Vercel](#deployment)

---

## Features

### 📊 Main Dashboard (`index.html`)
- **Interactive SVG Map** — Leaflet.js powered, color-coded by party or coalition (NDA / Opposition toggle)
- **Parliament Seating Chart** — Proportional bar showing NDA 102 vs Opposition 24 with majority marker
- **Key Stats** — Seats won, turnout, coalition breakdown
- **Donut + Bar Charts** — Seat share and vote share efficiency (Chart.js)
- **Constituency Table** — All 126 seats, searchable and filterable by name, party, and region
- **Regional Sweeps** — Auto-grouped breakdown across 7 geographic regions of Assam
- **Key Contests** — Closest cliffhanger margins and biggest landslides
- **Year Toggle** — Switch between 2021 and 2026 data across all visualisations

### 🔄 Constituency Comparator (`comparison.html`)
- **Side-by-side comparison** of 2021 vs 2026 results for any constituency
- **Auto-mapping** accounts for the 2023 delimitation (46 redrawn constituency boundaries)
- **Winner & runner-up cards** — candidate name, party, votes, vote share with animated progress bars
- **Victory margin + total votes** for both years
- **Full 126-constituency swing table** with party flip detection (🔁 FLIPPED badge)
- **Clickable rows** — instantly loads constituency into the comparator cards

---

## Data Sources

| Dataset | Source |
|---------|--------|
| 2026 Results | ECI / Wikipedia — Assam Legislative Assembly election, May 2026 |
| 2021 Results | Wikipedia — 2021 Assam Legislative Assembly election |
| Constituency Boundaries | ECI S03 GeoJSON (Assam Assembly Delimitation 2023) |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5, Semantic markup |
| Styling | Vanilla CSS, Glassmorphism, CSS Variables |
| Charts | Chart.js v3 |
| Map | Leaflet.js + ECI GeoJSON boundaries |
| DOM | jQuery |
| Fonts | Google Fonts — Outfit + Inter |
| Icons | FontAwesome 6.4 |
| Hosting | Vercel (static) |

---

## Project Structure

```
assam-assembly/
├── index.html            ← Main analytics dashboard
├── comparison.html       ← 2021 vs 2026 constituency comparator
├── dashboard_data.js     ← Preprocessed election data (2021 & 2026)
├── comparison_data.js    ← Full 126-seat comparison + delimitation mapping
├── vercel.json           ← Vercel deployment config
├── .gitignore
└── Election_files/
    ├── S03.js            ← Assam assembly GeoJSON boundary data (ECI)
    ├── leaflet.js        ← Map rendering library
    ├── leaflet.css       ← Leaflet styles
    ├── chart.js          ← Chart.js library
    └── jquery.min.js     ← jQuery
```

---

## Deployment

### Vercel (Recommended)

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project** → Import your GitHub repo
3. Framework preset: **Other** (Static HTML)
4. Root directory: `/` (default)
5. Click **Deploy** — no build step needed

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

### Local Development

```bash
# Using Python (built-in)
python -m http.server 8085

# Then open:
# http://localhost:8085
```

---

## Screenshots

| Dashboard | Comparator |
|-----------|------------|
| Interactive map, charts, stats | Side-by-side 2021 vs 2026 |

---

## Political Context

- **2026 Result**: NDA won **102/126** seats (BJP: 75, AGP: 11, BPF: 12, UPPL: 4)
- **Opposition**: 24 seats (INC: 12, AIUDF: 4, AITC: 3, others)
- **Turnout**: 85.96% statewide
- **2023 Delimitation**: 46 of 126 constituency boundaries were redrawn before the 2026 election

---

*Data sourced from ECI and Wikipedia. Built for educational and journalistic analysis.*
