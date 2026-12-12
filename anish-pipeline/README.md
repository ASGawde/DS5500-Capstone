# Does Adding Text Actually Improve Event-Driven Mobility Forecasting?

**DS 5500 Capstone, MS in Data Science, Northeastern University, Fall 2026**
Anish Gawde, Kishan Kumar Parida, Vignesh Ramaswamy Balasundaram
Sponsor: Professor Kylie Bemis

Final report: [`report/DS5500_final_report.pdf`](report/DS5500_final_report.pdf)

## Abstract

Large events in Boston produce heavy foot traffic as crowds leave venues at the same time, and nearby bike share stations can run out of bikes. We tested whether text about events, such as venue descriptions and Reddit posts, helps forecast Bluebikes demand a day in advance beyond what the event schedule provides. Using 15.5 million trips from April 2023 to August 2026 and 1,336 games, concerts and shows at four venues, we trained the same model five times, adding one type of information each time, and compared the versions on 2026 data held back until the end. Adding the schedule lowered error near venues during events by 4% per station-hour and reduced the typical error in predicting how many riders leave after an event by 45%. Adding descriptions or Reddit posts changed accuracy by at most 1% and made no reliable difference for shows with real descriptions. For operators, an event calendar with times, venues and capacities captures most of what can be predicted.

## Results (test period, January to August 2026)

Mean absolute error in trips per station-hour. Event windows are stations within 800 m of Fenway Park or 500 m of the other venues, from 2 hours before to 4 hours after an event starts.

| Configuration | All hours | Event windows | Real-description windows |
|---|---|---|---|
| Same hour last week | 0.751 | 2.613 | 2.437 |
| Four-week average | 0.649 | 2.085 | 1.828 |
| 1 Baseline (past demand, weather, calendar) | 0.584 | 1.876 | 1.637 |
| 2 + Event facts (schedule) | 0.583 | 1.802 | 1.607 |
| 3 + TF-IDF of descriptions | 0.583 | 1.786 | 1.593 |
| 4 + Sentence embeddings of descriptions | 0.583 | 1.799 | 1.604 |
| 5 + Reddit embeddings | 0.584 | 1.791 | 1.594 |

Configuration 2 is reliably better than the baseline in event windows (paired bootstrap over days). None of the text configurations is reliably better than configuration 2 for shows with real descriptions.

## Repository layout

```
.
├── bluebikes_multivenue_eda_2023_2026.ipynb   1. trips, station-hour panel, event schedules, EDA
├── phase2_weather_calendar_split.ipynb        2. weather, calendar features, train/validation/test split
├── phase4_text_ablation.ipynb                 3. event table, leakage rules, text features, all 5 models, evaluation
├── development/                               earlier notebooks (Fenway pilot, standalone baseline and config 2)
├── data/
│   ├── events/                                event tables from the team (games, shows, Reddit text)
│   └── processed/                             small outputs: metrics, bootstrap results, feature importance, event table
├── figs/                                      figures saved by the notebooks
├── report/                                    final report (LaTeX source, figures, PDF)
├── presentations/                             project presentations
├── requirements.txt
└── .env.example
```

## How to reproduce

1. Install Python 3.10+ and the packages:
   ```
   pip install -r requirements.txt
   ```
2. Optional: copy `.env.example` to `.env` and add a free [setlist.fm API key](https://www.setlist.fm/settings/api). Only the first notebook uses it, for its own concert list in the exploratory plots.
3. Run the three notebooks at the repository root, in order:
   1. `bluebikes_multivenue_eda_2023_2026.ipynb` downloads the monthly Bluebikes trip files (about 1.5 GB, cached in `data/raw/`) and builds the station-hour panel.
   2. `phase2_weather_calendar_split.ipynb` downloads hourly weather for Boston Logan and creates the split.
   3. `phase4_text_ablation.ipynb` trains configurations 1 to 5 and runs the evaluation. It reads the event tables in `data/events/`. Keep `RUN_TEST = False` until all choices are final, then set it to `True` once to score the test period. A full run takes about an hour on a laptop; `TRAIN_SAMPLE_FRAC = 0.3` gives a quicker trial run.

The large intermediate files (trip downloads, the station-hour panel, predictions, trained models) are not in the repository; the notebooks recreate them. The development notebooks expect to be run from the repository root, so move them there if you want to rerun them.

## Data sources

- Bluebikes trip history: https://bluebikes.com/system-data
- Game schedules: MLB Stats API, NHL Web API, ESPN site API
- Concerts and shows: setlist.fm, with start times from Do617 and venue websites
- Pre-event descriptions: venue pages archived by the Internet Archive, and Vanyaland previews
- Reddit posts: r/boston, r/concerts, r/bostonmusic, performer and team subreddits
- Weather: NOAA GHCNh (Boston Logan), gaps filled from the Iowa Environmental Mesonet
