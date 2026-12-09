# Looker Studio dashboard — final version

**Live (public, view only):** [Looker Studio report](https://lookerstudio.google.com/reporting/40746f6e-8d75-4448-ac13-7f77679b2f19)
· **PDF export:** [`dashboard/dashboard.pdf`](dashboard/dashboard.pdf) · **Screenshots:** [`dashboard/`](dashboard/) (`page1-3.png`, 150 dpi)

Three pages, one message each, built by hand in Looker Studio on top of the BigQuery dataset
`swiss-tourism-fx-2026.swiss_tourism_fx` (location `europe-west6`, Zurich), loaded by `python src/export_bq.py`.
Each table and column has a description in BigQuery (hover a field in Looker Studio to see it).

| Page | Message | BigQuery tables |
|---|---|---|
| 1. Next 12 months | Forecast for Aug 2026 – Jul 2027 (data up to Jul 2026) by area and guest market, with an 80% range; low confidence | `outlook` |
| 2. Can you trust it? | Tested on 2023–2026: 6 months ahead the forecast beats "same month last year" (8.3% vs 8.7% error); at 12 months the gain disappears. Use it to plan 1–6 months ahead | `forecasts_backtest`, `metrics` |
| 3. What moves it: the franc | A 10% stronger franc is linked to 2.2% fewer nights in Graubünden, the most exposed canton; euro markets would lose 2–3% of their nights | `canton_vulnerability`, `fx_scenarios` |

"Forecast" on every page means the combination `combo_fx` = (model with FX + "same month last year") / 2, the project's
recommendation. The other tables in the dataset (`nights_monthly`, `interval_coverage`, `resort_pairs`) are not used on the dashboard.

---

## Pages

### Page 1 — Next 12 months (`outlook`)
![Page 1](dashboard/page1.png)

| Element | Setup |
|---|---|
| Controls *Area* and *Guest Market* | Drop-down lists on `geo` (7 cantons + 8 resorts) and `market` (7 markets + *Resort totals*), single select, default Graubünden / Germany |
| Scorecard *Aug 26 – Jan 27 vs last year* | `Change vs a year earlier`, date range Aug 2026 – Jan 2027 (the first 6 months, the horizon the backtest supports) |
| Scorecard *Winter 26/27 vs last year* | `Change vs a year earlier`, filter `in_winter` = true (Dec – Mar) |
| Time series | `target_date`; metrics `combo_fx` (*Forecast*), `naive` (*Same month last year*), `combo_lower_80` / `combo_upper_80` (*80% range, low / high*) |
| Note | *Forecast = average of the ML model (with exchange rates) and "same month last year". Low confidence: the 80% range comes from past forecast errors (2024–2026)* |

### Page 2 — Can you trust it? (`forecasts_backtest`, `metrics`)
![Page 2](dashboard/page2.png)

| Element | Setup |
|---|---|
| Controls *Area* and *Guest Market* | As on page 1, on `forecasts_backtest`; grouped with the line chart only |
| Line chart *Forecast made 6 months earlier vs actual nights* | `forecasts_backtest`, `target_date`; metrics `actual` (*Actual*) and `combo_fx` (*Forecast made 6 months earlier*); filters `h` = 6 and `window` = `post_covid` |
| Bar chart *Average error by months ahead (all series)* | `metrics`; dimension `h`, breakdown `Method`, metric `Forecast error (WAPE)`; filters `window` = `post_covid` and `model` in (`naive`, `combo_fx`) |
| Note | *Error = WAPE (sum of absolute errors / sum of actual nights), Jan 2023 – Jul 2026. After covid, the exchange rate's own contribution is not statistically clear (p = 0.095).* |

### Page 3 — What moves it: the franc (`canton_vulnerability`, `fx_scenarios`)
![Page 3](dashboard/page3.png)

| Element | Setup |
|---|---|
| Table *Change in nights for a 10% stronger franc (95% interval)* | `canton_vulnerability`; dimensions `rank`, `canton`; metrics `Euro share`, `Change in nights`, `95% low`, `95% high`; sort `rank` ascending |
| Controls *Scenario* and *Franc move now (%)* | Drop-down lists on `scenario_type` (default *EUR only*) and `fx_change_pct` (default -10), single select, grey note *Negative = stronger franc*; grouped with the bar chart |
| Bar chart *Change in nights by market, Aug 26 – Jul 27, vs the actual rate* | `fx_scenarios`; dimension `market`; metric `Change vs actual rate`, sorted ascending; filter `level` = `canton` |
| Note | *Model expectation, not a causal effect. Responses are not proportional to the size of the move; moves beyond ±10% are outside what the model saw.* |

Default scenario *EUR only*: the project's evidence is strongest for euro markets (for the United Kingdom, FX made the
forecast worse in Sprint 3). Switzerland, the United Kingdom, the United States and China show 0% under *EUR only*:
Swiss guests have no FX feature, and the other three use their own currency, which this scenario does not move.

---

## Calculated fields

Created in the data source (**Resource → Manage added data sources → Edit → Add a field**), type **Numeric → Percent**
unless stated otherwise.

