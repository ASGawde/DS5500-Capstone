# Does Adding Text Actually Improve Event-Driven Mobility Forecasting?

**DS 5500 Capstone, Fall 2026, Northeastern University (MS in Data Science)**
Anish Gawde · Kishan Kumar Parida · Vignesh Ramaswamy Balasundaram
Sponsor: Professor Kylie Bemis

## Overview

Large events in Boston send crowds to and from venues at the same time, and nearby bike share stations can run empty or full. This project asks whether **text about an event** (venue descriptions, previews and Reddit posts) helps forecast hourly Bluebikes demand a day ahead, **beyond** what past demand, weather, the calendar and the event schedule already tell the model. A finding that text adds little is treated as a valid result.

**Scope**
- **Target:** Bluebikes departures per station per hour (642 stations).
- **Period:** April 2023 to August 2026, 15.5 million trips. April 2023 is when Bluebikes switched to its current file format.
- **Venues:**
  - Fenway Park
  - TD Garden
  - MGM Music Hall at Fenway
  - Wang Theatre
- **Events:** 1,336 in the model:
  - 607 Red Sox, Celtics and Bruins games
  - 729 concerts and shows

## Main result

**Adding the event schedule helps. Adding text helps very little on top of it, and not reliably for the shows where text should matter most.**

The test period is January to August 2026. The table shows mean absolute error in trips per station-hour, so lower is better.

| Configuration | All hours | Event windows | Real-description show windows |
|---|---|---|---|
| Same hour last week | 0.751 | 2.613 | 2.437 |
| Four-week average | 0.649 | 2.085 | 1.828 |
| 1 Baseline (past demand, weather, calendar) | 0.584 | 1.876 | 1.637 |
| 2 + Event facts | 0.583 | 1.802 | 1.607 |
| 3 + TF-IDF of descriptions | 0.583 | 1.786 | 1.593 |
| 4 + Sentence embeddings of descriptions | 0.583 | 1.799 | 1.604 |
| 5 + Embeddings + Reddit embeddings | 0.584 | 1.791 | 1.594 |

**Event windows** are stations within 800 m of Fenway Park or 500 m of the other venues, from 2 hours before to 4 hours after the start hour.

**Paired bootstrap (1,000 resamples)**

Compared over test days:
- **Event facts vs baseline:**
  - Error in event windows is 3.9% lower. The improvement is reliable for games and for shows alike.
- **TF-IDF vs event facts:**
  - Error in event windows is 0.9% lower, which is reliable but small.
  - Shows with real descriptions improve by about 0.9% too, but that change is not reliable.
  - In demand spikes, TF-IDF is reliably worse by 0.8%.
- **Embeddings, and embeddings plus Reddit:** no reliable gain for shows with real descriptions.

Compared over events, using the departures summed 2–4 hours after each start:
- **Event facts vs baseline:** the typical miss is 45% smaller across all 250 test events, and 30% smaller for the 71 shows with real descriptions.
- **Text configurations vs event facts:** none makes a clear difference for any group.

**For operators:** an event calendar with times, venues and capacities captures most of what can be predicted.

Configurations 1–5 come from `anish-pipeline/data/processed/ablation_test_*.csv`. The two simple benchmarks (defined in `anish-pipeline/development/phase3_baseline_model.ipynb`) are as reported in `anish-pipeline/README.md`.

## Method

### Experimental design: a controlled ablation

All five configurations use the same rows and the same model, and only the feature list changes. The model is LightGBM with a Poisson objective, early stopping on validation and one global model for all stations.

| Config | Adds |
|---|---|
| 1 Baseline | Station (ID, lat/lon, age), demand lags (24 h, 48 h, 1 week, 2 weeks, same-hour means over 7 and 28 days, yesterday's total), calendar (hour, weekday, season, holidays, Patriots' Day), weather (temperature, humidity, wind, rain, snow proxy) |
| 2 Event facts | For stations within 1.5 km of a venue, from 3 h before the start to 3 h after the end: hours since start and until end, distance, capacity, category, playoff flag, assumed-time flags, number of overlapping events, a capacity × distance-decay "pressure" score, and total nearby capacity that day |
| 3 TF-IDF | Description words and word pairs, reduced to 16 dimensions with truncated SVD, plus a real-description flag |
| 4 Embeddings | Description embeddings from `all-MiniLM-L6-v2`, reduced to 16 dimensions with PCA, plus the flag |
| 5 Reddit | Config 4 plus 16-dimensional embeddings of the pre-event Reddit text, plus a has-Reddit flag |

