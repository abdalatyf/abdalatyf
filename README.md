# Abdalatyf Ahmed
**Healthcare Data Analyst & Clinical Biostatistician | Python · EHR SQL · Survival Analysis · Power BI**

🌐 **Portfolio:** [abdalatyf.com](https://abdalatyf.com) · 💼 **LinkedIn:** [linkedin.com/in/abdalatyf](https://linkedin.com/in/abdalatyf) · 📩 **Contact:** [Abdalatyfahmed@gmail.com](mailto:Abdalatyfahmed@gmail.com)

---

### What I Engineer
I build reproducible clinical biostatistics engines, HIPAA-aligned longitudinal EHR pipelines, and dimensional Star Schema BI systems—bridging formal medical domain fluency (`ICD-10-CM`, `LOINC`, `KDIGO`, `ACC/AHA`, `CMS HRRP`, `HIPAA Safe Harbor`) with production **Python 3.12, MySQL 8.0, and Power BI (`DAX`)**.

### Featured Systems & Repositories

| Repository | Domain & Dataset | Stack & Verified Highlights |
| :--- | :--- | :--- |
| **[us-hospital-vbc-hrrp-powerbi-suite](https://github.com/abdalatyf/us-hospital-vbc-hrrp-powerbi-suite)** | **US Medicare HRRP (`3,055` Hospitals) + `130-US Hospitals` (`N = 101,766`)** | `Power BI (.pbip/TMDL/PBIR)` · `DAX` · `SQLite Star Schema` — Decoupled dual Kimball stars (`20/20` tests, `0` schema errors), CMS `<11` small-cell MNAR audit (`48.15%` penalized, `Median ERR = 0.9973`), `ALOS 4.40d` vs. `GMLOS 3.47d`, `11.29%` eligible `<30d` readmissions, and `Keep all filters = On` drill-through. |
| **[support2-icu-biostatistics-survival](https://github.com/abdalatyf/support2-icu-biostatistics-survival)** | **Multi-Center US Critical Care (`SUPPORT2`, $N = 9,105$)** | `Python` · `SciPy` · `Statsmodels` · `Lifelines` — Automated 4-arm `Table 1`, Metastatic Cancer confounding reversal (`Crude OR 0.62` $\rightarrow$ `aOR 1.75`), Physician-vs-Model `ROC-AUC` (`0.825` vs. `0.814`), and 5.5-year Cox PH survival (`C-index = 0.7004`). |
| **[mimic4-hipaa-ehr-cohort-pipeline](https://github.com/abdalatyf/mimic4-hipaa-ehr-cohort-pipeline)** | **Real Hospital EHR (`PhysioNet MIMIC-IV Demo v2.2`)** | `Python` · `MySQL 8.0` · `Pandas` · `HMAC-SHA256` — Multi-CTE 30-day unplanned readmission & 24h index lab engine (`ALOS`, `GMLOS`, `KDIGO` staging) with `HIPAA Safe Harbor` pseudonymization and `100.0%` interval-preserving date shifting. |
| **[Financial_Risk_EWS](https://github.com/abdalatyf/Financial_Risk_EWS)** | **US Commercial Banking Panel (`20 Banks × 60 Quarters`)** | `Python ETL` · `MySQL 8.0 Star Schema` · `Power BI` — `121,328` verified warehouse rows across 9 tables (`3` Facts, `6` Dimensions), cutting raw FFIEC extraction by `82%` (`15 GB` $\rightarrow$ `2.7 GB`). |
| **[abdalatyf.github.io](https://abdalatyf.com)** | **Interactive Case Studies & Executive BI** | Live portfolio featuring interactive browser demos, publication clinical figures, and native Power BI dashboards. |

---

### Core Technical & Clinical Stack
- **Biostatistics & Epidemiology:** Parametric/Non-Parametric Hypothesis Routing (`SciPy`), Multivariable Logistic Regression ($aOR$, `Statsmodels`), Diagnostic `ROC-AUC` & Youden's $J$ (`Scikit-Learn`), Kaplan-Meier, Log-Rank & Cox Proportional Hazards ($aHR$, Schoenfeld Residuals in `Lifelines`).
- **Healthcare Data & Privacy:** `MIMIC-IV`, `SUPPORT2`, `ICD-10-CM`, `LOINC`, `KDIGO 2024`, `ACC/AHA`, `CMS HRRP`, `HIPAA Safe Harbor` (`45 CFR § 164.514(b)(2)`).
- **Data Engineering & BI:** `Python 3.12` (`Pandas`, `NumPy`, `argparse`, `RotatingFileHandler`, `pytest`), `MySQL 8.0` (`CTEs`, Window Functions, `3NF` & `Star Schema`), `Power BI` (`DAX`, `Power Query`, `VertiPaq`), `Git`.
