<div align="center">

# Healthcare Cost Prediction & Patient Segmentation

**End-to-end machine learning workflow for predicting individual annual medical insurance charges and segmenting patients into actionable risk profiles using the Medical Cost Personal Dataset.**

[![Python](https://img.shields.io/badge/Python-0d9488?style=flat-square&logo=python&logoColor=white)](https://www.python.org/) [![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Models-115e59?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/) [![Regression](https://img.shields.io/badge/Regression-%26%20Regularization-0f766e?style=flat-square)](#regression-model-comparison-test-set--268-patients) [![Clustering](https://img.shields.io/badge/Clustering-K--Means%20%26%20Hierarchical-14b8a6?style=flat-square)](#patient-segmentation-profiles--k-means-k4-silhouette--03031-vs-hierarchical--02628) [![Dataset](https://img.shields.io/badge/Patient%20Records-1%2C337-0f172a?style=flat-square)](#dataset-feature-dictionary-insurancecsv)

</div>

---

### Executive KPI Summary

| Best Regression Model | Lowest Test Error | Best Clustering Model | Top Cost Multiplier |
| :--- | :--- | :--- | :--- |
| **R² = 0.8825** *(Polynomial Regression, Degree 2)* | **\$4,646.57** *(RMSE \| MAE: \$2,867.75)* | **0.3031** *(K-Means k=4 Silhouette Score)* | **\$41,558** *(Obese Smokers Avg Annual Bill)* |

---

### Dataset Feature Dictionary (`insurance.csv`)

| Column | Type | Description |
| :--- | :--- | :--- |
| **age** | Numeric | Age of primary beneficiary (18–64 yrs) |
| **sex** | Categorical | Gender (female / male) |
| **bmi** | Numeric | Body Mass Index (15.96–53.13 kg/m²) |
| **children** | Numeric | Number of dependents covered (0–5) |
| **smoker** | Categorical | Smoking status (yes / no) |
| **region** | Categorical | US residential region (4 areas) |
| **charges** | **Target (y)** | **Annual medical insurance cost (\$1,122–\$63,770)** |

---

### Data Preprocessing & Pipeline Flow

* **Deduplication:** Removed 1 exact duplicate row from 1,338 records, leaving **1,337 clean patient records**.
* **Missing Value Handling:** Verified 0 nulls in raw data; validated both **Median/Mode SimpleImputer** and **KNNImputer (k=5)** on simulated missing entries.
* **Categorical Encoding:** Applied `OneHotEncoder(drop='first')` and verified exact recovery via `inverse_transform()`.
* **Leakage-Free Split & Scaling:** Performed an 80/20 train-test split (1,069 train / 268 test) and fit `StandardScaler` strictly on training numeric columns.

```text
Raw Data (1,338) -> Clean (1,337) -> 80/20 Split
  |-> Regression: Simple -> Multiple -> Poly (Deg 2) -> Ridge & Lasso
  |-> Clustering: Elbow & Silhouette -> K-Means (k=4) vs. Ward
```

---

### Regression Model Comparison (Test Set — 268 Patients)

| Rank | Model | Train R² | Test R² | MAE (\$) | RMSE (\$) | Key Behavior |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | **Polynomial Regression (Degree 2)** | **0.8340** | **0.8825** | **\$2,867.75** | **\$4,646.57** | **Best overall accuracy; captures smoker × BMI curve** |
| 2 | Lasso Regression (alpha = 100) | 0.8277 | 0.8815 | \$2,970.73 | \$4,665.73 | Zeroed 31/44 terms; keeps 13 core predictors |
| 3 | Ridge Regression (alpha = 10) | 0.8319 | 0.8815 | \$2,960.02 | \$4,666.35 | Stabilizes correlated polynomial coefficients |
| 4 | Multiple Linear Regression | 0.7299 | 0.8069 | \$4,177.05 | \$5,956.34 | Strong linear baseline; misses non-linear jump |
| 5 | Simple Linear Regression (age) | 0.0882 | 0.0951 | \$9,657.79 | \$12,894.78 | Single feature underfits healthcare charges |

---

### Patient Segmentation Profiles — K-Means (`k=4`, Silhouette = `0.3031` vs. Hierarchical = `0.2628`)

| Cluster | Segment Name | Patients | Avg Age | Avg BMI | Avg Children | Smoker % | Avg Annual Cost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cluster 1** | Young Low-Risk Non-Smokers | 458 | 25.7 yrs | 29.4 | 0.45 | `0.0%` | **\$4,238.80** |
| **Cluster 0** | Middle-Aged Family Non-Smokers | 228 | 40.3 yrs | 30.9 | 2.71 | `0.3%` | **\$9,558.45** |
| **Cluster 3** | Older Non-Smokers | 379 | 52.9 yrs | 31.7 | 0.45 | `0.0%` | **\$11,917.59** |
| **Cluster 2** | **High-Risk Smokers** | **272** | **38.5 yrs** | **30.8** | **1.10** | **`100.0%`** | **\$32,097.95** |

---

### Key Insights & Practical Healthcare Recommendations

* **Primary Cost Driver:** Smoking increases average medical bills nearly 4x (**\$32,050.23** for smokers vs. **\$8,440.66** for non-smokers), followed by age and BMI. Gender and region have minimal impact.
* **Compounding Obesity Effect:** Obese smokers (BMI ≥ 30) face the highest average cost at **\$41,557.99**—almost double non-obese smokers (\$21,363.22)—and represent **97.8%** of the top 10% most expensive patients (≥ \$34,832.74).
* **Accurate Underwriting & Preventive Care:** Deploy **Polynomial / Lasso Regression** (R² ≈ 0.88) for reliable cost estimation, and prioritize smoking-cessation and weight-management support for Cluster 2 obese smokers.

---

### Author

**Muhammad Nadeem**\
BS Statistics with Data Science • Data Science, Machine Learning & Predictive Modeling

[![Portfolio](https://img.shields.io/badge/Portfolio-nadeem.devsil.com-0d9488?style=flat-square)](https://nadeem.devsil.com) [![GitHub](https://img.shields.io/badge/GitHub-mnadeemscientist--clude-181717?style=flat-square&logo=github)](https://github.com/mnadeemscientist-clude) [![Kaggle](https://img.shields.io/badge/Kaggle-mrdemii-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/mrdemii) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad%20Nadeem-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/muhammad-nadeem-046692424/)