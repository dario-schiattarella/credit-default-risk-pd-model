# 12-Month Probability of Default (PD) Estimation — Italian Manufacturing Sector

An end-to-end credit risk modeling pipeline estimating 12-month corporate Probability of Default (PD) on **17,741 Italian manufacturing firms** (ATECO 2007 Section C, revenues $\ge$ €10M) using an out-of-time validation framework, **Python–Stata numerical reconciliation**, and asymmetric economic thresholding.

---

## Key Highlights & Results

* **Strict Out-of-Time Design (No Look-Ahead Bias):** 2-year accounting lag (assuming financial statements for year $T-2$ are filed by June 30 of $T-1$ to predict default over calendar year $T$).
  * **Training (Base 2019 $\rightarrow$ Default 2021):** 8,740 firms | 15 defaults (0.172%)
  * **Validation (Base 2021 $\rightarrow$ Default 2023):** 4,508 firms | 12 defaults (0.266%)
  * **Test (Base 2023 $\rightarrow$ Default 2025):** 4,493 firms | 30 defaults (0.668%)
* **Leakage-Free Preprocessing:** Median imputation and 1%–99% winsorization estimated strictly on the Training set and frozen for Validation and Test.
* **Python–Stata Reconciliation:** Unpenalized Logit MLE estimated in `statsmodels` (Python) and replicated in **StataNow 19.5 SE** via `PyStata`:
  * Max absolute coefficient difference: **`4.01e-05`**
  * Max absolute individual PD difference (Test set): **`1.06e-06`**
* **Out-of-Time Test Performance (Base 2023):**
  * **ROC-AUC:** `0.90225` (0 defaults in deciles 1–5; 21 out of 30 defaults concentrated in decile 10)
  * **Brier Score:** `0.00638` | **Log Loss:** `0.04435`
  * **Calibration Insight:** Mean predicted PD (`0.157%`) underestimates observed default rate (`0.668%`), reflecting the macroeconomic regime shift from 2021 (public moratoria and guaranteed loans) to 2025 (higher rates and end of public support).

---

## Methodology

### 1. Target Definition (CRR Unlikeliness-to-Pay Logic)
Default (`1`) is triggered when a formal insolvency procedure (*liquidazione giudiziale, fallimento, concordato, ristrutturazione, insolvenza, procedimento unitario*) opens within the assigned 12-month forecast window. Voluntary liquidations, mergers, and demergers are excluded. Firms already in default prior to the forecast start date (229 firms) are removed.

### 2. Predictors
Seven financial and structural ratios with no multicollinearity issues (all $\text{VIF} < 2.51$):
* `leverage` (Total Debt / Total Assets) — significant ($+8.293$, $p = 0.034$)
* `roa_operativo` (EBITDA / Total Assets) — significant ($-12.939$, $p = 0.033$)
* `current_ratio` (Current Assets / Short-Term Debt) — significant ($-5.135$, $p = 0.001$)
* `icr` (EBITDA / Financial Expenses), `size_log` ($\ln(\text{Total Assets})$), `dummy_sud` (Southern Italy indicator), `firm_age`.

### 3. Asymmetric Economic Thresholding (Validation Set)
Rather than relying on Youden's $J$ (which ignores economic costs and rejected 1,618 healthy firms on the Validation set), the operational cutoff was selected by minimizing an asymmetric banking cost function fixed *ex-ante*:
$$\text{Cost} = 0.45 \times \text{FN} + 0.02 \times \text{FP}$$
assuming Basel III F-IRB corporate $\text{LGD} = 45\%$ and annual net interest margin $= 2\%$ ($22.5:1$ cost ratio). Frozen on Validation at $t^* = 27.3782\%$, this reduced Test economic cost to `12.70` (vs. `13.50` for an "approve all" policy).

### 4. Controlled Experiments (Ceteris Paribus on Test Set)
1. **Future Information Leakage (`ebitda_t2`):** Adding post-forecast EBITDA reveals severe *stopped reporting* among distressed firms (83.33% missing among Test defaults vs. 10.08% among healthy firms). Median imputation neutralizes the signal ($p = 0.925$, AUC `0.90182`), demonstrating why future variables are invalid *ex-ante*.
2. **Raw Ratios vs. Winsorization:** Removing 1%–99% winsorization causes numerical overflow warnings, flips the sign of `roa_operativo` (from $-12.939$ to $+0.507$), drops Test ROC-AUC from `0.90225` to `0.86918`, worsens Log Loss (`0.06918`), and halves Precision (`14.29%` vs. `28.57%`).

---

## Repository Structure & Data Licensing

* `credit_default_risk.ipynb`: Full executed notebook with code, diagnostic tables, reconciliation outputs, and methodological commentary.
* `README.md`: Project overview and results summary.

> **Data Availability Note:** Raw firm-level financial and legal exports (`Aida_Export_1.csv`, `Aida_Export_2.csv`) and the derived sample (`final_sample.csv`) are **not included** in this repository due to academic licensing restrictions on the AIDA (Bureau van Dijk) database. All outputs and tables are preserved directly inside the notebook for full inspection.

---

## Environment
* **Python 3.13** (`pandas`, `numpy`, `statsmodels`, `scikit-learn`, `pystata`)
* **StataNow 19.5 SE** (via `stata_setup` / `PyStata`)