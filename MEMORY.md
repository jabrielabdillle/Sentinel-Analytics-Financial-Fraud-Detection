# Project memory

Updated 2026-12-12. Public repo: https://github.com/jabrielabdillle/Sentinel-Analytics-Financial-Fraud-Detection
Live demo: https://jabrielabdillle.github.io/Sentinel-Analytics-Financial-Fraud-Detection/

User authorizes public publication, free hosting, milestone PRs and merge after checks. Never provision paid services. Use Taste/Emil for frontend changes and Playwright for browser verification.

## Delivered

- PR #1: licensed synthetic generator, validation, financial core and PostgreSQL ingestion.
- PR #2: four-model chronological benchmark, pre-event features and MLflow tracking.
- PR #3: FastAPI ingestion/scoring/search, optimistic case edits, audit history and replay.
- PR #4: responsive React/TypeScript dashboard and free GitHub Pages deployment.
- PR #5: financial baselines, validation-only policy selection, descriptive PSI, delayed-label evaluation, full-dataset database proof and interview guide. Merged at 0e284c628f19489fd94e264a0378facd598f1c09.

## Evidence

25 local Python tests pass; five real PostgreSQL integration tests pass in Actions. Six Playwright tests pass including policy parity and five viewport widths. CI run 49021850352 verifies importing and replaying 170,683 records with unchanged total 960,646,092 SMU minor units. Live dashboard and zero-capacity control verified in Chrome. Local screenshots: artifacts/live-dashboard.png, dashboard-1440.png, dashboard-390.png.

Local benchmark XGBoost test AP 0.255938 on 32,254 events; CI retraining differs slightly across platforms. Always use each run's matching report and score snapshot. No synthetic financial result is realized savings.

## Limitations and follow-up boundaries

Public demo is static; browser case decisions are session-only. Backend is local and unauthenticated. Docker and optional Airflow reference are not runtime validated locally. No PBIX is created; CSV/DAX setup is supplied. Azure assessment only, no provisioned resources. Monitoring is an offline report, not operational alerts. Model hashes and MLflow artifacts provide version identity, not an automatic promotion service.

Local directory has no Git checkout; publish via GitHub connector Git objects. Python .venv; Node /private/tmp/node-v22.14.0-darwin-arm64/bin. On macOS XGBoost uses sklearn/.dylibs via DYLD_LIBRARY_PATH. Do not publish generated raw data, node_modules, local databases or credentials.

2026-12-14: Repository renamed to Sentinel-Analytics-Financial-Fraud-Detection to match the resume project title “Sentinel Analytics – Financial Fraud Detection”. Resume unchanged. Updated current links and page title.
