# I501 Group 2 Final Project (｡♥‿♥｡)
### Sex Differences in Coronary ♡Heart♡ Disease Risk Factors

Jenna Phillips · Anna Meyer · Samantha Sproles

---

## Project Overview
This is an overview that uses data from the Framingham Heart Study to look at sex differences in coronary heart disease (CHD) risk factors and predict the likelihood of developing CHD within 10 years. The analysis is a combination of SQL-based data cleaning, descriptive statistics, data visualization, and logistic regression modeling in Python. An overall model and sex-specific models were created to determine predictive performance and explore differences in cardiovascular risk factors between males and females.

## Dataset
The original dataset contains 4,240 observations and 16 variables. This includes demographic characteristics, lifestyle behaviors, clinical measurements, and 10-year CHD outcomes.

The dataset was cleaned using MySQL and phpMyAdmin. After missing values, duplicate records, and variable validity were evaluated, this left us with 3,658 complete observations that were used for logistic regression. The full cleaned dataset was used for descriptive analysis.

## Project Files

| File | Description | Author |
|---|---|---|
| `Framingham_Analysis.ipynb` | Descriptive statistics, overall and sex-specific logistic regression models, model evaluation, and interactive CHD risk prediction tool | Jenna |
| `Framingham_Visualizations.ipynb` | Visualizations comparing CHD risk factors by sex | Sammy |
| `framingham_clean.csv` | Cleaned Framingham dataset containing 4,240 observations | Group |
| `figures/` | PNG exports of all charts | Sammy |
| `results/` | Exported sex-specific model performance metrics and regression coefficients | Jenna |

---

## How to Run

**Requirements:** `pandas`, `numpy`, `matplotlib`, `scipy`, `scikit-learn`

### Analysis Notebook
1. Download or clone this Github repository
2. Make sure `framingham_clean.csv` and `Framingham_Analysis.ipynb` are located in the same directory.
3. Open `Framingham_Analysis.ipynb` in Jupyter.
4. Run all cells top to bottom (**Kernel -> Restart & Run All**)
5. Enter patient characteristics when prompted by the interactive CHD risk prediction tool.

The analysis notebook uses the included cleaned CSV file and does not require a connection to the MySQL database.

~ Note: `Framingham_Visualizations.ipynb` includes the original MySQL connection code used during development (requires local database credentials), followed by the visualization and analysis code.

### Output Files

- Generated charts and visualizations are available in the `figures/` folder.
- Sex-specific model performance metrics and regression coefficients are available in the `results/` folder.

## Additional Documentation
Detailed methodology, statistical findings, model evaluation, interpretation of sex-specific risk factors, and study limitations will be discussed in the final project report.
The interactive CHD risk prediction tool was developed for educational and research purposes only. It is not intended for clinical decision-making.

---

## Dataset

Framingham Heart Study — 4,240 participants, 16 variables, 10-year CHD risk outcome. ♡