| Data source | Field | Formula |
|---|---|---|
| `outlook` | `Change vs a year earlier` | `SUM(combo_fx) / SUM(naive) - 1` |
| `metrics` | `Forecast error (WAPE)` | `SUM(sum_abs_error) / SUM(sum_actual)` |
| `metrics` | `Method` (Text) | `CASE WHEN model = "naive" THEN "Same month last year" WHEN model = "combo_fx" THEN "Forecast (model + last year)" ELSE model END` |
| `canton_vulnerability` | `Euro share` | `MIN(exposure_pct) / 100` |
| `canton_vulnerability` | `Change in nights` | `MIN(vulnerability_pct) / 100` |
| `canton_vulnerability` | `95% low` | `MIN(vulnerability_lo) / 100` |
| `canton_vulnerability` | `95% high` | `MIN(vulnerability_hi) / 100` |
| `fx_scenarios` | `Change vs actual rate` | `(SUM(gb_fx_scenario) - SUM(gb_fx_central)) / SUM(gb_fx_central)` |

- **Ratios come from sums, never from averages.** The `wape` column of `metrics` is the WAPE of one row; across
  markets, peak/off-peak or horizons, sum errors and actuals first, then divide. `peak_season` splits `metrics` rows
  (TRUE / FALSE) without duplicating them, so leaving it unfiltered gives the overall WAPE.
- **`canton_vulnerability` has one row per canton:** `MIN` returns that row's value; `SUM` would only be right by accident.
- **`naive` in `outlook`** is "same month last year", i.e. the actual nights a year before each forecast month, so
  `Change vs a year earlier` compares the forecast with the same months a year earlier.

## Chart filters and control groups

| Page | Chart | Chart filters | Controls that act on it |
|---|---|---|---|
| 1 | Scorecards, time series | — (scorecard 2: `in_winter` = true) | *Area*, *Guest Market* |
| 2 | Line chart | `h` = 6, `window` = `post_covid` | *Area*, *Guest Market* (grouped) |
| 2 | Error bar chart | `window` = `post_covid`, `model` in (`naive`, `combo_fx`) | **none** |
| 3 | Canton table | — | none (the table has no `market` or scenario field) |
| 3 | Scenario bar chart | `level` = `canton` | *Scenario*, *Franc move now (%)* (grouped) |

- **Why the error chart is not filtered:** it shows the error over all 57 series, the headline the page message
  quotes (8.3% vs 8.7% at 6 months). `metrics` also has a `market` field, so an ungrouped *Guest Market* control
  would silently turn it into a one-market chart that no longer matches the text.
- **Why `level` = `canton` on the scenario chart:** without it, resort totals (*Resort totals* market) would add the
  same nights a second time.
- **Why `window` = `post_covid`:** `forecasts_backtest` and `metrics` also hold the 2015–16 shock backtest.

## Control values (check before any republish)

After `python src/export_bq.py` and **Refresh data**, reset the report and check:

| Page | Selection | Expected |
|---|---|---|
| 1 | Graubünden + Germany | *Aug 26 – Jan 27* **+0.3%**, *Winter 26/27* **+0.2%** |
| 2 | Error chart | "Same month last year" **8.74%** at every horizon; forecast **7.81%** at h = 1, **8.28%** at h = 6 |
| 3 | *EUR only*, -10% | Germany **-3.13%**, France **-2.75%**, Italy **-2.03%**, other markets **0%** |
| 3 | Canton table | rank 1 Graubünden **-2.17%** (95% -3.21% to -1.08%); Geneva 4th with a 27.6% euro share |

The page messages and notes are typed text: if a control value changes, update them, the README and the screenshots.

## Pitfalls found while building it

- **Filter-bar chips are report-wide.** A filter chosen in the viewer's filter bar applies across pages and to every
  data source that shares the field name (e.g. `market` is in `outlook`, `forecasts_backtest`, `metrics` and
  `fx_scenarios`), so it can change charts the viewer is not looking at. Use page-level controls with explicit groups.
- **Moving elements can break control groups.** After cutting, pasting or moving a chart, re-check
  **Arrange → Group** and that each control still filters only its charts.
- **Changing a number format can drop the Percent type.** After editing a calculated field's format, check that its
  type is still **Numeric → Percent** (otherwise 0.0828 shows as 0.08).
- **Viewer state leaks into PDF exports.** A sort clicked in a table or a value selected in a chart is exported as
  shown. Press **Reset** (top right) before **Download → PDF**.

## Design rules

- Colours: navy `#1f3a5f` = forecast; light grey `#b8c0cc` = reference / actual ("same month last year", actual nights);
  light blue dashed `#8fb3d9` = 80% range.
- One message per page: the title asks the question, the subtitle answers it with the numbers.
- A source line at the bottom of every page: *Source: BFS HESTA (hotel overnight stays), SNB (exchange rates). Hotels
  only. Code and method: github.com/Pauulinooo/swiss-tourism-fx*.
- Descriptive wording for FX ("linked to", "model expectation"), never causal.

## Sharing and refresh

- **Share → Manage access:** "Anyone with the link can view". Data sources use **Owner's credentials**, so viewers
  need no access to the GCP project.
- After re-running `python src/export_bq.py`, click **Refresh data** (tables are replaced in place, field names stay the same),
  check the control values above, press **Reset**, export the PDF to `docs/dashboard/dashboard.pdf` and re-render the screenshots.
