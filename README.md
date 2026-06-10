# Retail Pipeline Sales Forecast

**Daily sales forecasting with Facebook Prophet, full pipeline from raw integer dates to a 100-day forecast with confidence intervals and a Power BI style interactive dashboard.**

> Single SKU, single store, 1,080 days of history, 100 days forward. Decomposed into trend, weekly, yearly, and daily components with 95% uncertainty intervals.

[**▶ View the live dashboard**](https://dwitibh.github.io/Retail-Pipeline-Sales-Forecast-Time-Series-Forecasting/) · [Open the notebook](Pipeline_forcast.ipynb)

![Executive Summary](screenshot/exec.png)

---

## TL;DR

| Metric (100-day holdout) | Value |
|---|---|
| **Test MAPE** | 22.6% |
| **Test RMSE** | 1,165 units |
| **Test MAE** | 869 units |
| **Forecast horizon** | 100 days (Dec 2020 → Mar 2021) |
| **Strongest seasonal signal** | Yearly (~3,400 unit swing May–Sep vs Nov–Feb) |

Historical: 1,080 daily observations for product **2667437** at store **QLD_CW_ST0203**, January 2018 through December 2020. Average daily sales: **4,048 units**. Total observed: **4.37M units**.

---

## The problem

A retailer has thousands of SKU × store combinations and needs forward-looking demand signal for replenishment planning. This project takes a single SKU at a single store as a working scope and ships an end-to-end Prophet pipeline: date parsing, model fitting, forward forecast, component decomposition, hold-out validation, and a presentation-ready dashboard.

The point is not the forecast itself — the dataset is too narrow for that to be commercially material. The point is **a reproducible, well-validated pipeline that can be lifted onto any SKU × store time series in the wider portfolio**.

---

## Dataset

| Column | Description |
|---|---|
| `Time Date` | Date in `ddmmyyyy` integer format (e.g. `1012018` = 01 Jan 2018, `31012018` = 31 Jan 2018) |
| `Product` | Product ID |
| `Store` | Store code |
| `Value` | Daily sales value |

**Rows:** 1,080 · **Date range:** 2018-01-01 → 2020-12-16 · **Scope:** Product `2667437` × Store `QLD_CW_ST0203`.

The non-standard `ddmmyyyy` integer date format is the first interesting technical detail — it breaks `pd.to_datetime` defaults and needs custom parsing logic.

---

## Methodology

### Why Prophet
Prophet (Facebook / Meta) is purpose-built for business time series with strong, predictable seasonality and occasional missing days. It decomposes the signal additively into **trend + yearly + weekly + daily**, fits robustly with default settings, and returns calibrated uncertainty intervals out of the box. For a single-SKU daily series with a clear annual cycle and minimal weekly structure, Prophet matches the data-generating story better than ARIMA or generic ML regression, and ships faster.

### Pipeline steps

1. **Parse `ddmmyyyy` integers into datetime.** Custom logic, not `pd.to_datetime` defaults.
   ```python
   df['year']  = df['Time Date'].apply(lambda x: str(x)[-4:])
   df['month'] = df['Time Date'].apply(lambda x: str(x)[-6:-4])
   df['day']   = df['Time Date'].apply(lambda x: str(x)[:-6])
   df['ds']    = pd.to_datetime(df['year'] + '-' + df['month'] + '-' + df['day'])
   ```

2. **Filter to target SKU and store.** Rename to Prophet's required `ds` / `y` columns.

3. **Fit Prophet.**
   ```python
   m = Prophet(interval_width=0.95, daily_seasonality=True)
   m.fit(df)
   ```
   Weekly and yearly seasonality enabled by default; daily seasonality enabled explicitly.

4. **Generate forward forecast.**
   ```python
   future = m.make_future_dataframe(periods=100, freq='D')
   forecast = m.predict(future)
   ```

5. **Visualise fit and components.** Prophet's built-in `plot` and `plot_components` produce the headline fit chart and the four-panel decomposition (trend, weekly, yearly, daily).

### Validation harness

The notebook ships a forward forecast but no train / test split. For the live dashboard, the model is re-fit with the last 100 days held out, then evaluated with **MAPE / RMSE / MAE** on the holdout, with accuracy reported by 25-day horizon window:

| Horizon window | MAPE | RMSE |
|---|---|---|
| Days 1–25   | 10.9% | 737 |
| Days 26–50  | 37.8% | 1,511 |
| Days 51–75  | 30.5% | 1,572 |
| Days 76–100 | 11.2% | 368 |

Accuracy degrades around the Aug–Oct seasonal turning point and recovers as the model re-aligns with the Nov dip. Residual SD on training (~808 units) sets the 95% band shown on the forecast chart at z=1.96.

---

## Results

- **Forecast total (next 100 days):** ~366K units
- **Peak forecast day:** 7 Feb 2021 (~4,040 units)
- **Forecast average:** ~3,663 units / day, slightly below the historical 4,048 (the forecast window straddles a seasonal low)
- **Yearly seasonality dominates.** ~3,400 unit swing between the May–Sep peak and the Nov–Feb trough.
- **Weekly seasonality is weak.** Range across the seven days is only ~80 units — for this SKU, day-of-week is not a meaningful signal.

---

## Dashboard

The repository ships a single file HTML dashboard ([`dashboard.html`](dashboard.html)) mirroring a Power BI canvas (1280 x 720), with five pages:

### 1. Executive Summary
Headline KPIs and the forecast vs actual chart with the 95% confidence band.

![Executive Summary](screenshot/exec.png)

### 2. Forecast Detail
Last 200 observed days plus the 100 day forward forecast at daily resolution.

![Forecast Detail](screenshot/detail.png)

### 3. Seasonality Decomposition
Trend, yearly, and weekly components in separate panels.

![Seasonality](screenshot/season.png)

### 4. Model Performance
MAPE, RMSE, MAE, residual scatter, and accuracy by 25 day horizon window.

![Model Performance](screenshot/perf.png)

### 5. Methodology and Caveats
Why Prophet, what is modelled, what is not.

![Methodology](screenshot/method.png)

All charts are inline SVG, no chart library dependency. CSS and JS inlined for clean GitHub Pages hosting.

---

## How to run

### View the dashboard
Visit **[dwitibh.github.io/Retail-Pipeline-Sales-Forecast-Time-Series-Forecasting](https://dwitibh.github.io/Retail-Pipeline-Sales-Forecast-Time-Series-Forecasting/)** to use the dashboard in your browser. No install required.

To run it locally instead, click the green **Code** button on this repo, choose **Download ZIP**, unzip, and open `dashboard.html` by double clicking it. Clicking `dashboard.html` inside GitHub will only show you the source code, not the running dashboard.

### Reproduce the notebook
```bash
git clone https://github.com/dwitibh/Retail-Pipeline-Sales-Forecast-Time-Series-Forecasting.git
cd Retail-Pipeline-Sales-Forecast-Time-Series-Forecasting
pip install pandas prophet pystan matplotlib jupyter
jupyter notebook Pipeline_forcast.ipynb
```

---

## Tech stack

`Python` · `prophet` (Facebook / Meta) · `pystan` · `pandas` · `matplotlib` · Vanilla `JavaScript` + inline `SVG` for the dashboard.

---

## Caveats

**Scope is narrow.** One product at one store, 1,080 daily observations from a public retail dataset. The forecast is technically sound for that scope; do not generalise to a wider portfolio.

**No exogenous regressors.** Holidays, promotions, price changes, weather — none of these are in the dataset, so none are modelled. Adding them is the obvious next step.

**What this project demonstrates is the pipeline**: bespoke date parsing, additive decomposition, forward forecast with calibrated uncertainty, hold-out evaluation, and a presentation-ready dashboard. Numbers are exact; insights are indicative of pipeline competence rather than commercial materiality.

---

## File structure

```
├── Pipeline_forcast.ipynb       # Main Jupyter notebook
├── dataset.csv                  # Raw daily sales data (1,080 rows)
├── dashboard.html               # Power BI style interactive dashboard
├── screenshot/                 # Page captures used in this README
│   ├── exec.png
│   ├── detail.png
│   ├── season.png
│   ├── perf.png
│   └── method.png
└── README.md                    # This file
```

---

*Built by [Dwiti Bhavsar](https://www.linkedin.com/in/dwiti-bhavsar-1b955b38) · Senior Data Analyst · [Portfolio](https://dwitibh.github.io/)*

