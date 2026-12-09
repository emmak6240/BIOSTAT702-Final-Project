# BIOSTAT702-Final-Project
## Project Objective
This repository contains my Fall 2026 final analytic report for **BIOSTAT 702**. *The project I chose focuses on examining whether educational attainment is associated with expecting artificial intelligence (AI) to reduce journalists' jobs over the next 20 years* using data from the Pew Research Center’s August 2024 American Trends Panel (Wave 152; analytic sample $N = 2,145$). It further evaluates *whether this association persists after adjusting for political-party affiliation and whether the relationship differs between Republican/Republican-leaning and Democratic/Democratic-leaning respondents*.

## Statistical Methods & Key Findings
* **Methods:** Unweighted Pearson chi-square test, unadjusted and party-adjusted binary logistic regression, Cochran–Mantel–Haenszel (CMH) stratified test, and Breslow–Day test for odds-ratio homogeneity in R.
* **Key Findings:** Overall, respondents with some college education or more had higher odds of expecting fewer journalist jobs than those with a high school education or less ($\text{OR} = 1.53$, 95% CI: $1.23\text{–}1.90$, $p < 0.001$). However, the Breslow–Day test indicated significant heterogeneity across party groups ($p = 0.008$): the education association was strong among Democratic/lean-Democratic respondents ($\text{OR} = 2.09$, 95% CI: $1.55\text{–}2.82$, $p < 0.001$) but not statistically significant among Republican/lean-Republican respondents ($\text{OR} = 1.15$, 95% CI: $0.84\text{–}1.59$, $p = 0.377$).

## Repository Files

## Report and Source Code
-  **`Emma_Kuok_702_Final_Project.html`** – Rendered final analytic report with tables and statistical outputs ([open live preview](https://htmlpreview.github.io/?https://github.com/emmak6240/BIOSTAT702-Final-Project/blob/main/Emma_Kuok_702_Final_Project.html)).
-  **[`Emma_Kuok_702_Final_Project.Rmd`](Emma_Kuok_702_Final_Project.Rmd)** – Reproducible R Markdown source code used to clean the data, run models, and generate the report.

### Data and Survey Documentation (From Pew Research Center Wave 152)
- **[`ATP W152.csv`](ATP%20W152.csv)** & **[`ATP W152.sav`](ATP%20W152.sav)** – Raw August 2024 American Trends Panel Wave 152 datasets (CSV and SPSS formats).
- **[`ATP W152 Codebook.xlsx`](ATP%20W152%20Codebook.xlsx)** – Variable definitions, coding schemes, and response categories.
- **[`ATP W152 Questionnaire.pdf`](ATP%20W152%20Questionnaire.pdf)** – Survey instrument detailing item wording and Form 2 routing.
- **[`ATP W152 Methodology.pdf`](ATP%20W152%20Methodology.pdf)** – Survey sampling design, weighting documentation, and fielding procedures.

## Reproducibility 
To reproduce the analytic sample, statistical tests, and report outputs locally:

1. **Clone or download** this repository so that `Emma_Kuok_702_Final_Project.Rmd` and the raw data files (`ATP W152.csv` / `ATP W152.sav`) are in the same working directory.
2. **Open in RStudio** (`Emma_Kuok_702_Final_Project.Rmd`) and ensure required R packages (e.g., `tidyverse`, `haven`, `DescTools`, `gtsummary`, `knitr`) are installed *(adjust package names if needed)*.
3. **Knit the document** (`Ctrl + Shift + K` on Windows or `Cmd + Shift + K` on Mac) to regenerate `Emma_Kuok_702_Final_Project.html` from scratch.
