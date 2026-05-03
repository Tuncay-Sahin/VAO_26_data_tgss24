---

# Data Visualization: TGSS 2024 Analysis with Python
![Python](https://img.shields.io/badge/Python-3.12-blue?style=flat&logo=python) 
![Library](https://img.shields.io/badge/Library-Matplotlib%20%7C%20Pandas-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## Project Overview
This repository showcases a specialized data visualization project utilizing the **Turkish General Social Survey (TGSS) 2024** dataset. The project demonstrates a high-level mastery of **Python** for transforming complex raw data into actionable, "pixel-perfect" analytical insights.

The primary focus is on building a robust, modular, and documentation-focused framework. This includes handling professional-grade SPSS data formats and creating custom, publication-ready graphics without relying on generic templates.

---

## Dataset: Turkish General Social Survey (TGSS)
The TGSS 2024 is a comprehensive sociological dataset reflecting social trends, demographics, and attitudes in Türkiye.
*   **Format:** SPSS (.sav).
*   **Volume:** 2,615 respondents across 674 variables.
*   **Methodology:** Metadata-driven value label mapping and dynamic column discovery.

---

## Tech Stack & Analytical Methodologies
- **Data Wrangling:** Extensive use of `Pandas` for cleaning, cross-tabulation, and normalization.
- **Visualization:** `Matplotlib` for granular control over every visual element, from zero-line alignment to custom color palettes.
- **Internalization:** A hybrid documentation approach (English technical terms with Turkish analytical insights) to ensure optimal learning and technical depth.
- **Architecture:** Modular notebook structure aligned with Business Analysis standards.

---

## Visual Analytics Gallery

### 1. Age Distribution (Histogram)
Analyzes demographic spread using manual percentage weightings and dynamic value labels.
![Age Distribution](01_Yas_Dagilimi_Histogram.png)

### 2. Marital Status (Horizontal Bar Chart)
Categorical analysis focusing on data integrity (NA handling) and optimized label readability.
![Marital Status](02_Medeni_Durum_Dagilimi.png)

### 3. Urban vs. Rural Comparison (Bivariate Analysis)
Cross-tabulation of marital status against urbanization degrees to identify regional patterns using Grouped and 100% Stacked Bar Charts.
![Grouped Chart](03_Medeni_Durum_KirKent_Grouped.png)
![Stacked Chart](04_Medeni_Durum_KirKent_Stacked.png)

### 4. Subjective Well-Being (Diverging Likert Scale)
Advanced ordinal data visualization. Neutral responses are centered at the zero-line to distinguish between positive and negative sentiment skews.
![Likert Chart](05_Yasam_Memnuniyeti_Likert.png)

---

## How to Run
1.  Clone the repository: `git clone [https://github.com/USERNAME/VAO_26_data_tgss24.git](https://github.com/USERNAME/VAO_26_data_tgss24.git)`
2.  Install dependencies: `pip install pandas matplotlib pyreadstat`
3.  Open `TGSS24_Vision26.ipynb` in Google Colab or Jupyter Notebook.

## License
Distributed under the **MIT License**.

---
**Author:** Tuncay Sahin  
**Focus:** Data Analysis | AI-Driven Professional Productivity# VAO_26_data_tgss24
Data Visualization: Analysis of Turkish General Social Survey (TGSS) 2024 using Python
