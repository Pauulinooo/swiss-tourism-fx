# The Strong Franc and Swiss Tourism

[![tests](https://github.com/Pauulinooo/swiss-tourism-fx/actions/workflows/tests.yml/badge.svg)](https://github.com/Pauulinooo/swiss-tourism-fx/actions/workflows/tests.yml)

**Forecasts monthly hotel overnight stays by canton, origin market and resort type (luxury vs mid-range) 1 to 12 months ahead, so hotels can plan seasonal pricing and seasonal staffing, and quantifies how much the Swiss franc moves that forecast.**

**Tools:** Python (pandas, scikit-learn, statsmodels, ruptures), SQL (DuckDB, BigQuery), Looker Studio, Git/GitHub.

**[Live dashboard (Looker Studio)](https://lookerstudio.google.com/reporting/40746f6e-8d75-4448-ac13-7f77679b2f19)**
3 pages: Next 12 months · Can you trust it? · What moves it: the franc

## Key findings
- **German demand stepped down twice, and has not come back.** Change-point detection finds two downward steps in German hotel nights: Jul 2011 (-15.0%) and Jun 2015 (-15.3%), around the franc surge and the end of the EUR/CHF floor. No break lines up with the 2008 crisis. In mid-2026, German nights are still about 14% below 2014.
- **Losses are fast, recovery is slow (hysteresis).** When the franc weakened again in 2016-2018, EUR/CHF recovered 52% of its 2014-2016 fall, but German nights recovered only 30% of theirs.
- **Exposure is not vulnerability.** Geneva has the largest share of euro guests (27.6%), but its nights move little with the rate, so it ranks 4th. Graubünden looks the most vulnerable: -2.2% nights for a 10% stronger franc (95% CI -3.2% to -1.1%). Its interval overlaps Valais (-1.3%), so the ranking is not clearly separated.
- **The franc improves forecasts during shocks, not in calm periods.** In the 2015-16 shock, the model with FX had 7.6% error (WAPE) vs 8.0% without FX, a gain larger than all 20 time-shifted FX placebos. After covid the gain is inconclusive (p = 0.095), and in 2011-12 there is none.
- **Recommendation: at 6-12 months, average the model with "same month last year".** The combination has 8.3% error at 6 months and 8.4% at 7-12 months, vs 8.7% for "same month last year". The model alone does worse than the naive at 12 months (10.4%).

![EUR/CHF and German hotel nights](reports/figures/02_eurchf_vs_german_nights.png)
![Change points in German, Swiss and US nights](reports/figures/07_change_points.png)
![Canton vulnerability to a 10% stronger franc](reports/figures/19_canton_vulnerability.png)

## Dashboard
**Next 12 months:** the forecast for Aug 2026 - Jul 2027 by canton and guest market, with an 80% range (low confidence).

![Dashboard page 1: Next 12 months](docs/dashboard/page1.png)

**Can you trust it?** Six months ahead the forecast beats "same month last year" (8.3% vs 8.7% error); at 12 months the gain disappears.

![Dashboard page 2: Can you trust it?](docs/dashboard/page2.png)

**What moves it: the franc.** A 10% stronger franc is linked to 2.2% fewer nights in Graubünden; euro markets would lose 2-3% of their nights.

![Dashboard page 3: What moves it: the franc](docs/dashboard/page3.png)

Build notes, calculated fields and control values: [`docs/dashboard_guide.md`](docs/dashboard_guide.md). PDF export: [`docs/dashboard/dashboard.pdf`](docs/dashboard/dashboard.pdf).

## Method
1. **Data:** BFS HESTA monthly hotel nights, 7 cantons × 7 origin markets (2005-2026) and 8 paired resorts (2013-2026), plus SNB monthly exchange rates.
2. **SQL layer:** DuckDB views for year-over-year change, market share, seasonal profiles and canton segments; the same tables are exported to BigQuery for the dashboard.
3. **Change points:** PELT (`ruptures`) on German, Swiss and US nights, with covid excluded from the FX estimates; FX lags and asymmetry tested with HAC regressions.
4. **Forecasting:** a global gradient-boosting model per horizon (direct strategy, FX lagged ≥ h), against a seasonal-naive baseline, with rolling-origin validation (no random splits), 20 time-shifted FX placebos and Diebold-Mariano tests.
5. **Rules before results:** test windows and decision thresholds were fixed before the results throughout; decisions taken after seeing results are labelled as such. In Sprint 5, the rules and the analyst's prediction were committed on their own before the analysis ([commit b2158c5](https://github.com/Pauulinooo/swiss-tourism-fx/commit/b2158c5)).

## Limitations
- **Hotels only.** HESTA does not cover holiday flats or Airbnb, so a shift of guests to them looks like lost demand.
- **Associations, not causation.** FX effects are measured as links, not causal effects; the 2015 shock overlaps the Airbnb boom.
- **Scuol merger.** Scuol merged with five villages on 1 Jan 2015, so the St. Moritz - Scuol pair cannot be compared across 2015 (found after the results; the luxury-vs-mid-range claim is not established).
- **scikit-learn instead of LightGBM.** Results use `HistGradientBoostingRegressor`, because LightGBM could not be installed on the development machine; the backend is a parameter in `src/forecast.py`.

## How this was built
Independent project, built after the Le Wagon Data Analytics bootcamp. I used Claude Code as a pair programmer
for the code; the analytical decisions were mine:
- **Framed the product:** turned "does the franc matter?" into a forecast hotels can plan with (1–12 months,
  by canton, market and resort type), with the franc as the explanatory variable.
- **Set the questions and hypotheses before the results:** which markets and cantons, what to exclude (India,
  UAE, covid), my own predictions for the change points, and the Sprint 5 rules committed first.
- **Kept the honest result:** the model beats "same month last year" only up to ~6 months, and the dashboard says so.
- **Designed and built the dashboard by hand** in Looker Studio: forecast first, one message per page.
- **Debugged it against the source:** when two charts showed wrong numbers, I checked the BigQuery tables with SQL
  and traced the cause to report-level filters (documented in `docs/dashboard_guide.md`).
- **Reviewed every pull request** before merging.

## Reproduce
Python 3.12; `requirements.txt` pins exact versions.
```bash
pip install -r requirements.txt
pytest -q                                 # unit tests on synthetic data, a few seconds
python src/load_data.py
python src/build_db.py
python src/run_experiments.py --jobs 4   # ~1 h 45 min, cached for notebooks 04-05
python src/run_long_horizon.py --jobs 4  # h = 7-12 backtest, ~5 min, cached for notebook 05
python src/export_bq.py --dry-run         # dashboard tables; drop --dry-run to upload to BigQuery
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 \
  notebooks/01_eda.ipynb notebooks/02_fx_effect.ipynb notebooks/03_forecasting.ipynb \
  notebooks/04_forecast_experiments.ipynb notebooks/05_long_horizon.ipynb notebooks/06_original_questions.ipynb
```

## Updating with new BFS data
BFS publishes HESTA monthly, about 5-6 weeks after the end of the month.
1. **Download** from the BFS PxWeb tables, same selections and format as the current files (CSV, semicolon, see `data/README.md`):
   `px-x-1003020000_102` (canton, overnight stays, 7 cantons x 7 countries) and `px-x-1003020000_101` (commune, arrivals and overnight stays, the 8 resorts);
   optionally the SNB cube `devkum` for newer exchange rates.
2. **Save under a new file name** in `data/raw/` (e.g. `bfs_hesta_canton_monthly_2005_2026-08.csv`); never overwrite a raw file.
   Point the file names in `src/load_data.py` to the new files and add a row to the table in `data/README.md`.
3. **Move the forecast origin** to the new last month with data for all 57 series: `OUTLOOK_ORIGIN` in `src/long_horizon.py`
   (and, to extend the test period, `TEST_END` in `src/forecast.py`).
4. **Re-run the pipeline** with the commands above, in order. New data change the cache fingerprints, so `run_experiments.py`
   and `run_long_horizon.py` must run again before notebooks 04-05; then `python src/export_bq.py` to refresh the dashboard.

More detail: [`data/README.md`](data/README.md) (sources, data quirks) and [`ROADMAP.md`](ROADMAP.md) (sprints). License: [MIT](LICENSE).
