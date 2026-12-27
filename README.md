# Eliyahu Dahan

**Data Analyst / Junior Data Scientist | Time Series · Python · SQL | Deployed End-to-End ML Demo**

Self-taught. Building data projects — from EDA and features to models, dashboards, and automated tests. One project is deployed end-to-end (FastAPI + Docker + Fly.io + CI/CD + Streamlit). I validate feasibility before starting (API, labels, ground truth). When GT exists — full validation; when it doesn't — documented task mismatch + alternative validation.

Open to Data Analyst / Junior Data Scientist / BI roles in the Tel Aviv–Herzliya area.

---

## Projects

### 🌿 Energium — Wind Forecast Correction (Energinet, Denmark) | **Deployed End-to-End ML Demo (Historical Data)**
Residual learning (LightGBM) correcting Energinet's official day-ahead wind forecast.
- **Test set (Jan 2026):** MAE **102.85 MWh** vs 645.24 MWh baseline (**84.06% lower error**).
- **Validation & Leakage controls:** `gap=168` in Walk-Forward CV as a conservative guard around `lag_168h`; fixed rolling/diff leakage with `actual.shift(1)`; 20 features; independently verified by `check_mae.py` (difference 0.0000).
- **Up-Ramp hours** (n=242): mean bias +760.23 → +9.77 MWh; MAE 788.42 → 161.92 MWh.
- **Deployed:** FastAPI (Docker) on Fly.io, Swagger UI, Streamlit dashboard, GitHub Actions CI/CD (historical Jan 2026 test set).
- **Limitations:** DK1 only (DK2 out of scope); residual serial correlation (Ljung-Box p<0.0001); distribution drift +61% train→test; curtailment removed.

🔗 **Live API:** https://energium-api.fly.dev/ · **Swagger:** https://energium-api.fly.dev/docs · **Dashboard:** https://energium-gjycdxdjrzifbxjk6jt4zo.streamlit.app/
🔗 **Repo:** https://github.com/eliyahudahan/energium

### 🚆 Metrodorf — Train Delay Prediction (Infrabel, Belgium) | **Predictive Modeling + Dashboard**
Portfolio project predicting train delays on line IC 16-1 (Brussels ↔ Luxembourg).
- **45.6M training records** processed via chunked reads (`pd.read_csv`, `chunksize=100_000`) — no full-data load in RAM. Modeled 1.07M rows for line IC 16-1.
- **GT:** `DELAY_ARR` (measured in seconds). **Target:** ≥360s late (6 min, official KPI P.II1).
- **Test set (Jan 2025):** LightGBM **F1=0.9252** vs persistence baseline F1=0.8886 (**+3.66 pp**). LSTM F1=0.9110 did not justify complexity.
- **Leakage fix:** caught and removed (F1 0.97 → 0.92).
- **Limitations:** single line (IC 16-1); other lines out of scope; no production deployment.

🔗 **Dashboard:** https://metrodorf-6qxjae77w35b9xhjpilwxc.streamlit.app/ · **Repo:** https://github.com/eliyahudahan/metrodorf

### ⚓ Deviative — Maritime Encounter Detection (AIS, San Pedro Bay) | **Exploratory + Geospatial**
Portfolio project for maritime anomaly detection via physics-based DCPA/TCPA.
- **199K AIS records** → ~14M vessel-pair evaluations → **2,221 anomaly candidates** (1.04%).
- **GT:** no public ground truth — documented task mismatch (4 datasets reviewed). Validated via stability, sensitivity, and manual cases.
- **Stack:** PostgreSQL, PyDeck geospatial dashboard, **45 pytest tests** (unit + integration).
- **Limitations:** no labeled GT; anomaly definition is threshold-based (DCPA/TCPA); San Pedro Bay only.

🔗 **Dashboard:** https://deviative-78pbkz3ortv2d6kqvpzfhw.streamlit.app/ · **Repo:** https://github.com/eliyahudahan/deviative

---

## Experience
**Independent Data Projects — Data Analyst / Junior Data Scientist** · Self-directed · 2025–Present · Herzliya, Israel
Building three independent data projects from scratch on real-world datasets (one deployed end-to-end, two with dashboards). Focus on data quality, leakage prevention, time-series validation, and automated tests.

---

## Tech Decisions
- **Metrodorf / Energium:** Parquet (single table, no JOINs).
- **Deviative:** PostgreSQL (JOINs between pairs, encounters, states).
- **Principle:** simplest tool that fits the data model.

## Stack
Python · SQL (PostgreSQL, DuckDB) · pandas · NumPy · Parquet · scikit-learn · LightGBM · statsmodels · Streamlit · Plotly · PyDeck · FastAPI · Docker · Git · pytest · GitHub Actions

## Methodology
GT validation · Target before modeling · Time-series split · Walk-Forward CV with gap · Leakage detection · Threshold from validation · Ljung-Box · KS test · Diebold-Mariano · Documented limitations

## Next
MLOps (MLflow, Evidently, monitoring) → LLMs (RAG, Agents, Eval)