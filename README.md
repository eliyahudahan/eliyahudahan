# Eliyahu Dahan

Data Scientist — Time Series & Anomaly Detection | GT-First

Self-taught. Building ML systems — data, models, dashboards, APIs, Docker. I validate feasibility (API, labels, GT) before every project. When GT exists — full validation. When it doesn't — documented task mismatch + alternative validation.

Open to Data Scientist roles across industries.

## Projects

🚆 **Metrodorf v2** — Train Delay (Infrabel) | *In development*
- 45.6M records, line IC 16-1. GT: DELAY_ARR. Target: ≥360s (KPI P.II1).
- Baseline: persistence t-1 (F1=0.8886). LightGBM: F1=0.9252 (+3.66 pp).
- Leakage removed (0.97→0.92).
- *Status: model + dashboard complete. Tests, API, Docker pending.*
🔗 github.com/eliyahudahan/metrodorf

⚓ **Deviative** — Maritime Anomaly Detection (AIS) | *In development*
- 14M pairs → 2,221 anomalies (1.04%). 43× noise reduction.
- GT: Task Mismatch documented. Alternative validation: stability, sensitivity, 45 tests.
- Physics-based DCPA/TCPA · PostgreSQL · PyDeck dashboard.
- *Status: model + dashboard + 45 tests complete. API/Docker pending.*
🔗 github.com/eliyahudahan/deviative

🌿 **Energium** — Wind Forecast Correction (Energinet, DK1) | *In development*
- Residual learning: LightGBM (MAE 97.29, Skill +84.9%).
- GT: ProductionConsumptionSettlement. Baseline: ForecastDayAhead. Test: Jan 2026 (locked).
- Leakage removed (70-80 MWh). Walk-forward CV validated (12 folds, mean MAE 103.52).
- *Status: model + dashboard + API + Docker complete. Deploy pending.*
🔗 github.com/eliyahudahan/energium

## Tech decisions
- Metrodorf/Energium: Parquet (single table, no JOINs).
- Deviative: PostgreSQL (JOINs between pairs/encounters/states).
- Principle: simplest tool that fits the data model.

## Stack
Python · Pandas · Scikit-learn · LightGBM · PyTorch · Streamlit · PostgreSQL · pytest · Git · FastAPI · Docker

## Next
MLOps (CI/CD, MLflow, Evidently) → LLMs (RAG, Agents, Eval)

## Methodology
GT validation · Target before modeling · Time-series split · Leakage detection · Threshold from validation · Documented limitations