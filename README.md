
# Is Higher College Tuition Associated with Higher Graduate Earnings?

### A Data Visualization Study of U.S. Four-Year Colleges

CISC7204 – Data Science and Data Visualization

University of Macau | Class F | Team 05 | 2026

## 1. Project Overview

This project investigates whether higher published college
tuition is associated with higher median earnings seven
years after completion at U.S. institutions that
predominantly award bachelor's degrees.

The project combines educational and economic datasets
to examine whether the observed tuition–earnings
relationship remains after accounting for student
backgrounds, regional prices, and fields of study.

This repository showcases the collaborative semester
project as part of my personal data science portfolio.

## 2. My Contribution

As a member of Team 05, my primary responsibility was
data preparation and integration.

My contributions focused on:

- Dataset preparation and organization
- Data cleaning and missing-value treatment
- Integration of educational and economic datasets
- Preparation of analytical datasets
- Supporting the consistency of the research workflow

The final statistical analysis, visualizations, dashboard,
and report were collaborative team deliverables.

## 3. Research Questions

- Q1: Is higher tuition associated with higher graduate
  earnings, and does the relationship differ between
  public and private nonprofit institutions?

- Q2: Does the relationship remain after accounting
  for SAT scores and family income?

- Q3: Does the relationship change after accounting
  for regional price differences?

- Q4: Within selected bachelor's fields, how does the
  tuition–earnings relationship vary by institution type
  and academic field?

## 4. Data Sources and Usage Conditions

| Dataset | Provider | Purpose |
|---|---|---|
| College Scorecard institution data | U.S. Department of Education | Tuition, earnings and institutional characteristics |
| College Scorecard field-of-study data | U.S. Department of Education | Bachelor's program earnings |
| Consumer Price Index (CPI-U) | Bureau of Labor Statistics | Inflation adjustment |
| Regional Price Parities (RPP) | Bureau of Economic Analysis | Regional price adjustment |
| State boundary GeoJSON | Project input file | Geographic visualization |

### Official Data Sources

- College Scorecard:
  https://collegescorecard.ed.gov/data/

- Bureau of Labor Statistics:
  https://www.bls.gov/cpi/data.htm

- Bureau of Economic Analysis:
  https://www.bea.gov/data/prices-inflation/regional-price-parities-state-and-metro-area

The educational and economic datasets are publicly
accessible government statistical data. Users should
consult the original providers' usage conditions.

The project uses published aggregate statistics rather
than individual student records. Privacy-suppressed
observations are treated as missing values.

The original provider and license of the state boundary
GeoJSON require further verification.

Exact source release versions and original download dates
were not recorded. This is a documented reproducibility
limitation.

## 5. Methodology

### Data Preparation

- Select predominantly bachelor's institutions.
- Treat missing and privacy-suppressed values as missing.
- Align tuition with the relevant completion cohorts.
- Convert historical tuition and family income into
  2024 dollars using CPI-U.
- Merge institution, field and regional price datasets.
- Construct consistent analytical samples.

### Statistical Analysis

- Descriptive statistics and correlation analysis
- Log-log regression models
- Institution-type interaction terms
- Nested regression models
- State-clustered standard errors
- HC1 robust standard errors for field-level models
- Sensitivity checks and confidence intervals

The main public and private nonprofit sample contains
1,473 institutions. Models controlling for student
background and regional prices use the same sample
of 1,230 institutions.

## 6. Key Findings and Visualizations

### Q1: Tuition and Graduate Earnings

![Tuition and earnings](figures/fig1_q1_scatter.png)

The estimated tuition elasticities are 0.261 for public
institutions and 0.366 for private nonprofit institutions.

A 10% tuition difference is associated with approximately
2.5% and 3.5% higher median earnings, respectively.

However, the estimated sector slope difference is not
statistically significant (p = 0.322).

### Q2: Student Background

![Student background adjustment](figures/fig4_q2_coefficients.png)

On the same sample of 1,230 institutions, adding SAT
scores and family income reduces the public slope from
0.326 to 0.215 and the private nonprofit slope from
0.416 to 0.238.

The reductions suggest that student background is
important when interpreting the observed association.

### Q3: Regional Prices

![Regional price adjustment](figures/fig5_q3_coefficients.png)

After adding state Regional Price Parities, the estimated
tuition slopes decline further to 0.153 for public
institutions and 0.166 for private nonprofit institutions.

The remaining associations are positive, but smaller
than those observed in the unadjusted models.

### Q4: Field of Study

![Field-specific tuition slopes](figures/fig8_q4_coefficients.png)

Eight common bachelor's fields are examined using
eight pooled interaction models and sixteen sector slopes.

Fifteen of the sixteen slopes have confidence intervals
above zero. Public nursing has an estimated slope
of approximately 0.008, which is close to zero.

These findings indicate that the tuition–earnings
association varies across academic fields.

## 7. Research Limitations

- The analysis is observational and cannot establish
  a causal relationship between tuition and earnings.

- Published tuition does not represent the actual net
  cost paid by each student.

- Earnings data cover eligible federally aided
  completers who are working and not enrolled.

- SAT scores and family income cannot fully capture
  individual student backgrounds.

- Institutional location may differ from graduates'
  actual employment locations.

- Institution-level tuition is used as a proxy for
  program-level tuition.

- Public and private nonprofit institutions have
  limited overlap in their tuition ranges.

## 8. Repository Organization

- notebook/: Analysis notebook
- data_clean/: Cleaned datasets and data dictionary
- figures/: Statistical visualizations
- results/: Regression results and findings
- dashboard/: Interactive Plotly Dash application
- requirements.txt: Python dependencies
- run_notebook.py: Notebook execution script

The final report and project proposal provide additional
research documentation.

## 9. Reproduction Instructions

### Step 1: Obtain the complete project data

The original team repository contains the full project
structure and large raw data files stored using Git LFS.

Original team repository:

https://github.com/Pengyuanyuanmo/cisc7204-team05-semester-project

Install Git LFS from https://git-lfs.com/ and run:

    git lfs install
    git clone https://github.com/Pengyuanyuanmo/cisc7204-team05-semester-project.git
    cd cisc7204-team05-semester-project
    git lfs pull

The dataset/ directory must contain the original
institution, field-of-study, CPI, RPP and boundary files.

### Step 2: Install dependencies

Python 3.11 or newer is required.

    pip install -r requirements.txt

### Step 3: Run the analysis

From the project root directory, execute:

    python run_notebook.py

Alternatively, open notebook/Team05_Analysis.ipynb
in Jupyter and select Run All.

The notebook generates cleaned datasets, statistical
results and figures.

### Step 4: Launch the interactive dashboard

    python dashboard/app.py

Open the following address in a browser:

http://127.0.0.1:8051

An internet connection is required for the online
Plotly map layer. Static maps are available in figures/.

The original team package contains a recorded
reproducibility check. Independent reproduction of
this portfolio repository should also be verified.

## 10. Tools and Technologies

- Python
- pandas
- NumPy
- SciPy
- statsmodels
- Matplotlib
- Plotly
- Dash
- Jupyter Notebook
- GitHub

## 11. Project Status

Completed – Semester project analysis, statistical
results, visualizations and dashboard.

Further improvements include documenting exact data
release versions, strengthening reproducibility and
exploring additional explanatory variables.

## 12. Personal Data Science Portfolio

https://liu0417hy-code.github.io/

## 13. Acknowledgements

This project was collaboratively completed by
Class F, Team 05 at the University of Macau.

The individual contribution described in this
repository reflects my role within the team.
