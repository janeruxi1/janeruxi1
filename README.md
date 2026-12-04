# 👋 Hi, I'm Xi Ru
**Data Scientist.** I turn experiments, causal analysis, models and forecasts into decisions a business can act on, and I say how sure we are.

**5 years in insurance analytics:** campaign targeting and retention in sales and marketing, then book-of-business profitability on a portfolio management team. The projects below are public proof of the methods I use at work.

📍 Redmond, Washington · 💼 Open to Senior Data Scientist and Data Scientist roles: decision science, experimentation, pricing and marketplace, risk, forecasting, applied ML · 📫 [ruthruxi@gmail.com](mailto:ruthruxi@gmail.com) · [LinkedIn](https://www.linkedin.com/in/xiru)

---

## ⏱️ The portfolio in one minute

Nine end-to-end projects. Each starts from a business question, ends with a written recommendation, and is checked by CI: tests, a rerun of the analysis, and a check that every number in the docs matches the recorded results.

| Project | The decision | Core methods | Data | Links |
|---|---|---|---|---|
| 🚦 [NYC congestion toll](https://github.com/janeruxi1/nyc-congestion-toll-causal-impact) | Should taxi and ride-hail operators offset the new toll? | Difference-in-differences, HonestDiD, synthetic control | **Real**: 1.3B NYC trips | [Demo](https://janeruxi1-nyc-congestion-toll-causal-impact.streamlit.app/) · [Memo](https://github.com/janeruxi1/nyc-congestion-toll-causal-impact/blob/main/reports/decision_memo.md) |
| 🚕 [Driver pay pricing](https://github.com/janeruxi1/ridehail-driver-pay-optimization) | What should a ride-hail platform pay a driver per trip? | Double ML, Bayesian hierarchical model, mixed-integer optimization, FastAPI/Docker | **Real**: 360M NYC trips (+ simulated driver choices) | [Demo](https://janeruxi1-ridehail-driver-pay-optimization.streamlit.app/) · [Memo](https://github.com/janeruxi1/ridehail-driver-pay-optimization/blob/main/reports/decision_memo.md) |
| 💳 [Card fraud decisioning](https://github.com/janeruxi1/card-fraud-decisioning) | Approve, decline or review each payment? | Leakage audit, gradient boosting, calibration, expected-cost policy, drift monitoring | **Real**: 590k payments (IEEE-CIS) | [Demo](https://janeruxi1-card-fraud-decisioning.streamlit.app/) · [Memo](https://github.com/janeruxi1/card-fraud-decisioning/blob/main/reports/decision_memo.md) |
| 🔎 [RAG evaluation and ticket routing](https://github.com/janeruxi1/StreamFlix-RAG-evaluation) | Is the LLM support assistant ready for a pilot? | Golden-set design, validated LLM-as-judge, fine-tuned transformer classifier with calibrated hand-off | Synthetic help centre; **real** Banking77 tickets | [Demo](https://janeruxi1-streamflix-rag-evaluation.streamlit.app/) · [Memo](https://github.com/janeruxi1/StreamFlix-RAG-evaluation/blob/main/reports/decision_memo.md) |
| 🧪 [A/B testing on real experiments](https://github.com/janeruxi1/ab-testing-real-experiments) | Which e-mail to send, and how far to trust a winning test? | Pre-registered readout, SRM, CUPED-style adjustment, Holm, empirical-Bayes shrinkage | **Real**: 64k-customer e-mail test; 22,743 Upworthy tests | [Demo](https://janeruxi1-ab-testing-project.streamlit.app/) · [Memo](https://github.com/janeruxi1/ab-testing-real-experiments/blob/main/reports/decision_memo.md) |
| 💸 [Churn and retention offers](https://github.com/janeruxi1/churn-uplift-decisioning) | Who will churn, and is a retention offer worth it? | Out-of-time churn model, survival-based lifetime value, doubly robust readout, uplift models | **Real**: 2M KKBox subscriptions; 11,896-customer retention experiment | [Demo](https://janeruxi1-churn-uplift-decisioning.streamlit.app/) · [Memo](https://github.com/janeruxi1/churn-uplift-decisioning/blob/main/reports/decision_memo.md) |
| 🏠 [US home values: forecast and rate stress](https://github.com/janeruxi1/housing-hierarchical-forecast) | Where should a lender limit housing exposure over the next 12 months? | Hierarchical forecasting (MinTrace), rolling-origin backtest, pre-registered final test, rate-shock stress test | **Real**: Zillow index, 1,371 counties | [Demo](https://janeruxi1-housing-hierarchical-forecast.streamlit.app/) · [Memo](https://github.com/janeruxi1/housing-hierarchical-forecast/blob/main/reports/decision_memo.md) |
| 🏨 [Hotel search ranking](https://github.com/janeruxi1/Hotel-Search-Ranking) | Which ranking change deserves an A/B test slot? | Causal effect from randomized logs, conditional logit, LambdaMART, test sizing | **Real**: 9.9M Expedia impressions | [Demo](https://janeruxi1-hotel-search-ranking.streamlit.app/) · [Memo](https://github.com/janeruxi1/Hotel-Search-Ranking/blob/main/reports/decision_memo.md) |
| 🧮 [Product analytics in SQL](https://github.com/janeruxi1/ecommerce-sql-product-analytics) | Where does checkout leak, why did revenue fall, did the test win? | BigQuery SQL: funnels, sessionization, cohorts, north-star metric, A/B readout | GA4 sample (real, obfuscated) + theLook | [Cases](https://github.com/janeruxi1/ecommerce-sql-product-analytics#the-cases) |

**Short on time?** Read the [congestion toll memo](https://github.com/janeruxi1/nyc-congestion-toll-causal-impact/blob/main/reports/decision_memo.md) (causal inference on real data), the [driver pay README](https://github.com/janeruxi1/ridehail-driver-pay-optimization) (model to deployed service), and the [fraud decision table](https://github.com/janeruxi1/card-fraud-decisioning/blob/main/docs/results.md#the-decision) (a model score turned into dollars).

---

## 🧭 What a senior data scientist does, and where to see it

| Responsibility | Where to see it |
|---|---|
| **Frame the question first** | Every project opens with a brief and a decision rule; in hotel ranking and RAG the rule was committed to git before the results existed. |
| **Find the causal effect without an experiment** | Congestion toll: three methods that check each other, seven placebo dates, HonestDiD sensitivity. |
| **Design the experiment the decision needs** | Hotel ranking: a multi-arm test sized by its guardrail. Driver pay: a switchback test. Churn: a "randomized" campaign that wasn't, caught by a balance check. |
| **Push back on the easy answer** | Congestion toll: the quick comparison shows −2.6%, but the year before the toll shows −4.4%, so the memo says "no detectable effect". |
| **Put a dollar value on a model** | Fraud: the decision layer alone saves $1,152 per 1,000 payments with the same model. Home values: a 1-point rate rise priced at $0.45 to $1.2 trillion. |
| **Build at production scale** | DuckDB, PySpark and AWS Athena over billions of rows; a FastAPI service in Docker with CD; CI that reruns every notebook. |
| **Own mistakes in the open** | RAG documents a miscounted refusal check and its fix; housing reports a pre-registered test its 12-month forecast failed, and narrows the claim. |

---

## 🌟 Featured projects

### 🚦 Did NYC's Congestion Toll Cut Taxi and Uber/Lyft Trips?
[![CI](https://github.com/janeruxi1/nyc-congestion-toll-causal-impact/actions/workflows/ci.yml/badge.svg)](https://github.com/janeruxi1/nyc-congestion-toll-causal-impact/actions) [![Live Demo](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?logo=streamlit)](https://janeruxi1-nyc-congestion-toll-causal-impact.streamlit.app/)

- **Answer:** across 1.3 billion trips, no detectable effect on trips in year one: **+1.0% (95% CI −0.3% to +2.3%)**. Trips got 5.0% faster and shared-ride requests fell 12.7%.
- **Why the quick answer is wrong:** 2025 vs 2024 shows −2.6%, but the same comparison a year earlier, with no toll, shows −4.4%. Stress-tested with placebo dates, a wild cluster bootstrap and HonestDiD.

### 🚕 Driver Pay Pricing in a Ride-Hailing Marketplace
[![CI](https://github.com/janeruxi1/ridehail-driver-pay-optimization/actions/workflows/ci.yml/badge.svg)](https://github.com/janeruxi1/ridehail-driver-pay-optimization/actions) [![Live Demo](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?logo=streamlit)](https://janeruxi1-ridehail-driver-pay-optimization.streamlit.app/)

- **Result:** a mixed-integer pay policy earns **+3.7% margin per request** on held-out months with rider-wait, acceptance and driver-earnings guardrails met; cutting pay to the legal floor looks like +27% but breaks all three.
- **Causal effect of pay:** raw history credits pay with half its true effect; double ML and a randomized pay test each recover it. Served by a FastAPI quote service in Docker.

### 💳 Card Fraud: From a Score to a Decision
[![CI](https://github.com/janeruxi1/card-fraud-decisioning/actions/workflows/ci.yml/badge.svg)](https://github.com/janeruxi1/card-fraud-decisioning/actions) [![Live Demo](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?logo=streamlit)](https://janeruxi1-card-fraud-decisioning.streamlit.app/)

- **Leakage found first:** a random hold-out would credit the model with 74% of fraud from recognizing repeat fraudsters, versus 16% in later months; every result is on later months.
- **Decision in dollars:** an expected-cost policy costs **$3,430 per 1,000 payments** vs $5,795 for approving all; the decision layer alone saves **$1,152** [95% CI $794–$1,534].

### 🔎 Is an LLM Support Assistant Safe to Pilot?
[![CI](https://github.com/janeruxi1/StreamFlix-RAG-evaluation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/janeruxi1/StreamFlix-RAG-evaluation/actions/workflows/ci.yml) [![Live Demo](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?logo=streamlit)](https://janeruxi1-streamflix-rag-evaluation.streamlit.app/)

- **Safety first:** the `cited` prompt refused **25 of 25** unanswerable questions with **0** fabricated citations; the `naive` prompt declined only 10 of 25. The LLM judge was validated on known cases before any score was used.
- **Ticket routing:** on 3,080 real banking tickets, a fine-tuned BGE-small model routes 97% automatically at 95% accuracy, against 66.6% for a zero-shot gpt-4o-mini.

### 🧪 A/B Testing on Real Experiments: One Test to Rollout, 22,743 as a Programme
[![CI](https://github.com/janeruxi1/ab-testing-real-experiments/actions/workflows/ci.yml/badge.svg)](https://github.com/janeruxi1/ab-testing-real-experiments/actions) [![Live Demo](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?logo=streamlit)](https://janeruxi1-ab-testing-project.streamlit.app/)

- **One test, plan to rollout:** with the analysis plan committed first, the men's e-mail lifts spend **+$0.77 per customer** (95% CI +0.48 to +1.05), about $207 per 1,000 e-mailed; a segment-targeting policy that won the search failed on held-out customers.
- **Trust in a testing programme:** a routine sample-ratio check flags **70%** of headline tests in Upworthy's known broken-randomization window and 0.5% outside it, and only **47%** of a winning headline's lift survives on fresh traffic.

### 💸 Churn and Retention Offers
[![CI](https://github.com/janeruxi1/churn-uplift-decisioning/actions/workflows/ci.yml/badge.svg)](https://github.com/janeruxi1/churn-uplift-decisioning/actions) [![Live Demo](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?logo=streamlit)](https://janeruxi1-churn-uplift-decisioning.streamlit.app/)

- **Who churns:** an out-of-time LightGBM model on 2 million KKBox subscriptions reaches **60%** of churners in its top 10% of scores (PR-AUC 0.594 against a 9.0% churn rate).
- **Is the offer worth it:** a real retention call shows no detectable effect, **−0.49 points** of churn (95% CI −1.49 to +0.51), after a balance check showed the "randomized" hold-out wasn't random; the memo recommends a 256-per-arm test, not a rollout.

---

## 🛠️ Skills
- **Causal inference and experimentation:** DiD and event studies, HonestDiD, synthetic control, double ML, uplift; power analysis, SRM, CUPED, Bayesian A/B, switchback and multi-arm designs
- **ML and forecasting:** LightGBM/XGBoost, learning to rank, calibration, SHAP, survival analysis, hierarchical forecasting with backtests; PyTorch fine-tuning for text classification; LLM evaluation
- **Decision science:** expected-cost policies, budget allocation, mixed-integer optimization, simulation, offline policy evaluation
- **Data and engineering:** Python, SQL (BigQuery, DuckDB, SQL Server, Oracle), PySpark, Databricks, AWS (S3, Athena), FastAPI, Docker, MLflow, pytest, GitHub Actions, Power BI, Tableau

---

## 🎯 How I work
- **Start from the decision.** Agree the question, the metric and the guardrails before touching the data.
- **Try to break my own result.** Placebo tests, backtests and known-truth simulations before reporting a number.
- **Report uncertainty in plain words.** "No detectable effect" is an answer too.

📫 [LinkedIn](https://www.linkedin.com/in/xiru) · [Email](mailto:ruthruxi@gmail.com). If you're hiring for experimentation, causal inference, pricing, risk, forecasting or applied ML work, I'd be glad to talk.
