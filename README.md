# ⚡ Renewable Energy Forecasting (Solar & Wind Generation)

An end-to-end, zero-leakage machine learning pipeline for forecasting national-scale **Solar** and **Wind** power generation (in MW) using 10-second SCADA grid telemetry from **September 2021 to June 2025** (~1.3 GB across 29 Excel workbooks).

Developed as part of **Energy System Analytics (EE1331)** at the **National Institute of Technology Warangal (NIT Warangal)**, Department of Electrical Engineering.

---

## 📋 Project Overview

| Attribute | Details |
| :--- | :--- |
| **Course** | Energy System Analytics (EE1331) |
| **Department** | Department of Electrical Engineering, NIT Warangal |
| **Authors** | Krish Patel (`24EEB0B45`), Obaidullah (`24EEB0B39`) |
| **Faculty Advisor** | Prof. Debasmita Panda |
| **Dataset** | National Grid SCADA Telemetry (29 Excel workbooks, Sep 2021 – Jun 2025) |
| **Processed Horizon** | 33,432 hourly timestamps (`2021-09-01 00:00` to `2025-06-24 23:00`) |

---

## 🚀 Key Pipeline Features

1. **High-Frequency SCADA Ingestion & Resampling**: Streams 29 monthly Excel workbooks (10-second / 5-minute intervals) and aggregates them to synchronized **1-hour** averages (`resample('1h').mean()`).
2. **Physical Telemetry Cleaning**: Clips negative midnight sensor drift (down to `-24 MW`) to `0.0 MW` and enforces nighttime solar zeroing (`20:00–04:59`).
3. **Zero-Leakage Causal Feature Engineering**: Constructs **18 predictive features** per target (`Hour`, `DayOfWeek`, `Month`, `DayOfYear`, cyclical `sin`/`cos` encodings, autoregressive lags `t-1, t-2, t-3, t-24, t-48, t-168`, and strictly shifted `shift(1)` 6h/24h rolling mean & standard deviation).
4. **Strict Chronological Partitioning**:
   - **Training Set**: `Sep 2021 – Jun 2023` (15,864 hours)
   - **Validation Set**: `Jul 2023 – Dec 2023` (4,416 hours)
   - **Hold-Out Test Set**: `Jan 2024 – Jun 2025` (12,984 hours, untouched until final evaluation)
   - **Future Forecast**: Next `720 hours` (1-month recursive rollout)
5. **Multi-Model Benchmarking**: Compares **8 regressors** across **6 model families** (Decision Tree, Bagging, Random Forest, AdaBoost, Gradient Boosting, XGBoost, LightGBM, and Stacked Ensemble).
6. **Timestamp-Level Error Export & 1-Month Rollout**: Outputs hourly actuals, predictions, absolute errors, MAPE, and capacity-normalized errors across all 12,984 test hours, plus a 720-step recursive forecast.

---

## 📊 Results Summary

### Validation Leaderboard (Jul 2023 – Dec 2023, 4,416 Hours)

| Model | Solar RMSE (MW) | Solar MAE (MW) | Solar $R^2$ | Wind RMSE (MW) | Wind MAE (MW) | Wind $R^2$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **XGBoost** | **812.25** | **442.16** | **0.9967** | 672.76 | 432.27 | 0.9877 |
| **LightGBM** | 845.77 | 457.71 | 0.9964 | 594.10 | 408.10 | 0.9904 |
| **Gradient Boosting** | 899.38 | 482.74 | 0.9960 | **561.20** | **393.29** | **0.9914** |
| **Stacked Ensemble** | 956.96 | 509.12 | 0.9954 | 588.16 | 411.93 | 0.9906 |
| **Random Forest** | 960.06 | 505.77 | 0.9954 | 578.47 | 399.36 | 0.9909 |
| **Bagging** | 1,013.82 | 533.50 | 0.9949 | 572.09 | 397.01 | 0.9911 |
| **Decision Tree** | 1,325.58 | 679.60 | 0.9912 | 748.41 | 511.68 | 0.9848 |
| **AdaBoost** | 1,718.16 | 954.36 | 0.9853 | 1,017.75 | 737.87 | 0.9719 |

*Best validated models selected for out-of-sample testing: **XGBoost** (Solar) and **Gradient Boosting** (Wind).*

### Out-of-Sample Test Performance (Jan 2024 – Jun 2025, 12,984 Hours)

| Target | MAE (MW) | RMSE (MW) | WAPE (%) | Capacity NMAE (%) | $R^2$ Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Solar** | 2,217.40 | 5,422.30 | 14.19% | 3.43% | 0.9251 |
| **Wind** | 408.74 | 572.76 | 4.60% | 1.39% | 0.9900 |
| **Total Renewable** | 2,376.70 | 5,452.07 | 9.69% | 2.92% | 0.9218 |

---

## 📈 Sample Visualizations

All curated high-resolution charts are stored in `24EEB0B39, 24EEB0B45/Graphs/`:

