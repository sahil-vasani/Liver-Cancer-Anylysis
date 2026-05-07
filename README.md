# 🩺 Liver Cancer Analytics — India
### Interactive Data Visualization | Course Project | Group 13

> *Exploring patterns, risk factors, and regional burden of liver cancer across Indian states using IHME Global Burden of Disease data.*

---

## 👥 Team

| Student ID | Name |
|---|---|
| 202518059 | Sahil Vasani |
| 202518015 | Tanay Patel |
| 202518055 | Harsh Jethwani |
| 202518057 | Ojas Gupta |

---

## 📁 Project Structure

```
liver-cancer-analytics/
│
├── data/
│   └── Liver_cancer.csv                          # Primary IHME dataset (cleaned)
│
├── presentations/
│   └── liver_cancer_visualization_presen...      # Tableau / slide deck presentation
│
├── reports/
│   └── liver_cancer_analysis_report.pdf          # Final written report
│
└── README.md
```

---

## 📊 Dataset

### File
`data/Liver_cancer.csv`

### Source
**Institute for Health Metrics and Evaluation (IHME)**
Global Burden of Disease Study — Liver Cancer Estimates, India
🔗 [www.healthdata.org](https://www.healthdata.org)

### Dataset Characteristics

| Attribute | Detail |
|---|---|
| Scope | All Indian states and union territories |
| Granularity | State × Age Group × Gender × Cause of Death |
| Total Observations | ~36,084 records |
| Format | CSV (comma-separated) |
| Access | Publicly available via IHME GBD Results Tool |

### Key Variables

| Variable | Type | Description |
|---|---|---|
| `State` | Nominal | Indian state or union territory |
| `Age` | Ordinal | Age group (e.g. 50–54 years, 70–74 years) |
| `Gender` | Nominal | Biological sex: Male / Female |
| `Cause` | Nominal | Cause of liver cancer (HepB, HepC, Alcohol, NASH, Other) |
| `Rate` | Quantitative | Mortality rate — deaths per 100,000 population |
| `val` | Quantitative | Central burden estimate |
| `upper` | Quantitative | Upper bound of 95% uncertainty interval |
| `lower` | Quantitative | Lower bound of 95% uncertainty interval |
| `Alcohol_Risk` | Quantitative | Population-level exposure to high alcohol consumption |

### Derived Fields Used in Analysis

| Field | Logic |
|---|---|
| `Age Group Bin` | Grouped into: 15–34, 35–54, 55–74, 75+ |
| `Alcohol Exposure Category` | LOW / MEDIUM / HIGH / VERY HIGH via quantile splits |
| `Log Death Rate` | `log(Rate + 1)` to manage right-skew |
| `Relative Uncertainty (RU)` | `(upper − lower) / val` |
| `Burden Decile` | D1 (lowest 10%) to D10 (highest 10%) |
| `Region Group` | Arunachal Pradesh vs. "Other Regions" |
| `HepC Share (%)` | Proportion of HepC deaths per state (males only) |
| `Mean Age at Death` | Weighted average age of liver cancer death per state & cause |

---

## 🔬 Research Questions & Hypotheses

Four interconnected hypotheses explored using the **CPQH framework**:
Context → Problem → Question → Hypothesis

---

### H1 — Alcohol Exposure Threshold Effect
> Does the relationship between alcohol exposure and liver disease burden exhibit threshold effects that vary by age group?

**Hypothesis:** Alcohol exposure shows non-linear threshold effects that differ across age groups — younger adults show a steeper response once a threshold is crossed, while older adults show elevated baseline burden even at low exposure.

**Result: ✅ Supported**
- Young adults (15–34): sharpest inflection at threshold ≈ 2.04 (R² = 0.54)
- Elderly (75+): threshold ≈ 0.54 — elevated burden at virtually any exposure level
- Middle adults (35–54): no meaningful threshold found (R² = 0.034)

---

### H2 — Uncertainty vs. Disease Burden
> Do estimates for rarer liver cancer conditions carry wider margins of error?

**Hypothesis:** Lower disease burden is associated with higher relative uncertainty due to smaller sample sizes and weaker surveillance infrastructure.

**Result: ✅ Supported**
- Spearman ρ = −0.364 (p < 0.0001, n = 36,084)
- 14.8% drop in uncertainty from D1 (RU = 1.616) to D10 (RU = 1.377)
- Pattern consistent across all six measure types

---

### H3 — Regional Risk Factor Variation
> Do liver cancer rates vary significantly across regions due to differences in risk factors?

**Hypothesis:** Arunachal Pradesh shows disproportionately high burden driven by elevated HBV and alcohol-use rates compared to the rest of India.

**Result: ✅ Supported**
- Arunachal Pradesh: 4–6× higher burden than national average across all age groups
- Key drivers: HepB (102.4 vs. 18.5), Alcohol (76.9 vs. 13.6), HepC (72.9 vs. 14.3)

---

### H4 — Gender-Based Mortality Difference
> Do gender-based differences influence liver cancer mortality rates?

**Hypothesis:** Males show higher overall mortality, with Hepatitis C showing a more age-delayed pattern due to distinct transmission routes and disease progression timelines.

**Result: ✅ Supported**
- Delhi's HepC share ≈ 20% — nearly double the national average (~12%)
- Higher HepC burden → older mean age at death in males
- Explained by Delhi's historical blood-transfusion exposure patterns

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Python** (Matplotlib, Seaborn) | EDA, statistical analysis, visualization |
| **Tableau Desktop** | Interactive dashboards and hypothesis visualizations |
| **pandas / NumPy** | Data wrangling and derived field computation |
| **scipy / statsmodels** | Spearman correlation, polynomial & segmented regression |

---

## 📈 Visualizations Overview

| Hypothesis | Chart Type | Key Finding |
|---|---|---|
| EDA | Scatter, Heatmap, Sunburst, Bar, Line | Confirmed IHME data is real; synthetic data discarded |
| H1 | Violin + Box Plot, Segmented Regression | Non-linear thresholds confirmed; vary significantly by age |
| H2 | Log-Scale Scatter, Decile Bar Chart | Rarer conditions = 14.8% higher uncertainty |
| H3 | Dual-Line Chart, Grouped Bar Chart | Arunachal Pradesh 4–6× above national average |
| H4 | Labeled Scatter, Stacked Bar Chart | Delhi HepC share drives older male age at death |

---

## ⚠️ Limitations

1. **Cross-sectional data** — No individual-level longitudinal tracking; patterns are inferred from cohort aggregates.
2. **Ecological fallacy risk** — `Alcohol_Risk` is population-level, not individual behavior.
3. **Uncertainty in rare conditions** — Low-burden cause-specific findings should be interpreted with caution (per H2).
4. **Partial regional analysis** — Only Arunachal Pradesh was decomposed cause-by-cause; other high-burden states were not.
5. **Males-only gender analysis** — Full male–female comparison by cause and state is left for future work.

---

## 📚 References

1. Institute for Health Metrics and Evaluation (IHME). *Global Burden of Disease Study — Liver Cancer Estimates, India.* [www.healthdata.org](https://www.healthdata.org). Accessed April 2026.
2. World Health Organization. *Liver Cancer Fact Sheet.* WHO, 2024.
3. Bray, F. et al. (2018). Global cancer statistics 2018. *CA: A Cancer Journal for Clinicians*, 68(6), 394–424.
4. Munzner, T. (2014). *Visualization Analysis and Design.* CRC Press.
5. Rao, S. V. et al. (2020). Hepatitis B and liver cancer in India. *Indian Journal of Medical Research*, 151(2), 112–121.

---

*Group 13 · Interactive Data Visualization · April 2026*