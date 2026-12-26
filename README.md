# Spotify Music Streaming Analysis (Tableau-style)

![Dashboard](dashboard.png)

By **Arijit Majumder** — fresher Data Analyst (MBA in Data Analytics, EIILM Kolkata). Learning portfolio project. I already had Tableau experience from my IPL dashboards; this project applies the same visual-analysis thinking to music streaming, where the business question is what makes a track travel.

**Business problem:** With thousands of tracks competing for playlists, which genres and audio features actually earn streams — and what should a label or playlist curator push?

**Tools:** Tableau (build notes included so the workbook can be rebuilt exactly), Python-style cleaning checks, CSV data layer.

## Key insights at a glance

| Metric | Value | What it means for the business |
|---|---|---|
| Tracks analysed | 3,000 | Enough to compare genres and features reliably |
| Total streams | 92.1 billion | The catalogue scale in this dataset |
| Median track | 17.6M streams | Half the tracks sit below this — hits pull the average up |
| Mean track | 30.7M streams | Mean ≫ median = a hit-driven catalogue |
| Pop share of streams | 29.8% (711 tracks) | Pop is the commercial engine |
| Hip-Hop share | 21.8% (599 tracks) | Pop + Hip-Hop = 51.6% of all streams |
| High-danceability (0.8+) avg streams | 37.6M per track | Danceable tracks stream ~1.5x low-danceability ones |
| Low-danceability (<0.5) avg streams | 25.5M per track | The gap is material, not noise |
| Average track length / tempo | 3.4 minutes / 118 BPM | The typical track fits playlist-friendly length |
| 2025 releases avg streams | 35.7M per track | Newest releases stream most per track (recency effect) |

## Detailed findings

