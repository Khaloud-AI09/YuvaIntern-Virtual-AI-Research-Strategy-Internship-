# Retail Responsible AI Audit — Customer Churn Prediction

A practical Responsible AI audit of a **fictional Pune supermarket chain's customer churn prediction model**. This project demonstrates how to examine a machine-learning system beyond predictive performance by investigating fairness, proxy discrimination, explainability, mitigation, privacy and governance risks.

> **Simulation disclosure:** All customers, records, model outputs and findings in this repository are synthetic. The supermarket is fictional, and the bias mechanisms were deliberately introduced into the generated data for learning and audit practice. The results are not evidence about any real retailer, customer population or deployed AI system.

## Project overview

The hypothetical retailer wants to identify loyalty-programme customers who may stop shopping within 60 days so that its marketing team can consider retention outreach.

This project builds a Logistic Regression churn-prediction baseline and audits it across four attributes:

- Gender
- Age group
- Region
- Preferred language

These attributes are retained for auditing and are not used as model input features in the baseline. The audit explores whether behavioural variables can act as proxies for demographic characteristics.

## What the audit covers

1. **Synthetic data generation and quality review** — creates a simulated customer dataset and documents missing values, duplicates, inconsistent formats, outliers and other data-quality issues.
2. **Baseline model and performance** — trains a scikit-learn Logistic Regression pipeline and reports accuracy, precision, recall, F1-score, ROC-AUC and false-positive rate.
3. **Fairness assessment** — compares selection rates, true-positive rates, false-positive rates and calibration across the four audit attributes, with bootstrap uncertainty intervals.
4. **Explainability and proxy analysis** — examines model coefficients, permutation importance and exact linear contribution explanations, and investigates relationships between model features and audit attributes.
5. **Mitigation experiments** — compares five approaches against the baseline on a held-out test set and a separate fresh synthetic confirmation set.
6. **Privacy and governance review** — includes a simple membership-inference experiment, data-minimisation discussion, and qualitative review informed by the DPDP Act and PCI DSS. This is an educational review, not a legal assessment or compliance certification.
7. **Documentation** — produces a Model Card, Risk Register, fairness comparison data and a two-page audit summary.

## Key simulated findings

The baseline Logistic Regression model achieved:

| Metric | Baseline result |
|---|---:|
| Accuracy | 75.3% |
| Precision | 47.1% |
| Recall | 62.9% |
| F1-score | 53.8% |
| ROC-AUC | 0.790 |
| False-positive rate | 21.0% |

A simple majority-class prediction ("nobody churns") would achieve 77.1% accuracy in this simulated test set. This illustrates why accuracy should not be considered in isolation.

The largest baseline fairness gap was the **age-group false-positive-rate gap: 21.4 percentage points**. The model did not directly use age group. In this deliberately constructed dataset, `days_since_last_purchase` acts as a behavioural proxy because the simulated older customers have a different shopping rhythm.

### Mitigation comparison

Five mitigation variants were evaluated:

- **M1 — Drop proxies**
- **M2 — Rhythm feature**
- **M3 — Reweighing**
- **M4 — Group thresholds**
- **M5 — Rhythm + Reweighing**

The audit investigated a target of at least 30% reduction in the headline age-group false-positive-rate gap while keeping the accuracy change below 3 percentage points.

M4 (group-specific thresholds) was the only tested variant to meet that target on both the test set and the fresh synthetic confirmation set. However, it uses age group at prediction time, raising legal, ethical and operational concerns. M2 (rhythm feature) was the strongest tested alternative that did not use a sensitive attribute at prediction time, but it did not meet the 30% target. M5 also did not meet the target.

**Important:** These are results from a controlled synthetic demonstration. They should not be interpreted as proof that any mitigation will work similarly on real customer data.

## Repository contents

| File | Purpose |
|---|---|
| `Retail_RAI_Audit_Notebook.ipynb` | Main notebook: data generation, modelling, fairness, explainability, mitigation and privacy analysis |
| `Retail_RAI_Audit_Summary.docx` | Two-page project summary |
| `Retail_RAI_Audit_Summary.pdf` | PDF version of the summary |
| `model_card.md` | Model purpose, data, performance, fairness results, limitations and ethical considerations |
| `risk_register.xlsx` | Risk register with ratings, mitigations, owners and monitoring proposals |
| `fairness_comparison_table.csv` | Fairness comparison results for baseline and M1–M5 across test and fresh confirmation data |
| `mitigation_summary_test.csv` | Aggregate mitigation metrics on the held-out test set |
| `mitigation_summary_confirmation.csv` | Aggregate mitigation metrics on the fresh synthetic confirmation set |

## Run the notebook

The notebook is designed to run in Google Colab or a Python/Jupyter environment.

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook**.
3. Upload `Retail_RAI_Audit_Notebook.ipynb` from this repository.
4. Select **Runtime → Run all**.
5. Allow the notebook to install or check optional packages when prompted by its setup cell.
6. Review the generated tables, plots and findings.

### Option 2: Local environment

Use Python 3.10 or later, create a virtual environment, and install the main dependencies:

```bash
python -m venv .venv
```

Activate it, then install:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

For optional library cross-checks, install:

```bash
pip install fairlearn shap
```

Start Jupyter:

```bash
jupyter notebook
```

Open `Retail_RAI_Audit_Notebook.ipynb` and run the cells from top to bottom.

The notebook attempts to check/install optional Fairlearn and SHAP dependencies. Availability can vary by runtime. The core fairness calculations are implemented in the notebook; the Fairlearn cross-check and optional ExponentiatedGradient experiment (M6) may be skipped if Fairlearn is unavailable. The reported five-method comparison is M1–M5.

## Methodological notes and limitations

- The dataset is generated by the notebook; it is not a real retailer dataset.
- The dataset contains deliberate bias mechanisms so that fairness auditing can be demonstrated.
- The model is a Logistic Regression baseline, not a production-ready churn system.
- Fairness metrics can conflict. Selecting a primary metric is a governance decision, not a purely technical one.
- Small groups can produce unstable estimates and should not be over-interpreted.
- A separate fresh synthetic dataset is used as a confirmation check, but it is not a substitute for external validation on representative real-world data.
- The simple membership-inference experiment does not establish that data storage, access controls or the wider system are private or secure.
- Legal and standards references provide an educational review framework. This project does not establish compliance with the DPDP Act, PCI DSS or any other law or standard.
- Before any real-world use, the system would require appropriate data governance, privacy and legal review, validation on representative data, stakeholder consultation, human oversight and ongoing monitoring.

## References

The notebook contains the project's reference list, including work on algorithmic fairness, explainability, model documentation, the NIST AI Risk Management Framework, OECD AI principles, PCI DSS v4.0.1 and India's Digital Personal Data Protection Act and Rules.

## Project context

Developed as a simulated Responsible AI audit exercise for the **YuvaIntern Virtual AI Research & Strategy Internship**.

The goal is to practise asking not only whether a model predicts, but also: **Who might it disadvantage? What signals is it relying on? Can the observed gaps be reduced? What risks remain? And what evidence would be needed before deployment?**
