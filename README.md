# Feature Stability Monitoring System (Population Stability Index)

This project implements a **Feature Stability Monitoring System** that measures how much data distributions change over time using the **Population Stability Index (PSI)**. It compares a historical (baseline) dataset with a newer dataset and identifies which features have drifted.

The implementation is contained in the notebook:

```
Feature Stability Monitoring System.ipynb
```

---

##  Objective

The goal of this project is to:

1. Compare historical vs new feature distributions
2. Calculate PSI for each feature
3. Flag unstable or drifting features
4. Produce a clear diagnostic report

This is commonly used in:

* ML model monitoring
* Risk and credit scoring
* Production data validation

---

##  What is PSI?

PSI measures the shift between two distributions using the formula:

```
PSI = Σ (actual% − expected%) * ln(actual% / expected%)
```

Where:

* expected = historical data distribution
* actual = new data distribution

---

## 📊 PSI Interpretation

| PSI         | Meaning           |
| ----------- | ----------------- |
| < 0.10      | Stable            |
| 0.10 – 0.25 | Moderate Shift    |
| > 0.25      | Significant Shift |

---

##  Workflow Summary

The notebook performs:

✔ Data loading

✔ Numeric feature selection

✔ Binning of historical values

✔ Distribution comparison

✔ PSI calculation per feature

✔ Shift classification

✔ Reporting

---

##  Dependencies

Typical libraries used:

* pandas
* numpy

Install via pip if required:

```
pip install pandas numpy
```

---

##  How To Use

1. Open the notebook in Jupyter or VS Code
2. Load or modify input datasets
3. Run all cells in sequence
4. Review the PSI report table

---

## Output

The notebook generates a table including:

* Feature name
* PSI value
* Stability classification

Example:

```
feature   psi            status
 score   0.3125  Significant Shift
income   0.1582   Moderate Shift
   age   0.0729          Stable
```

---

## Data Requirements

* Works with numeric features
* Historical and new datasets must have same columns

---

## Extensions (optional)

This framework can be enhanced to include:

* Categorical PSI
* CSV input/output
* Visual drift charts
* Automated alerts
* Dashboard interface
* Trend logging over time

---

## Key Benefits

✔ Lightweight and transparent

✔ PSI implemented from scratch

✔ Reproducible results

✔ Easy to integrate in production

---

##  License

This project may be used for research, learning, or internal analytics.
