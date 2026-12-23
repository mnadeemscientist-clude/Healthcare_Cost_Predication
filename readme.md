<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Healthcare Cost Prediction &amp; Patient Segmentation — README</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 32px 16px;
      background-color: #050c14;
      color: #e2e8f0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.65;
    }
    .container {
      max-width: 980px;
      margin: 0 auto;
      background: #08121e;
      border: 1.5px solid #1e3a4c;
      border-top: 4px solid #2dd4bf;
      border-radius: 14px;
      padding: 36px 42px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.55);
    }
    .hero {
      text-align: center;
      padding-bottom: 24px;
      border-bottom: 1px solid #173042;
    }
    .hero h1 {
      margin: 0 0 10px 0;
      color: #f0fdfa;
      font-size: 28px;
      font-weight: 800;
      letter-spacing: 0.4px;
    }
    .hero p {
      margin: 0 auto 16px auto;
      max-width: 720px;
      color: #94a3b8;
      font-size: 15px;
    }
    .badges {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
    }
    .badge {
      display: inline-block;
      padding: 5px 12px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.3px;
      background: #0f2942;
      color: #5eead4;
      border: 1px solid #1e4e5f;
    }
    h2 {
      margin: 28px 0 12px 0;
      padding-bottom: 6px;
      border-bottom: 1px solid #173042;
      color: #2dd4bf;
      font-size: 19px;
      font-weight: 700;
    }
    h3 {
      margin: 20px 0 8px 0;
      color: #99f6e4;
      font-size: 15.5px;
      font-weight: 700;
    }
    p, li {
      color: #cbd5e1;
      font-size: 14px;
    }
    ul {
      padding-left: 20px;
      margin: 8px 0 14px 0;
    }
    li { margin-bottom: 6px; }
    code {
      background: #0f2234;
      color: #5eead4;
      padding: 2px 6px;
      border-radius: 4px;
      font-family: Consolas, Monaco, "Courier New", monospace;
      font-size: 13px;
    }
    pre {
      background: #060e18;
      border: 1px solid #1b3648;
      border-left: 4px solid #2dd4bf;
      border-radius: 8px;
      padding: 14px 18px;
      overflow-x: auto;
      color: #cbd5e1;
      font-family: Consolas, Monaco, "Courier New", monospace;
      font-size: 13px;
      line-height: 1.55;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 14px 0 20px 0;
      font-size: 13.5px;
    }
    th {
      background: #0d2134;
      color: #5eead4;
      text-align: left;
      padding: 10px 12px;
      border: 1px solid #1e3a4c;
      font-weight: 700;
    }
    td {
      padding: 9px 12px;
      border: 1px solid #173042;
      color: #e2e8f0;
    }
    tr:nth-child(even) td {
      background: #0a1726;
    }
    .highlight-row td {
      background: rgba(45, 212, 191, 0.08) !important;
      font-weight: 600;
    }
    .callout {
      background: #0a1726;
      border: 1px solid #1b3648;
      border-left: 4px solid #2dd4bf;
      border-radius: 8px;
      padding: 12px 16px;
      margin: 14px 0;
      font-size: 13.5px;
      color: #cbd5e1;
    }
    .author-box {
      margin-top: 26px;
      padding: 20px 24px;
      background: linear-gradient(90deg, #0a1726 0%, #0f2942 100%);
      border: 1px solid #1e3a4c;
      border-radius: 10px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
    }
    .author-links a {
      display: inline-block;
      margin-right: 8px;
      margin-bottom: 6px;
      padding: 6px 12px;
      background: #08121e;
      border: 1px solid #2dd4bf;
      border-radius: 6px;
      color: #5eead4;
      text-decoration: none;
      font-size: 12.5px;
      font-weight: 700;
    }
    .author-links a:hover {
      background: #2dd4bf;
      color: #08121e;
    }
    @media (max-width: 640px) {
      .container { padding: 22px 18px; }
      table { font-size: 12px; }
      th, td { padding: 7px 8px; }
    }
  </style>
</head>
<body>
  <div class="container">

    <!-- HERO -->
    <div class="hero">
      <h1>Healthcare Cost Prediction &amp; Patient Segmentation</h1>
      <p>An end-to-end machine learning project for predicting individual annual medical insurance charges and segmenting patients into actionable risk groups.</p>
      <div class="badges">
        <span class="badge">Scikit-Learn • Regression &amp; Clustering</span>
        <span class="badge">Statsmodels • VIF &amp; Diagnostics</span>
        <span class="badge">Dataset • 1,337 Records</span>
        <span class="badge">Status • Completed</span>
      </div>
    </div>

    <!-- EXECUTIVE SNAPSHOT -->
    <h2>Executive Snapshot</h2>
    <table>
      <thead>
        <tr>
          <th>Best Predictive Model</th>
          <th>Test R² Score</th>
          <th>Prediction Error (RMSE)</th>
          <th>Best Segmentation</th>
          <th>Silhouette Score</th>
          <th>Primary Cost Driver</th>
        </tr>
      </thead>
      <tbody>
        <tr class="highlight-row">
          <td>Polynomial Regression (Deg 2)</td>
          <td>0.8825</td>
          <td>$4,646.57</td>
          <td>K-Means (k=4)</td>
          <td>0.3031</td>
          <td>Smoking + High BMI</td>
        </tr>
      </tbody>
    </table>

    <!-- PROBLEM CONTEXT -->
    <h2>Problem Context &amp; Objectives</h2>
    <p>Estimating individual healthcare expenditure accurately is essential for medical insurers, hospital networks, and preventive care planners. This project implements a complete supervised and unsupervised machine learning pipeline on historical patient billing data:</p>
    <ul>
      <li><strong>Predictive Modeling (Regression):</strong> Train, diagnose, regularize, and benchmark five regression algorithms to forecast annual medical <code>charges</code>.</li>
      <li><strong>Assumption &amp; Variance Diagnostics:</strong> Verify linearity, homoscedasticity, residual normality (Q-Q plots), and multicollinearity (VIF), while controlling overfitting via Ridge (L2) and Lasso (L1) penalties.</li>
      <li><strong>Patient Segmentation (Clustering):</strong> Group patients into distinct demographic and cost-risk tiers using K-Means and Ward Hierarchical Clustering.</li>
    </ul>

    <!-- DATASET OVERVIEW -->
    <h2>Dataset Overview &amp; Feature Dictionary</h2>
    <ul>
      <li><strong>Dataset:</strong> Medical Cost Personal Dataset (<code>insurance.csv</code>)</li>
      <li><strong>Original Size:</strong> <code>1,338</code> rows and <code>7</code> columns (<code>6</code> input features + <code>1</code> continuous target)</li>
      <li><strong>After Duplicate Removal:</strong> <code>1,337</code> unique patient records (<code>0</code> missing values)</li>
    </ul>
    <table>
      <thead>
        <tr>
          <th>Feature</th>
          <th>Type</th>
          <th>Role</th>
          <th>Description</th>
        </tr>
      </thead>
      <tbody>
        <tr><td><code>age</code></td><td>Numerical</td><td>Input (X)</td><td>Age of primary beneficiary (18 to 64 years)</td></tr>
        <tr><td><code>sex</code></td><td>Categorical</td><td>Input (X)</td><td>Gender of beneficiary (<code>male</code>, <code>female</code>)</td></tr>
        <tr><td><code>bmi</code></td><td>Numerical</td><td>Input (X)</td><td>Body Mass Index (15.96 to 53.13 kg/m²)</td></tr>
        <tr><td><code>children</code></td><td>Numerical</td><td>Input (X)</td><td>Number of dependents covered by health insurance (0 to 5)</td></tr>
        <tr><td><code>smoker</code></td><td>Categorical</td><td>Input (X)</td><td>Smoking status (<code>yes</code>, <code>no</code>)</td></tr>
        <tr><td><code>region</code></td><td>Categorical</td><td>Input (X)</td><td>Residential area in the US (<code>northeast</code>, <code>northwest</code>, <code>southeast</code>, <code>southwest</code>)</td></tr>
        <tr class="highlight-row"><td><code>charges</code></td><td>Continuous</td><td>Target (y)</td><td>Individual annual medical costs billed by insurance ($1,121.87 to $63,770.43)</td></tr>
      </tbody>
    </table>

    <!-- WORKFLOW -->
    <h2>End-to-End Modeling Workflow</h2>
    <pre>Raw Dataset (1,338 rows × 7 columns)
  └──► Data Inspection &amp; Deduplication (1,337 unique records)
         ├──► Missing Value Simulation &amp; Imputation (SimpleImputer Median/Mode + KNNImputer k=5)
         ├──► Encoding &amp; Leakage-Free Split (OneHotEncoder drop='first' ─► 80/20 Split ─► StandardScaler)
         ├──► Regression &amp; Diagnostics (Simple LR ─► Assumptions/VIF ─► Multiple LR ─► Polynomial Deg 2)
         ├──► Regularization (Ridge α=10 &amp; Lasso α=100 ─► Overfitting &amp; Sparsity Check)
         └──► Unsupervised Clustering (Elbow &amp; Silhouette ─► K-Means k=4 vs. Ward Hierarchical)</pre>

    <!-- PREPROCESSING DETAILS -->
    <h2>Data Preprocessing &amp; Feature Engineering Details</h2>
    <ul>
      <li><strong>Duplicate &amp; Null Handling:</strong> Verified <code>0</code> missing entries in the raw dataset and removed <code>1</code> exact duplicate row to prevent train/test data leakage.</li>
      <li><strong>Imputation Demonstration:</strong> Introduced controlled missing values on a copy (<code>25</code> in <code>bmi</code>, <code>15</code> in <code>smoker</code>) to benchmark basic imputation (<code>SimpleImputer</code>) against multivariate <code>KNNImputer(n_neighbors=5)</code>.</li>
      <li><strong>Categorical Encoding:</strong> Applied <code>OneHotEncoder(drop='first')</code> to <code>sex</code>, <code>smoker</code>, and <code>region</code> (producing <code>8</code> base features) and verified exact reversibility via <code>inverse_transform()</code>.</li>
      <li><strong>Leakage-Free Scaling &amp; Polynomial Expansion:</strong> Performed an <code>80/20</code> train-test split (<code>1,069</code> train / <code>268</code> test, <code>random_state=42</code>), fitted <code>StandardScaler</code> only on training numerical features, and generated <code>44</code> second-degree polynomial and interaction terms.</li>
    </ul>

    <!-- REGRESSION BENCHMARK -->
    <h2>Regression Modeling &amp; Regularization Benchmark</h2>
    <table>
      <thead>
        <tr>
          <th>Rank</th>
          <th>Model</th>
          <th>Train R²</th>
          <th>Test R²</th>
          <th>MAE ($)</th>
          <th>RMSE ($)</th>
          <th>Active Features</th>
        </tr>
      </thead>
      <tbody>
        <tr class="highlight-row">
          <td>1</td>
          <td>Polynomial Regression (Degree 2)</td>
          <td>0.8340</td>
          <td>0.8825</td>
          <td>$2,867.75</td>
          <td>$4,646.57</td>
          <td>44</td>
        </tr>
        <tr>
          <td>2</td>
          <td>Lasso Regression (L1, α=100)</td>
          <td>0.8277</td>
          <td>0.8815</td>
          <td>$2,970.73</td>
          <td>$4,665.73</td>
          <td>13 (31 zeroed)</td>
        </tr>
        <tr>
          <td>3</td>
          <td>Ridge Regression (L2, α=10)</td>
          <td>0.8319</td>
          <td>0.8815</td>
          <td>$2,960.02</td>
          <td>$4,666.35</td>
          <td>44</td>
        </tr>
        <tr>
          <td>4</td>
          <td>Multiple Linear Regression</td>
          <td>0.7299</td>
          <td>0.8069</td>
          <td>$4,177.05</td>
          <td>$5,956.34</td>
          <td>8</td>
        </tr>
        <tr>
          <td>5</td>
          <td>Simple Linear Regression (<code>age</code>)</td>
          <td>0.0882</td>
          <td>0.0951</td>
          <td>$9,657.79</td>
          <td>$12,894.78</td>
          <td>1</td>
        </tr>
      </tbody>
    </table>
    <div class="callout">
      <strong>Regularization Insight:</strong> Train R² (<code>0.8340</code>) and Test R² (<code>0.8825</code>) stay closely aligned without overfitting. <strong>Lasso Regression (α=100)</strong> prunes <strong>31 redundant polynomial terms</strong> while maintaining <strong>99.9%</strong> of peak test accuracy.
    </div>

    <!-- CLUSTERING -->
    <h2>Patient Segmentation (Clustering Analysis)</h2>
    <table>
      <thead>
        <tr>
          <th>Clustering Algorithm</th>
          <th>Optimal Clusters (k)</th>
          <th>Silhouette Score</th>
          <th>Cluster Structure</th>
        </tr>
      </thead>
      <tbody>
        <tr class="highlight-row">
          <td>K-Means Clustering</td>
          <td>4</td>
          <td>0.3031</td>
          <td>Cleaner, well-balanced risk &amp; lifecycle tiers</td>
        </tr>
        <tr>
          <td>Hierarchical Clustering (Ward)</td>
          <td>4</td>
          <td>0.2628</td>
          <td>Nested dendrogram hierarchy with broader overlap</td>
        </tr>
      </tbody>
    </table>

    <h3>K-Means Patient Segment Profiles (k=4)</h3>
    <table>
      <thead>
        <tr>
          <th>Cluster</th>
          <th>Segment Name</th>
          <th>Patients</th>
          <th>Avg Age</th>
          <th>Avg BMI</th>
          <th>Avg Children</th>
          <th>Smokers</th>
          <th>Avg Annual Charges</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>Cluster 1</td><td>Young Low-Risk Non-Smokers</td><td>458</td><td>25.7 yrs</td><td>29.4</td><td>0.6</td><td>0.0%</td><td>$4,238.80</td></tr>
        <tr><td>Cluster 0</td><td>Middle-Aged Family Non-Smokers</td><td>228</td><td>40.3 yrs</td><td>30.9</td><td>2.7</td><td>0.3%</td><td>$9,558.45</td></tr>
        <tr><td>Cluster 3</td><td>Older Non-Smokers</td><td>379</td><td>52.9 yrs</td><td>31.7</td><td>0.6</td><td>0.0%</td><td>$11,917.59</td></tr>
        <tr class="highlight-row"><td>Cluster 2</td><td>High-Risk Smokers</td><td>272</td><td>38.5 yrs</td><td>30.8</td><td>1.1</td><td>100.0%</td><td>$32,097.95</td></tr>
      </tbody>
    </table>

    <!-- KEY FINDINGS -->
    <h2>Key Findings &amp; Healthcare Recommendations</h2>
    <ul>
      <li><strong>Smoking is the #1 Cost Driver:</strong> Average annual medical charges jump nearly <strong>4x</strong> from <strong>$8,440.66</strong> (non-smokers) to <strong>$32,050.23</strong> (smokers).</li>
      <li><strong>Compounding Obesity Multiplier:</strong> Non-obese smokers (<code>BMI &lt; 30</code>) average <strong>$21,363.22</strong>, whereas obese smokers (<code>BMI &gt;= 30</code>) average <strong>$41,557.99</strong>—and account for <strong>97.8%</strong> of the top 10% highest-cost patients (<code>&gt;= $34,832.74</code>).</li>
      <li><strong>Actionable Recommendations:</strong> Deploy <strong>Polynomial Regression (Degree 2)</strong> or <strong>Lasso Regression (α=100)</strong> (R² ≈ 0.88) for accurate cost estimation, and target <strong>Cluster 2 (specifically obese smokers)</strong> with smoking-cessation and weight-management programs.</li>
    </ul>

    <!-- SETUP -->
    <h2>How to Run &amp; Repository Structure</h2>
    <pre>git clone https://github.com/mnadeemscientist-clude/healthcare-cost-prediction-segmentation.git
cd healthcare-cost-prediction-segmentation
pip install numpy pandas matplotlib seaborn scikit-learn scipy statsmodels jupyter
jupyter notebook Healthcare_Cost_Prediction_Segmentation.ipynb</pre>

    <!-- AUTHOR -->
    <div class="author-box">
      <div>
        <div style="color:#2dd4bf;font-size:12px;font-weight:800;letter-spacing:1px;text-transform:uppercase;">Author</div>
        <div style="color:#f0fdfa;font-size:18px;font-weight:800;">Muhammad Nadeem</div>
        <div style="color:#94a3b8;font-size:13px;">BS Statistics with Data Science • Machine Learning &amp; Predictive Modeling</div>
      </div>
      <div class="author-links">
        <a href="https://nadeem.devsil.com" target="_blank">Portfolio</a>
        <a href="https://github.com/mnadeemscientist-clude" target="_blank">GitHub</a>
        <a href="https://www.kaggle.com/mrdemii" target="_blank">Kaggle</a>
        <a href="https://www.linkedin.com/in/muhammad-nadeem-046692424/" target="_blank">LinkedIn</a>
      </div>
    </div>

  </div>
</body>
</html>