**Text fitting:** the TF-IDF vocabulary, SVD and PCA are fit on training-period events only. When two events overlap, a station-hour takes the text of the larger event.

### Time split

The split is set once in `phase2_weather_calendar_split.ipynb`.

| Split | Period | Use |
|---|---|---|
| Train | Apr 2023 – Jun 2025 | Fitting |
| Validation | Jul – Dec 2025 | Early stopping and every model choice |
| Test | Jan – Aug 2026 | Scored once at the end, after retraining on train + validation with the tree count picked on validation |

### Leakage control

Forecasts are made at midnight before the event day.

1. **Red Sox end times:** the MLB API returns the actual game length, which isn't known in advance. Every baseball end time is replaced with the start time plus the median length of training-period games.
2. **Descriptions:** text dated at or after midnight of the event day becomes a placeholder. The event pipeline already enforces this, so the notebook check changes nothing.
3. **Reddit:** text is kept only if its latest post is before that midnight.
4. **Lags:** every lag is a multiple of 24 hours.
5. **Weather:** observed weather stands in for a forecast. This is slightly optimistic, but it is the same for every configuration.

### Evaluation subsets

- All hours
- Event windows, split three ways: games, shows, and shows with a real description
- Demand spikes: hours at or above the station's 99th training percentile, with at least 5 trips

## Repository structure

```
.
├── events/              Concert and show pipeline: event list, pre-show descriptions, start times, Reddit text
├── data/
│   ├── interim/         One CSV per pipeline step
│   ├── processed/       nonsports_events.csv (final concert/show table), coverage_report.csv
│   └── raw/             Cached downloads (not committed)
├── eda/                 EDA of the event table and of concert-night demand, with figures
├── anish-pipeline/      Modeling
│   ├── bluebikes_multivenue_eda_2023_2026.ipynb   1. trips -> station-hour panel, game schedules, lift analysis
│   ├── phase2_weather_calendar_split.ipynb        2. weather, calendar, train/validation/test split
│   ├── phase4_text_ablation.ipynb                 3. event features, text features, all 5 configs, evaluation
│   ├── development/     Earlier notebooks: Fenway pilot, standalone baseline (with benchmarks), standalone config 2
│   ├── data/events/     Event tables the models read (sports, concerts/shows, sports Reddit)
│   ├── data/processed/  Metrics, bootstrap results, per-event results, feature importance, lift summaries
│   ├── figs/            Figures saved by the notebooks
│   └── presentations/   Project presentations (PDF)
├── PROJECT_CONTEXT.md   Original scope and source decisions for the event data
├── requirements.txt     Packages for events/ and eda/
└── .env.example         API key template
```

Each part has its own README with details: `events/README.md`, `data/README.md`, `eda/README.md` and `anish-pipeline/README.md`.

## Data

