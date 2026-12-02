# HUANG LINJIE — Data Science Portfolio

**Class B · CISC7204 Data Science and Data Visualization · University of Macau**

## About Me

I am a graduate student at the University of Macau developing practical skills in data science and data visualisation. I enjoy turning a broad question into a reproducible workflow: obtaining documented data, checking its quality, choosing an appropriate analysis, and communicating what the evidence does and does not show. My current work focuses on exploratory data analysis, statistical thinking, and clear visual explanations for non-specialist audiences.

## Technical Skills

| Area | Tools and methods |
|---|---|
| Programming | Python, SQL, Markdown |
| Data preparation | pandas, NumPy, data cleaning, dataset integration, missing-value checks |
| Analysis | Exploratory data analysis, Pearson and Spearman correlation, regression foundations |
| Visualisation | Matplotlib, Seaborn, Plotly, labelled static and animated charts |
| Reproducibility | Jupyter Notebook, virtual environments, requirements files, Git, GitHub |
| Communication | Data storytelling, research documentation, APA referencing, presentations |

## Featured Project: Economic Development and Obesity

**A global cross-country and regional analysis from 1990 to 2024**

### Research Question

How has the relationship between GDP per capita and adult obesity prevalence across countries changed from 1990 to 2024, and how does this relationship vary across world regions?

### Approach

I used public aggregate data from the World Health Organization and World Bank, compiled by Our World in Data. The Python workflow validates country-year records, calculates annual Pearson and Spearman correlations, compares six OWID regions, and produces labelled visualisations. GDP per capita is measured in constant 2021 international dollars at purchasing power parity. Adult obesity is the share of adults aged 18 or above with BMI of at least 30 kg/m².

### Key Visualisation

![Scatter plot showing GDP per capita and adult obesity prevalence across 186 countries in 2024](images/gdp_obesity_2024.svg)

In 2024, the analysis covered **186 countries**. Pearson's correlation using log10 GDP per capita was **0.381**, while Spearman's rank correlation was **0.428**. This is a moderate positive association rather than evidence that GDP alone determines obesity.

### Change Over Time

![Line chart of annual GDP and obesity correlations from 1990 to 2024](images/annual_correlation_1990_2024.svg)

The Pearson log-GDP correlation changed from **0.418 in 1990** to **0.381 in 2024**. The Spearman correlation weakened from **0.630** to **0.428** over the same period. These are repeated cross-country comparisons, not estimates of within-country causal effects.

### Regional Comparison

![Bar chart comparing regional median adult obesity in 1990 and 2024](images/regional_obesity_1990_2024.svg)

Oceania had the highest unweighted regional median in 2024 at **41.62%**, followed by North America at **34.92%**. Every region's median increased from 1990. North America and South America showed the largest median increases, approximately **23.66** and **22.29 percentage points** respectively.

### Limitation

This observational country-level analysis cannot establish causation or describe individual-level risk. GDP per capita omits income distribution and other social determinants of health. Regional medians are unweighted, and the available-country sample changes slightly across years. Balanced-panel and fixed-effects sensitivity checks are still needed.

### Project Links and Status

- [Open the project repository](https://github.com/Hygge19-re/data-science-project)
- [Read the methodology, findings, and reproduction instructions](https://github.com/Hygge19-re/data-science-project#instructions-for-running-the-analysis)
- **Status:** Ongoing. The core descriptive and correlation analysis is complete; fixed-effects and additional sensitivity analyses are planned.

## Course Assignments

- [Assignment 01: King County house price prediction](https://github.com/Hygge19-re/assignment-01-king-county-housing) compares simple, multiple, polynomial, and Ridge linear models, lifting test R squared from 0.493 to 0.751.
- [Assignment 02: Automobile sales during recessions](https://github.com/Hygge19-re/assignment-02-automobile-sales) uses Matplotlib, Seaborn, and a Plotly Dash dashboard to show how sales, advertising, prices, and unemployment shift in downturns.

## Next Improvement

The workflow has been verified in a clean virtual environment. Next, I will compare the available-case results with a balanced country panel and add a within-country model before treating the work as the final semester-project version. I will also ask a classmate to identify the project's purpose, main finding, and limitation, then record and implement one specific improvement.

## Contact

[GitHub: Hygge19-re](https://github.com/Hygge19-re)

---

Built with GitHub Pages for CISC7204. Data and visualisations attribute WHO, the World Bank and partner providers, and Our World in Data.
