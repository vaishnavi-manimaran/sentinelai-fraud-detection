# SentinelAI: Fraud Pattern Analysis & Risk Scoring Pipeline
An end-to-end data analytics project on the PaySim synthetic mobile money dataset, built to identify fraud patterns, quantify them with SQL, and evaluate whether they hold up as genuine signals versus artifacts of how the data was simulated.

Dataset: PaySim1 (Synthetic Financial Datasets For Fraud Detection), ~6.36M transactions, 30 simulated days. Stack: Databricks (Free Edition, serverless), PySpark, Delta Lake, SQL, MLlib (Random Forest).



Power BI dashboard built on the fraud pattern analysis output. To interact with the live report (filters, drill-throughs), download SentinelAI_Fraud_Dashboard.pbix and open it in Power BI Desktop.
---

## 1. Pipeline Architecture

- **Bronze layer:** raw CSV loaded untouched into `bronze_paysim_transactions` (6,362,620 rows, 11 columns) — preserved as source of truth.
- **Silver layer:** derived analytical columns added — `day_num` / `hour_of_day` (pseudo-timestamp from `step`), `orig_drained` (origin account fully emptied), `dest_looks_hollow` (destination account balance zero before and after), `is_fraud_eligible_type` (TRANSFER/CASH_OUT flag).
- **Note on time:** PaySim has no real calendar date — `step` is an hour counter (1–744). `hour_of_day` is a stated modelling assumption, not real-world time-of-day data.

## 2. Business Questions & Findings

### Q1: Which transaction types and amount ranges carry the highest fraud rate?
Fraud only ever occurs in **TRANSFER** and **CASH_OUT** transactions. TRANSFER has a higher fraud *rate* (0.77% vs 0.18% for CASH_OUT), but CASH_OUT fraud involves far larger amounts — fraudulent CASH_OUT transactions average **$1,455,103** vs. **$176,274** for legitimate ones (~8x larger). Fraud in this data shows up as unusually large transactions, not ones hiding among normal-sized activity.

### Q2: Does draining the origin account to zero correlate with fraud?
Strongly — fraud rate jumps from 0.003% to 0.43% (CASH_OUT) and 0.05% to 1.72% (TRANSFER) when the origin account is fully drained.
**Caveat:** PaySim's fraud simulation is documented to typically drain the full balance as part of how fraud cases are generated. This finding is valid and worth reporting, but it should be framed as reflecting the simulator's fraud mechanic, not as an independently discovered subtle pattern.

### Q3: Does fraud cluster at certain hours?
Fraud **count** stays roughly flat across all 24 simulated hours (~300–375 cases/hour). What changes dramatically is legitimate transaction volume, which collapses overnight (hours 3–6: as few as ~512 total transactions vs. ~200,000 during the day). Because fraud count doesn't drop with legitimate volume, the fraud *rate* spikes to 41–58% during these quiet hours — not because fraud increases at night, but because it becomes a much larger share of a much smaller pool of activity. This distinction (rate vs. count) is the single most important methodological finding in the project.

### Q4: Do destination accounts show unusual balance patterns?
For TRANSFER transactions, a "hollow" destination account (zero balance before and after) corresponds to a **97.46%** fraud rate — an extremely strong signal.
**Caveat:** this closely reflects PaySim's documented fraud pattern (transfer to an empty/new account, then immediately cash out), so it is closer to a fingerprint of the simulation's fraud mechanic than an independently surprising discovery. Still a legitimate and reportable finding — the fraud mechanic itself (transfer-then-drain) is realistic — but it should be framed accordingly.

## 3. Model: Random Forest Classifier

- **Training approach:** trained on a balanced sample (all ~8,213 fraud cases + a random non-fraud sample, ~35,662 rows total) to avoid the model trivially predicting "not fraud" given the extreme (0.13%) natural imbalance.
- **Evaluation approach:** tested on a held-out sample preserving the *real* fraud imbalance (414,704 transactions, 1,271 real fraud cases) — this is what makes the evaluation numbers honest rather than inflated by an artificially balanced test set.

**Results:**

| Metric | Value | Meaning |
|---|---|---|
| Recall | 90.72% | Catches 1,153 of 1,271 real fraud cases; misses 118 |
| Precision | 32.73% | Of all flagged transactions, ~1 in 3 is actually fraud |
| False Positives | 2,370 | Legitimate transactions incorrectly flagged |
| F1 Score | 0.481 | Reflects the precision/recall tradeoff below |

