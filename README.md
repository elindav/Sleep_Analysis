# Sleep Analysis: Statistical Exploration of Sleep Patterns

## Overview

This project investigates human sleep patterns using the **Sleep-EDF Expanded dataset** from PhysioNet. The main goal is to explore sleep-stage distributions, examine relationships between different stages of sleep, and identify factors associated with REM sleep duration.

The analysis applies statistical methods in R, including descriptive statistics, hypothesis testing, and linear regression. It also examines regression assumptions through diagnostic plots and statistical tests.

**Course:** CS108 – Statistics \
**Authors:** Elina Davtyan, Mari Minasyan, Nana Budaghyan \
**Institution:** American University of Armenia (AUA)

## Research Objectives

The project focuses on the following questions:

- How are sleep durations distributed across different sleep stages?
- Is there a statistically significant difference between NREM and REM sleep durations?
- Is there a significant difference between N2 and N3 sleep durations?
- Is there a linear relationship between NREM and REM sleep duration?
- How do NREM duration, wake time, and sleep-window starting time relate to REM duration?
- How well does a multiple linear regression model explain REM sleep duration, and are its assumptions satisfied?

## Dataset

The analysis uses the **Sleep-EDF Expanded Database**, specifically the Sleep-Cassette subset, available through PhysioNet.

Dataset: [Sleep-EDF Expanded – PhysioNet](https://physionet.org/content/sleep-edfx/1.0.0/)

Two processed CSV files are used:

- `recording_sleep_summary.csv` – contains sleep-stage durations and other summary measurements for each recording.
- `sleep_stage_intervals.csv` – contains individual sleep-stage annotation intervals.

The recording-summary dataset contains 153 recordings from 78 participants. For participant-level hypothesis testing and regression analysis, one recording per participant is retained, resulting in a sample of 78 observations. This prevents repeated recordings from the same participant from being treated as independent observations.

### Main Variables

| Variable | Description |
|---|---|
| `n1_minutes` | N1 sleep duration |
| `n2_minutes` | N2 sleep duration |
| `n3_minutes` | N3 sleep duration |
| `n4_minutes` | N4 sleep duration |
| `nrem_minutes` | Total NREM sleep duration |
| `rem_minutes` | REM sleep duration |
| `wake_minutes` | Time spent awake within the sleep window |
| `sleep_start_min` | Time when the scored sleep window starts, measured in minutes after recording begins |

## Methodology

The project is divided into the following analytical stages.

### 1. Data Preparation

- Importing and examining both datasets.
- Checking data types, missing values, and unusual observations.
- Identifying participants using recording identifiers.
- Selecting one recording per participant for independent participant-level analysis.
- Calculating total NREM duration from N1, N2, N3, and N4 sleep stages.

### 2. Exploratory Data Analysis

Descriptive statistics and visualizations are used to understand the distribution of sleep durations and identify patterns in the data.

This stage includes:
- Summary statistics.
- Histograms and boxplots.
- Comparisons of different sleep stages.
- Examination of variability and unusual observations.

### 3. Hypothesis Testing

Paired-samples t-tests are conducted to investigate differences between sleep stages.

Two comparisons are examined:

- **NREM vs. REM:** Testing whether the mean NREM duration differs from the mean REM duration.
- **N2 vs. N3:** Testing whether the mean duration of N2 sleep differs from the mean duration of N3 sleep.

Both tests use a significance level of 0.05 and include confidence intervals and diagnostic checks.

### 4. Linear Regression Analysis

Two regression models are developed to examine the relationship between REM and NREM sleep duration.

**Simple Linear Regression (SLR)**

The first model investigates whether NREM sleep duration is linearly associated with REM sleep duration.

`REM duration = β₀ + β₁(NREM duration) + ε`

**Multiple Linear Regression (MLR)**

The second model extends the analysis by including additional predictors:

- NREM sleep duration.
- Wake duration.
- Sleep-window starting time.

`REM duration = β₀ + β₁(NREM) + β₂(Wake) + β₃(Sleep Start) + ε`

The models are compared using R-squared, adjusted R-squared, and residual standard error.

The analysis also includes:
- Regression coefficient interpretation.
- Individual t-tests and an overall F-test.
- Multicollinearity assessment using Variance Inflation Factors (VIF).
- Confidence intervals and prediction intervals.

### 5. Model Diagnostics and Assumption Checks

The multiple linear regression model is evaluated using standard diagnostic methods:

- **Linearity:** Residuals vs. Fitted plot.
- **Normality:** Normal Q-Q plot and Shapiro-Wilk test.
- **Homoscedasticity:** Scale-Location plot.
- **Influential observations:** Residuals vs. Leverage plot and Cook's distance.

A logarithmic transformation of REM duration is also examined as a remedy check to assess whether it improves the normality of the model residuals.

## Technologies and Tools

- **R** – Statistical computing and analysis.
- **R Markdown** – Reproducible analysis and report generation.
- **RStudio** – Development environment.
- **Base R statistical functions** – Hypothesis testing, regression modeling, and diagnostics.
- **knitr / rmarkdown** – Generating the HTML report.

## Repository Structure

```text
Sleep_Analysis/
│
├── data/
│   ├── recording_sleep_summary.csv
│   └── sleep_stage_intervals.csv
│
├── Sleep_EDF_Analysis.Rmd
│
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/elindav/Sleep_Analysis.git
```

2. Open the project folder in RStudio.

3. Make sure the required R packages are installed:

```r
install.packages(c("rmarkdown", "knitr"))
```

4. Open `Sleep_EDF_Analysis.Rmd`.

5. Knit the R Markdown file to generate the HTML report.

Alternatively, run:

```r
rmarkdown::render("Sleep_EDF_Analysis.Rmd")
```

Make sure the `data` folder remains in the project directory so that the CSV files can be loaded correctly.

## Limitations

- The analysis uses a relatively small participant-level sample of 78 individuals.
- Only one recording per participant is retained for the main participant-level analysis.
- The data are observational, so regression relationships should not be interpreted as causal effects.
- Sleep patterns may vary between nights, which is not fully captured by using one recording per participant.
- The regression model includes only a limited number of explanatory variables.

## Conclusion

This project applies statistical methods to investigate human sleep patterns and relationships between different sleep stages. Through exploratory data analysis, hypothesis testing, and regression modeling, it examines how sleep durations are related and evaluates how well selected variables explain REM sleep duration.

The project also emphasizes the importance of checking statistical assumptions and evaluating model reliability before interpreting regression results.