- `01_solar_actual_vs_predicted_timestamp.png` — Solar Actual vs. Predicted over timestamps with residual & capacity error panels
- `02_wind_actual_vs_predicted_timestamp.png` — Wind Actual vs. Predicted over timestamps with residual & capacity error panels
- `03_total_renewable_actual_vs_predicted_timestamp.png` — Total Combined Renewable Actual vs. Predicted over timestamps
- `04_next_1_month_future_forecast.png` — 720-hour (1-month ahead) recursive forecast
- `05_model_benchmark_comparison.png` — Validation RMSE benchmark across all 8 models
- `06_diurnal_24hour_cycle.png` — 24-hour average diurnal cycle (Solar midday peak vs. Wind evening ramp)
- `07_long_term_generation_timeline.png` — Multi-year generation timeline (2021–2025)
- `08_monthly_seasonal_generation_distribution.png` — Monthly boxplots confirming monsoon wind surges (Jun–Aug)

---

## 📁 Repository Structure

```text
├── README.md
├── Renewable_Energy_Forecasting.ipynb               # End-to-end Google Colab / Jupyter notebook
├── Renewable_Energy_Forecasting_Official_Report.pdf # Formal monochrome technical project report
├── Renewable_Energy_Forecasting_Presentation.pptx   # Project presentation deck
├── process_data.py                                  # Raw 10s SCADA Excel -> 1h CSV preprocessing
├── generate_deliverables.py                         # Full ML training, evaluation, CSV & plot generation
├── render_clean_plots.py                            # High-DPI plot rendering script
├── generate_academic_plots.py                       # Monochrome figures for the official report
├── build_official_report.py                         # ReportLab script to compile the PDF report
├── generate_notebook.py                             # Script that builds the Colab notebook
├── pre2024_hourly_solar_wind.csv                    # Cached clean hourly data (Sep 2021 – Dec 2023)
├── jan2024_jun2025_solar_wind.csv                   # Cached clean hourly test data (Jan 2024 – Jun 2025)
└── 24EEB0B39, 24EEB0B45/
    ├── Code generated CSV outputs/                  # Error CSVs, 1-month forecast & benchmark metrics
    ├── Dataset/                                     # 29 raw SCADA Excel workbooks
    ├── Graphs/                                      # 8 curated 300-DPI plots
    ├── Python Code.ipynb                            # Google Colab notebook
    └── Report.pdf                                   # Official project report
```

---

## 🛠️ How to Run

### 1. Local Python Environment

Install dependencies:
```bash
pip install xgboost lightgbm scikit-learn pandas openpyxl matplotlib seaborn statsmodels reportlab
```

Run the full ML pipeline, generate predictions, CSVs, and plots (uses the cached hourly CSVs for fast execution in under a minute):
```bash
python generate_deliverables.py
```

*(Optional)* If you want to re-process the raw 10-second Excel files from scratch:
```bash
python process_data.py
```

### 2. Google Colab (via Google Drive or ZIP Upload)

1. Open [Google Colab](https://colab.research.google.com/) and upload `Renewable_Energy_Forecasting.ipynb`.
2. **Option A — Google Drive**:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   DATA_DIR = '/content/drive/MyDrive/Electricity Demand, Solar and Wind Generation Data'
   ```
3. **Option B — Uploaded ZIP / CSVs**:
   Upload `pre2024_hourly_solar_wind.csv` and `jan2024_jun2025_solar_wind.csv` (or your dataset `.zip`) to the Colab session and set:
   ```python
   DATA_DIR = './'
   ```
4. Run all cells sequentially.

---

## 📄 Generated Output Files

Located in `24EEB0B39, 24EEB0B45/Code generated CSV outputs/`:

- **`jan2024_june2025_timestamp_percentage_errors.csv`** — Hourly evaluation across all 12,984 test timestamps (`Timestamp`, `Solar_Actual (MW)`, `Solar_Predicted (MW)`, `Solar_Abs_Error (MW)`, `Solar_Percentage_Error (%)`, `Solar_Capacity_Normalized_Error (%)`, and equivalent columns for `Wind` and `Total`).
- **`next_1_month_renewable_forecast.csv`** — 720-hour future forecast for Solar, Wind, and Total Renewable generation.
- **`model_validation_benchmark_metrics.csv`** — Validation RMSE, MAE, $R^2$, and training time for all 8 models.
- **`test_set_overall_error_summary.csv`** — Aggregated test-set metrics summary.

---

## ⚠️ Note for GitHub Upload

The 29 raw `.xlsx` SCADA files total **~1.3 GB** (some individual files are ~48 MB). Standard GitHub repositories have a 100 MB per-file limit and recommend keeping repository size light. Consider excluding `*.xlsx` and `24EEB0B39, 24EEB0B45/Dataset/` via `.gitignore` (or using Git LFS) while keeping the preprocessed `.csv` files, notebooks, scripts, plots, and PDF report in the repository.
