# Day-of-Week Effect in DAX Returns

Statistical analysis of the day-of-week anomaly in DAX index returns, testing whether average returns and return volatility differ systematically across weekdays. Both classical and bootstrap-based inference methods are applied.

**Group project** — Spólnik, Trojszczak, Witkowska

## Research question

Financial markets are widely documented to exhibit a "day-of-week effect": returns on Mondays tend to be lower on average, while Fridays tend to be higher. This project tests whether this anomaly is present in DAX daily data, for both simple and logarithmic returns, and whether any observed differences are statistically significant.

## Data

DAX daily closing prices (`^dax_d.csv`) from Stooq.pl, merged with a trading calendar (`daty.csv`) to correctly assign each observation to its weekday. Missing prices (e.g. public holidays) are forward-filled before computing returns.

## Methodology

**Return computation**

Simple and logarithmic returns are computed separately for each weekday (Monday–Friday), treating each day's series as independent.

**Descriptive analysis**

- Time series plots of simple and log returns per weekday
- Summary statistics (mean, min, max, standard deviation, skewness, kurtosis) presented in comparative tables
- ACF correlograms per weekday and return type
- Ljung-Box autocorrelation test at lags 1–10 for each weekday series

**Normality testing**

Three tests applied to each weekday series: Shapiro-Wilk, Kolmogorov-Smirnov, and Jarque-Bera.

**Equality of means — bootstrap ANOVA**

Because return distributions are non-normal, a bootstrap ANOVA (10,000 resamples) is used alongside classical one-way ANOVA to test whether expected returns differ across weekdays. Applied to both simple and log returns.

**Equality of variances — pairwise bootstrap test**

All 10 pairs of weekdays are compared using a bootstrap variance test (10,000 resamples), producing a 5×5 matrix of p-values. Applied to both return types.

## Repository structure

```
├── efid1.Rmd          # Main analysis notebook (R Markdown)
├── ^dax_d.csv         # DAX daily price data (Stooq.pl)
├── daty.csv           # Trading calendar with weekday numbering
└── README.md
```

The compiled HTML report (`efid1.html`) is available in the [Releases](../../releases) section.

## Requirements

R packages: `readr`, `lubridate`, `dplyr`, `tidyr`, `moments`, `tseries`, `ggplot2`, `ggcorrplot`, `gridExtra`, `forecast`, `writexl`

Install all with:
```r
install.packages(c("readr", "lubridate", "dplyr", "tidyr", "moments",
                   "tseries", "ggplot2", "ggcorrplot", "gridExtra",
                   "forecast", "writexl"))
```