1. **Pop and Hip-Hop take the majority.** Pop 29.8% of streams (27.4B), Hip-Hop 21.8% (20.1B) — together 51.6%. Rock is third at 12.1%, then EDM 10.6%, Latin 7.9%, Indie 7.8%, R&B 6.3%, Metal 3.6%. Recommendation: playlist and marketing spend should follow that gravity, while Indie/R&B are the efficiency question — fewer tracks, respectable per-track streams (Indie 27.9M avg, R&B 27.9M avg, both above Rock's 26.5M).
2. **Danceability is linked to streams in a clean staircase.** Average streams by danceability band: <0.5 → 25.5M, 0.5–0.65 → 28.5M, 0.65–0.8 → 32.6M, 0.8+ → 37.6M. Every step up in danceability earns more streams, about +47% from bottom to top band. Recommendation: for singles aimed at playlists and short-video reuse, production choices that raise danceability (groove, tempo feel, rhythmic clarity) are commercially rational — while remembering correlation is not a guarantee for any single song.
3. **Other audio features barely move streams.** Correlation with streams: danceability +0.10, energy +0.03, valence ~0.00, tempo ~0.00, duration ~0.00. Recommendation: do not chase "happier" (valence) or faster (tempo) as a streaming strategy from this data; danceability is the only feature with a visible relationship, and even it is modest — artist, marketing and playlist placement clearly do the heavy lifting.
4. **It is a hit-driven catalogue.** Mean 30.7M vs median 17.6M streams means a minority of big tracks pull the average up by 74%. Recommendation: report medians when judging a typical track's performance; averages flatter the catalogue and mislead release expectations.
5. **Per-track efficiency differs from total share.** Pop averages 38.6M streams per track, Hip-Hop 33.6M, Indie and R&B ~27.9M, Rock 26.5M, Metal 26.4M, EDM 25.6M, Latin 24.6M. Recommendation: a small label cannot out-volume Pop, but per-track economics say a well-chosen Indie/R&B release can compete with Rock/EDM releases.
6. **Newer releases stream more per track.** 2025 averages 35.7M per track vs 32.0M for 2015, with weaker years in between (2016: 25.1M, 2020: 25.5M). Recommendation: recency and current playlisting matter; catalogue strategy should keep resurfacing older tracks into fresh contexts instead of only pushing new releases.
7. **Track shape is standardised.** Average length 3.4 minutes at 118 BPM, and neither length nor tempo correlates with streams here. Recommendation: do not shorten or speed up tracks chasing streams; the data does not support it.

## How I built this — step by step

### 1. Data source (honest note)
Clearly-labelled **realistic synthetic track dataset modelled on Kaggle Spotify datasets**: 3,000 tracks with `track, artist, genre, release_year, streams, danceability, energy, valence, tempo_bpm, duration_sec`. Not Spotify's real catalogue data. Every number is computed from the included CSV.

### 2. Cleaning and checks
- 3,000 rows × 10 columns, no missing values, no duplicates.
- Checked audio features sit in sane ranges (danceability/energy/valence 0–1, tempo in BPM, duration in seconds) before trusting banding.
- Converted duration to minutes only for reporting (3.4 min); kept raw seconds in the data.

### 3. Tableau build (`tableau_build_notes.md`)
I documented the exact workbook so it can be rebuilt in minutes:
- **Sheet 1:** genre (rows) × SUM(streams) (columns), sorted descending, colour by genre — answers "who owns streams?"
- **Sheet 2:** release_year (columns) × AVG(streams) (rows), line mark — answers "are newer tracks streaming more?"
- **Sheet 3:** scatter of danceability (x) vs streams (y, log scale because streams are hit-skewed), colour by genre, size by energy — answers "do features matter?" Log scale is the honest choice when a few hits would otherwise crush every other dot into the axis.
- **Calculated field:** `Streams (M) = [streams]/1000000` so axes read in millions instead of 10-digit numbers.
- **Filters:** genre and release_year, applied to all sheets from the dashboard so one click re-cuts every view.
- **Dashboard:** title, 4 KPI text boxes (tracks, total streams, median, Pop share), sheets 1–3, shared filters.

### 4. Analysis choices beyond the charts
- Banded danceability into four ranges instead of only correlating, because a staircase table is what a label manager can act on.
- Reported median alongside mean after seeing the hit skew.
- Checked correlations for all five audio features so I could honestly say which ones do not matter.

### 5. Validation
Recomputed genre shares, band averages and correlations directly from the CSV: total 92.08B streams, Pop 29.78%, danceability bands 25.5M → 37.6M. Dashboard and data agree.

## Files in this repo

| File | What it is |
|---|---|
| `dashboard.png` | Dashboard screenshot above |
| `tableau_build_notes.md` | Exact sheets, calculated field and filters to rebuild the Tableau workbook |
| `data/spotify_tracks_cleaned.csv` | 3,000 tracks behind every number |
| `README.md` | This file |

## How to reproduce
1. Open Tableau Public/Desktop → connect to `data/spotify_tracks_cleaned.csv`.
2. Create calculated field `Streams (M) = [streams]/1000000`.
3. Build the three sheets exactly as in `tableau_build_notes.md` (genre bars, release-year line, danceability scatter with log-scale streams).
4. Assemble the dashboard with KPI text boxes and genre/release-year filters applied to all sheets.
5. Check KPIs against the table above: 3,000 tracks, 92.1B streams, Pop 29.8%.

## Skills demonstrated
Tableau dashboard construction (bars, line, scatter with log scale), calculated fields, shared filters, feature banding, correlation checking, median-vs-mean reasoning for skewed data.

## What I learned
Visual choice is an honesty choice: streams on a linear axis hid almost every track behind the hits; log scale showed the real spread. I also learned to test the features that do not work — valence, tempo and duration were flat, and saying that clearly is more useful than inventing a story for every column.

## Limitations and next steps
- Synthetic data; real Spotify data needs API access and would include playlist adds, saves, skip rate and artist followers — likely stronger drivers than audio features.
- Correlation here is modest (+0.10 for danceability); no causal claim is made.
- No time dimension per track, so I cannot separate "new track buzz" from lasting catalogue value. Next step: streams-over-time decay curves by genre.
- Next build: artist-level view (streams per artist, one-hit vs catalogue artists).

## 60-second interview explanation
"I analysed 3,000 tracks by genre and audio features, Tableau-style, with build notes so the workbook can be rebuilt exactly. Pop takes 29.8% of 92.1 billion streams and Pop plus Hip-Hop together are over half. The interesting finding is danceability: average streams climb in a clean staircase from 25.5 million for low-danceability tracks to 37.6 million for high-danceability, while energy, valence, tempo and duration show almost no relationship. The catalogue is hit-driven — mean 30.7 million versus median 17.6 — so I reported medians and used a log scale on the scatter. My recommendation was playlist spend following Pop/Hip-Hop gravity, with Indie and R&B as per-track efficiency plays."

## LinkedIn post draft (reach format)
Pop takes 30% of all streams.
Danceable tracks stream 1.5x more than low-danceability ones.

3,000 tracks analysed, Tableau-style.

Is danceability now more important than lyrics for a hit?

#DataAnalyst #Tableau #Spotify
