# Healthcare Spending and Life Expectancy Analysis

Academic research project examining healthcare expenditure, life expectancy and financial barriers to healthcare access, with a focus on Kazakhstan.

## Data and methods
- World Bank indicators: life expectancy, health expenditure per capita and health expenditure as a share of GDP.
- Survey of 1,013 respondents in Kazakhstan (restricted data).
- Data cleaning, exploratory analysis, comparative analysis, visualisation, correlation and regression.
- Final paper: chi-square test, Spearman correlation and Mann–Whitney U test.

## Key findings
The final paper reports that Kazakhstan occupies an intermediate position among countries with similar healthcare expenditure. Out-of-pocket payments and payment difficulties were common in the sample. The final tests did not identify statistically significant associations between out-of-pocket payment frequency and avoidance of medical visits due to cost. The online, self-reported survey may not represent the whole population.

## Repository contents
- [healthcare_analysis.ipynb](healthcare_analysis.ipynb): cleaned exploratory notebook; public World Bank analysis and a restricted survey section.
- [research-report.pdf](research-report.pdf): final research paper, including aggregate figures.
- [requirements.txt](requirements.txt): Python dependencies.

## How to run
Install the dependencies with `pip install -r requirements.txt`. Open the notebook in Jupyter or Google Colab. Sections 1–3 use the public World Bank API and require internet access. Section 4 requires authorised access to the original survey spreadsheet, which is not distributed. Section 5 summarises the reported final results.

## Privacy and reproducibility
Individual survey responses and saved notebook outputs are not published. The exploratory notebook analyses payment difficulty and includes regression; the final report focuses on out-of-pocket payment frequency and also includes a Mann–Whitney U test not present in the supplied notebook. The two should not be treated as identical analyses. Public API data may change. The complete analysis has not been rerun for this publication copy.

## Technologies
Python, pandas, NumPy, Matplotlib, SciPy, statsmodels, requests, openpyxl; Google Colab and Excel were used during the research.

## Authors
Ulyana Timofeyeva and Aiziya Sagyntay — Narxoz University, School of Digital Technologies, Applied Mathematics in the Digital Economy, Research Methods (2026).