| Data | Source | Built by |
|---|---|---|
| Bluebikes trips | [Bluebikes system data](https://bluebikes.com/system-data), monthly zips on S3 | `bluebikes_multivenue_eda_2023_2026.ipynb` |
| Weather (Boston Logan) | NOAA GHCNh (ISD as fallback), gaps filled from the Iowa Environmental Mesonet | `phase2_weather_calendar_split.ipynb` |
| Games | MLB Stats API (Red Sox), NHL Web API (Bruins), ESPN site API (Celtics) | `anish-pipeline/data/events/sports_events.csv` |
| Concerts and shows | setlist.fm; start times from Do617 listings and venue pages | `events/` → `data/processed/nonsports_events.csv` |
| Pre-show descriptions | TD Garden, Boch Center (Wang) and Red Sox concert pages archived by the Internet Archive; Vanyaland previews for MGM | `events/` |
| Reddit posts | Arctic Shift archive: r/boston, r/bostonmusic, r/concerts, artist and team subreddits, 90 days before each event | `events/reddit_text.py`; `sports_reddit.csv` for games |

### Concert and show table

The table is `data/processed/nonsports_events.csv`.

**Size:** 762 events, Apr 2023 – Sep 2026.

| Venue | Events |
|---|---|
| TD Garden | 206 |
| Wang Theatre | 98 |
| MGM Music Hall | 413 |
| Fenway Park | 45 |

**Text:**
- 419 events have a real description published before the show; the rest use a template.
- 559 events have Reddit text.
- Every description and Reddit item is dated before midnight (Boston time) of the show day, and `build_events.py` fails if one isn't.

**Fenway Park:**
- Every concert has a real description.
- Start times are assumed at 7 PM.
- The list was checked against every archived Red Sox concert page.

Column definitions are in `data/README.md`.

**Sources that didn't work:**
- Ticketmaster's API returns no past events (`events/ticketmaster_probe.py`).
- MGM's own pages show only door times and the bag policy.

## How to reproduce

Requires Python 3.10+.

```bash
git clone https://github.com/ASGawde/DS5500-Capstone.git
cd DS5500-Capstone
python -m venv .venv && source .venv/bin/activate
cp .env.example .env    # add SETLISTFM_API_KEY (free from setlist.fm)
```

**1. Event data (optional: the outputs are committed)**

```bash
pip install -r requirements.txt
bash events/run_pipeline.sh            # about 1 hour the first time, cached after that
python3 events/reddit_text.py          # optional Reddit text, 1–2 hours the first time
python3 events/build_events.py
```

The models read their own copy of the table, so copy `data/processed/nonsports_events.csv` to `anish-pipeline/data/events/` after rebuilding it.

**2. Modeling**

The notebooks use paths relative to `anish-pipeline/`, so run them from there:

```bash
pip install -r anish-pipeline/requirements.txt
cd anish-pipeline
```

1. `bluebikes_multivenue_eda_2023_2026.ipynb` downloads about 1.5–2 GB of trip files and builds the station-hour panel and `stations.csv`.
2. `phase2_weather_calendar_split.ipynb` adds weather and calendar features and the split. It saves `hourly_context` and `panel_long`.
3. `phase4_text_ablation.ipynb` trains configurations 1–5 and evaluates them.
   - `RUN_TEST = True` retrains on train + validation and scores the test period. Set it to `False` while changing anything.
   - `RESUME = True` reuses saved runs whose features, settings and event table haven't changed.
   - `TRAIN_SAMPLE_FRAC = 0.3` gives a quick trial run.
   - A full run takes about an hour on a laptop.

Large intermediate files are not committed; the notebooks recreate them. These include trip downloads, the panel, predictions, trained models and the embedding cache.

## Exploratory findings

**Fenway pilot (Jun–Aug 2024, Red Sox games)**
- At the 6 stations within 500 m, pre-game arrivals were about 85 per hour, versus 50 on non-game weekdays.
- Post-game departures around 9 PM were about 4 times higher.

**Demand around events, April 2023 to August 2026**

This is the median, across events, of observed trips divided by expected trips at stations within 500 m:
- **Arrivals before** cover the 2 hours before the start hour plus the start hour.
- **Departures after** cover 2–4 hours after the start hour.
- **Expected** is the same hour on nearby non-event days.
- A control ring 1.5–3 km away stays at about 1.0×.

| Venue and event type | Arrivals before | Departures after |
|---|---|---|
| Fenway Park, baseball | 1.9× | 2.6× |
| Fenway Park, concerts | 1.4× | 2.8× |
| TD Garden, basketball | 1.3× | 2.9× |
| TD Garden, hockey | 1.3× | 2.1× |
| TD Garden, concerts | 1.1× | 1.5× |
| MGM Music Hall, concerts | 1.1× | 1.2× |
| Wang Theatre, shows | 1.0× | 1.1× |

Big stadium and arena events show a clear exit rush; the smaller venues barely register. More is in `eda/README.md` and `anish-pipeline/figs/eda/`.

## Limitations

- **Event windows are a tiny share of all hours** (about 18,000 of 3.5 million test station-hours), so overall MAE barely moves.
- **Real descriptions are uneven.**
  - Vanyaland stopped its MGM previews in early 2025, so 99% of 2026 MGM shows have only a template.
  - Only 71 test shows have a real description, which limits the power to detect a small text effect.
- **Reddit coverage for 2023 is thin (40%):** the archive did not return several 2023 months of r/boston and r/concerts.
- **Many start and end times are assumed.**
  - Start times are assumed for every Fenway concert and most 2023 MGM shows.
  - Show end times are always assumed.
- **Fenway Park and MGM share stations about 100–180 m apart**, and 19 Fenway concert nights also had an MGM show.
- **Weather is observed, not forecast**, and comes from a single airport station.
- **Confounders near Fenway:** universities, the Longwood Medical Area and Kenmore station all affect demand there.

## Acknowledgements

The data comes from Bluebikes, NOAA NCEI, the Iowa Environmental Mesonet, MLB Advanced Media, the NHL, ESPN, setlist.fm, Do617, Vanyaland, the Internet Archive and Arctic Shift. It is used only for non-commercial academic research.
