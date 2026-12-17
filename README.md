# 14 HR: Employee Attrition Prediction and Staff Performance

Use cases: employee attrition prediction, staff performance.

## 1. Problem framing

Monthly risk score per employee (leave in next 6-12 months) with drivers, for HR business partners; aggregated views for managers. Staff performance: agent summarises KPIs and feedback into a draft review; humans rate.

## 2. SOTA summary

Gradient-boosted trees with SHAP explanations are the standard; 2025 papers add class-imbalance handling (GAN oversampling) and transformer encoders, mostly on the IBM HR Analytics synthetic dataset, which overstates accuracy. Real-company studies (an Italian financial corporation in ESWA 2025) are rarer and more useful. Calibration and fairness matter more than AUC.

## 3. Recommended approach

1. LightGBM with calibrated probabilities + SHAP; exclude protected attributes and audit for proxy bias.
2. Report at team level by default; individual scores only to HR.
3. LLM agent drafts performance summaries from structured KPIs; never assigns the rating.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | Pavithran and Vadivel, explainable attrition risk scoring, [Frontiers in Big Data 8:1699561](https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2025.1699561/full) | Calibrated risk scores, SHAP, LIME | [V] |
| 2026 | AL-Ali et al., ML + XAI for attrition in HR analytics, [MDPI Information 17(2) 208](https://www.mdpi.com/2078-2489/17/2/208) | OverTime, JobLevel, JobSatisfaction top drivers | [V] |
| 2025 | Baydili and Tasci, XAI-powered attrition models, [Systems 13(7) 583](https://mdpi.com/2079-8954/13/7/583) | GAN + Transformer + SHAP pipeline | [V] |
| 2025 | Manafi Varkiani et al., predicting attrition in an Italian financial corporation, Expert Systems With Applications 272, 126575, [PDF](https://iris.unimo.it/retrieve/1a85d31b-9991-46f0-9a3e-a0e767e90882/MANAFI_PATTARIN_FABBRI_FANTONI_2025.pdf) | Real financial-sector data | [V] |
| 2025 | Chaudhary et al., ML for employee churn with SHAP, [J. Innovation and Knowledge 10, 100700](https://www.elsevier.es/en-revista-journal-innovation-knowledge-376-pdf-download-S2444569X25000502) | Algorithm comparison | [V] |

## 5. Case studies

- None with bank-published metrics found.

## 6. POC metrics

AUC, calibration, precision at top 10% risk, stability over time, fairness gaps across gender and region.

## 7. Risks and open questions

- Ethics and labour relations: HR policy before any model.
- HRMS data availability (tenure, transfers, promotions, leave, exits).

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