**Business interpretation:** the model is tuned toward minimizing missed fraud at the cost of a higher false-alarm rate — roughly 2 false alarms for every real fraud case caught. For a risk/fraud team, this is a genuine operational tradeoff to weigh explicitly: a ~3x increase in review workload in exchange for catching 90% of fraud versus a lower rate. This is a business decision, not just a model-tuning detail.

## 4. Feature Importance

| Feature | Importance | Note |
|---|---|---|
| `oldbalanceOrg` | 0.322 | Raw starting balance — strongest predictor |
| `dest_looks_hollow` | 0.196 | Confirms Q4, though see caveat above |
| `newbalanceDest` | 0.131 | |
| `hour_of_day` | 0.111 | Model appears to use this as a proxy for "unusual activity relative to typical volume at that hour," consistent with the Q3 finding — not a claim that fraud itself is time-driven |
| `orig_drained` (boolean) | 0.070 | Ranks lower than the raw balance it's derived from — the raw number carries more signal than the simplified flag |
| `amount`, `type`, `oldbalanceDest`, `newbalanceOrig` | 0.03–0.06 each | Secondary contributors |

No single feature dominates the model; the top four features collectively drive most decisions, and all are explainable, transaction-level signals rather than artifacts.

## 5. Power BI Dashboard

A six-chart, six-KPI dashboard built on top of the Gold layer, connected via **DirectQuery** (live-connected to the Databricks SQL Warehouse, not a static export) — same pattern used for the RTH Transport Pipeline dashboard.

![SentinelAI Dashboard](dashboard_screenshot.png)

**KPI row:** Total Fraud Cases, False Alarms, Fraud Caught, Missed Fraud, Recall %, Precision % — giving both the raw confusion-matrix counts and the derived model-quality metrics at a glance.

**Charts:**
1. **Overall Fraud Rate by Transaction Type** — confirms Q1 (TRANSFER 0.75% vs. CASH_OUT 0.20%), calculated as a true weighted rate (total fraud ÷ total transactions), not a naive average across hourly buckets — an earlier build mistake caught and corrected during construction (see note below).
2. **Origin Drained vs. Destination Hollow Rate by Type** — visualizes Q2 and Q4, correctly volume-weighted via `AVERAGEX` over row-level transactions rather than averaging pre-aggregated hourly percentages.
3. **Transaction Volume vs. Fraud Count by Hour** — the strongest chart in the dashboard; visually shows legitimate volume (bars) collapsing overnight while fraud count (line) stays flat, making the Q3 rate-vs-count distortion finding immediately legible without a paragraph of explanation.
4. **Model Feature Importance** — the Random Forest's 9 features, entered as a static reference table since Power BI can't pull live feature importances from a trained Spark model.
5. **Model Prediction Outcomes** — donut breakdown of True Positive / False Positive / Missed Fraud / Correctly Cleared, making explicit that ~99% of the chart is the (correct, expected) "nothing happened" case.
6. **Average Transaction Amount: Fraud vs. Legitimate** — visualizes the Q1 amount-gap finding directly (fraudulent CASH_OUT transactions average ~8x larger than legitimate ones).

**Build notes worth keeping for future reference:** two charts initially showed incorrect numbers because (a) a measure was accidentally connected to a field from an unrelated table with no data relationship between them, and (b) an early attempt averaged an already-aggregated hourly percentage column instead of computing a volume-weighted rate directly from row-level data. Both were caught by cross-checking chart output against the original SQL results from Section 2, and fixed by rebuilding the affected measures with `AVERAGEX`/`DIVIDE` over the raw `gold_flagged_transactions` table. Worth mentioning in an interview as an example of catching a subtly wrong number before it shipped, not as a mistake to hide.

## 6. Honest Limitations

- PaySim is synthetic — fraud patterns reflect how the simulator was designed to generate fraud, not necessarily all real-world fraud behavior.
- `hour_of_day` is derived from a simulation step counter, not a real timestamp.
- `dest_looks_hollow` and `orig_drained` are strong predictors partly *because* they closely track the simulator's fraud-generation logic — this is stated explicitly rather than presented as independently surprising discoveries.
- Precision (32.7%) means real-world deployment would require a human review layer, not fully automated blocking, given the false-positive rate.
