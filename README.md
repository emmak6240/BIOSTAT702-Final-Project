# BIOSTAT702-Final-Project
## Project Objective
This repository contains the Fall 2026 final analytic report for **BIOSTAT 702**, examining whether educational attainment is associated with expecting artificial intelligence (AI) to reduce journalists' jobs over the next 20 years using data from the Pew Research Center’s August 2024 American Trends Panel (Wave 152; analytic sample $N = 2,145$). It further evaluates whether this association persists after adjusting for political-party affiliation and whether the relationship differs between Republican/Republican-leaning and Democratic/Democratic-leaning respondents.

## Statistical Methods & Key Findings
* **Methods:** Unweighted Pearson chi-square test, unadjusted and party-adjusted binary logistic regression, Cochran–Mantel–Haenszel (CMH) stratified test, and Breslow–Day test for odds-ratio homogeneity in R.
* **Key Findings:** Overall, respondents with some college education or more had higher odds of expecting fewer journalist jobs than those with a high school education or less ($\text{OR} = 1.53$, 95% CI: $1.23\text{–}1.90$, $p < 0.001$). However, the Breslow–Day test indicated significant heterogeneity across party groups ($p = 0.008$): the education association was strong among Democratic/lean-Democratic respondents ($\text{OR} = 2.09$, 95% CI: $1.55\text{–}2.82$, $p < 0.001$) but not statistically significant among Republican/lean-Republican respondents ($\text{OR} = 1.15$, 95% CI: $0.84\text{–}1.59$, $p = 0.377$).

## Repository Files
-  **`Emma_Kuok_702_Final_Project.html`** – Rendered final analytic report with tables and statistical outputs ([open live preview](https://htmlpreview.github.io/?https://github.com/emmak6240/BIOSTAT702-Final-Project/blob/main/Emma_Kuok_702_Final_Project.html)).
-  
