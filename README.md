![Google Ads Campaign Performance Analysis](assets/google_ads_cover.webp)
<h1 align="center">Google Ads Campaign Performance Analysis</h1>

<p align="center">
  <strong>MARKETING ANALYTICS · CASE STUDY 02</strong>
</p>

<p align="center">
  From raw advertising data to actionable marketing insights.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-123E48?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-16857D?style=flat-square"/>
  <img src="https://img.shields.io/badge/NumPy-16857D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Matplotlib-126477?style=flat-square"/>
  <img src="https://img.shields.io/badge/Marketing_Analytics-126477?style=flat-square"/>
</p>

<p align="center">
  <a href="#performance-overview">Performance</a> ·
  <a href="#key-business-insights">Insights</a> ·
  <a href="#strategic-recommendations">Strategy</a> ·
  <a href="#analytical-approach">Methodology</a> ·
  <a href="#project-resources">Resources</a>
</p>

---

## Which advertising segments deliver the greatest efficiency?

This marketing analytics case study explores Google Ads performance through data cleaning, exploratory analysis and advertising KPI development.

Using a simulated advertising dataset focused on data analytics courses, the project evaluates device performance, keyword efficiency and daily trends to identify potential campaign optimization opportunities.

### Project at a Glance

| Records analyzed | Variables | Marketing KPIs | Devices |
| :---: | :---: | :---: | :---: |
| **2,599** | **15** | **7** | **3** |

> **Key discovery:** Desktop records the lowest observed cost per conversion and the highest observed ROAS among the three device categories.

---

## Performance Overview

### 01 · Device Performance

[![Device Performance](visualizations/device_performance.webp)](visualizations/device_performance.webp)

Desktop presents the strongest observed advertising efficiency in terms of CPA and ROAS.

### 02 · Keyword Performance

[![Keyword Performance](visualizations/keyword_performance.webp)](visualizations/keyword_performance.webp)

Keyword-level analysis identifies potential opportunities for improving advertising efficiency and budget allocation.

### 03 · Daily Performance Trends

[![Daily Performance](visualizations/daily_trends.webp)](visualizations/daily_trends.webp)

Daily monitoring provides insights into fluctuations in campaign efficiency throughout November 2024.

### 04 · Data Quality Assessment

<details>
<summary><strong>Explore data quality and missing values</strong></summary>

<br>

[![Data Quality](visualizations/data_quality.webp)](visualizations/data_quality.webp)

Missing values, inconsistent categories, formatting issues and unreliable calculated metrics were identified during the data preparation process.

Missing advertising metrics were preserved rather than replaced with artificial values.

</details>

---

## Key Business Insights

| Finding | Observed result |
| --- | --- |
| Lowest device CPA | Desktop — $32.60 |
| Highest device ROAS | Desktop — 7.00x |
| Lowest keyword CPA | Data analytics training — $32.08 |
| Highest keyword ROAS | Data analytics course — 7.13x |
| Cost vs. conversions | Negligible linear correlation |
| Clicks vs. sales | Negligible linear correlation |

These findings highlight the importance of evaluating advertising efficiency beyond traffic volume and investment levels.

Results are exploratory and based on available observations. Statistical significance and sales attribution have not been established.

---

## Strategic Recommendations

| Business opportunity | Proposed strategy |
| --- | --- |
| Budget allocation | Test incremental budget adjustments across device segments. |
| Keyword optimization | Evaluate high-efficiency keywords through controlled experiments. |
| Conversion optimization | Investigate landing page performance and device-specific user experience. |
| Performance monitoring | Track CPA, CVR and ROAS alongside data coverage. |
| Data reliability | Implement automated validation of advertising metrics. |

*Recommendations represent proposed actions, not implemented strategies or verified commercial outcomes.*

---

## Analytical Approach

**Raw Data → Quality Assessment → Data Cleaning → KPI Engineering → Exploratory Analysis → Business Insights**

<details>
<summary><strong>Explore the analytical methodology</strong></summary>

<br>

1. Initial dataset exploration.
2. Missing-value and duplicate assessment.
3. Date and currency normalization.
4. Categorical data standardization.
5. Validation of calculated advertising metrics.
6. Marketing KPI development.
7. Device and keyword segmentation.
8. Daily performance analysis.
9. Correlation analysis.
10. Business recommendations and limitations.

</details>

<details>
<summary><strong>Marketing KPIs & Formulas</strong></summary>

<br>

| KPI | Formula |
| --- | --- |
| CTR | Clicks / Impressions × 100 |
| CPC | Cost / Clicks |
| CPM | Cost / Impressions × 1,000 |
| CVR | Conversions / Clicks × 100 |
| CPA | Cost / Conversions |
| CPL | Cost / Leads |
| ROAS | Sales Amount / Advertising Cost |

Aggregate ratios are calculated using corresponding valid observations rather than simple averages of individual ratios.

</details>

<details>
<summary><strong>Tools & Technologies</strong></summary>

<br>

| Technology | Application |
| --- | --- |
| Python | Data processing and analysis |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Jupyter Notebook | Reproducible analytical workflow |

</details>

---

## Project Resources

<p align="center">
  <a href="google_ads_performance_analysis.ipynb">
    <img src="https://img.shields.io/badge/View-Analysis_Notebook-16857D?style=for-the-badge&logo=jupyter&logoColor=white"/>
  </a>
  <a href="https://colab.research.google.com/github/meliluc/google-ads-data-cleaning-visualization/blob/main/google_ads_performance_analysis.ipynb">
    <img src="https://img.shields.io/badge/Open-Google_Colab-123E48?style=for-the-badge&logo=googlecolab&logoColor=white"/>
  </a>
</p>

| Resource | Access |
| --- | --- |
| Updated analysis notebook | [View notebook](google_ads_performance_analysis.ipynb) |
| Performance visualizations | [Explore charts](visualizations/) |
| Original academic notebook | [View original version](ProyectoDSParteI_Lucero_Antonietti.ipynb) |

The updated notebook includes executed outputs. Re-execution requires access to the corresponding CSV dataset.

---

## Data Source & Limitations

**Dataset:** [Google Ads Sales Dataset — Kaggle](https://www.kaggle.com/datasets/nayakganesh007/google-ads-sales-dataset)

**Source:** Kaggle — nayakganesh007

**Analysis period:** November 2024

**Project type:** Educational and professional portfolio case study.

- The analysis uses simulated advertising data.
- The revised dataset contains 2,599 records, compared with 2,075 in the original academic notebook.
- Missing observations may affect aggregate metrics.
- Sales attribution and currency denomination have not been independently verified.
- The dataset contains one standardized campaign and one geographic location.
- Observed correlations do not imply causation.
- Dataset source and license verification are pending.

The original academic project was subsequently revised with AI assistance to improve analytical methodology, reproducibility and professional presentation.

---

<p align="center">
  <strong>Melina Lucero</strong>
</p>

<p align="center">
  Digital Marketing & Analytics Specialist
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/melina-lucero/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-167D8D?style=flat-square&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/meliluc">
    <img src="https://img.shields.io/badge/GitHub-Portfolio-123E48?style=flat-square&logo=github&logoColor=white"/>
  </a>
</p>
