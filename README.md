# NYC Airbnb Fraud Detection

This project identifies potentially fraudulent or non‑compliant Airbnb listings by matching ~49K listings with NYC Housing Maintenance Code Violations. Listings are flagged based on coordinate matches and analyzed at the borough level.

## What I Did
- Cleaned and standardized Airbnb + HPD datasets
- Rounded coordinates for spatial matching
- Built a fraud_flag indicator (0/1)
- Compared borough fraud rates
- Tested differences using Chi‑Square, Welch’s ANOVA, and Logistic Regression

## Repo Structure
- `notebooks/` — main analysis
- `data/` — sample datasets + data sources
- `reports/` — project write‑up
