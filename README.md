# Ocean Data Analysis

Three data analysis projects on real ocean and climate data, written in Python as Jupyter notebooks for **OCES 3301** at HKUST. Each one starts from a scientific question, works through exploratory analysis and statistical testing, and ends with what the data can and can't support.

All three notebooks load their data remotely, so they run anywhere with an internet connection, including Colab.

| # | Project | Methods | Open |
|---|---------|---------|------|
| 1 | [Surface Argo data by basin: temperature, salinity and TEOS-10 density](notebooks/01_argo_surface_density.ipynb) | Descriptive stats, Pearson/Spearman correlation, Shapiro-Wilk, Levene, Welch's t-test, Mann-Whitney U, finite-difference derivatives of the equation of state | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nvrs-stack/ocean-data-analysis/blob/main/notebooks/01_argo_surface_density.ipynb) · [nbviewer](https://nbviewer.org/github/nvrs-stack/ocean-data-analysis/blob/main/notebooks/01_argo_surface_density.ipynb) |
| 2 | [Bacterial abundance at Pivers Island, 2011 to 2013](notebooks/02_bacteria_pivers_island.ipynb) | Log transforms, partial correlation, effective sample size for autocorrelated series, linear and multi-linear regression, AIC/BIC model selection, leave-one-year-out validation, PCA, ANOVA, Kruskal-Wallis, Tukey HSD | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nvrs-stack/ocean-data-analysis/blob/main/notebooks/02_bacteria_pivers_island.ipynb) · [nbviewer](https://nbviewer.org/github/nvrs-stack/ocean-data-analysis/blob/main/notebooks/02_bacteria_pivers_island.ipynb) |
| 3 | [El Niño and tropical Pacific warming, 1910 to 2010](notebooks/03_elnino_ersst.ipynb) | Linear trends, seasonal anomalies, Niño 3.4 index, power spectra (periodogram, Welch), EOF/PCA, sensitivity tests | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nvrs-stack/ocean-data-analysis/blob/main/notebooks/03_elnino_ersst.ipynb) · [nbviewer](https://nbviewer.org/github/nvrs-stack/ocean-data-analysis/blob/main/notebooks/03_elnino_ersst.ipynb) |

---

## 1. What sets surface ocean density: temperature or salinity?

![TS diagram of surface Argo data with sigma_0 isopycnals](figures/argo_ts_diagram.png)

**Data:** 600 surface measurements from Argo profiling floats, 200 each from the North Atlantic, the "Arctic" and the Southern Ocean, with Conservative Temperature and Absolute Salinity. Density ($\sigma_0$) is computed with the TEOS-10 equation of state and cross-checked against the official `gsw` package.

**Key findings**

- The North Atlantic is the saltiest basin but also the *lightest*, because it is about 20 °C warmer than the Southern Ocean and temperature wins out.
- In every basin, temperature drives more of the density variation than salinity: by a factor of about 2 in the North Atlantic and 1.4 to 1.7 in the colder basins. This holds even in the Southern Ocean, where the thermal expansion coefficient is four times smaller.
- The Arctic and Southern Ocean reach almost the same density from quite different temperature and salinity, with the two effects nearly cancelling. Their medians are statistically indistinguishable (Mann-Whitney p = 0.28), but the Arctic is more than twice as spread out.
- A strong pooled T-S correlation (r = 0.83) turns out to be mostly a between-basin effect, much weaker within any single basin.

---

## 2. What controls bacterial abundance in a coastal estuary?

![Weekly bacterial abundance and temperature, plus standardised monthly climatology](figures/bacteria_timeseries.png)

**Data:** 151 weekly samples from the Pivers Island Coastal Observatory, North Carolina (2011 to 2013): bacterial cell counts from flow cytometry plus temperature, chlorophyll, salinity, pH, DIC and nutrients. Four hypotheses are tested (temperature, food supply, nutrients, seasons).

**Key findings**

- Temperature is the best single predictor (r = 0.46 with ln B), but it explains only about a fifth of the variance, and the fitted Q10 of about 1.3 is well below the textbook growth-rate value of 1.9, which the data rejects.
- Chlorophyll's correlation with bacteria is mostly shared with temperature (partial r drops from 0.40 to 0.19).
- AIC and BIC favour bigger models (via forward selection), but those extra variables **don't improve predictions of a held-out year**. A good reminder that in-sample fit and out-of-sample skill aren't the same thing.
- The seasonal signal is really a winter low (about 42% below summer, Tukey p < 1e-5) against a fairly flat rest of the year, so a switch-like model may fit better than a straight line.
- Weekly samples are autocorrelated, so naive p-values are too small; the notebook estimates an effective sample size to correct for this.

---

## 3. How regular is El Niño, and how much has the tropical Pacific warmed?

![First two EOF patterns of tropical Pacific SST, with their time series against the Niño 3.4 and Modoki indices](figures/elnino_eof_patterns.png)

**Data:** monthly sea surface temperature from NOAA ERSST v5 on a 2° grid (January 1854 to March 2021), with 1910 to 2010 used for the main analysis. The Niño 3.4 index is the average over 5°S to 5°N and 170°W to 120°W, checked against the CPC version.

**Key findings**

- The tropical Pacific (30°S to 30°N) warms by 0.73 °C per century over 1910 to 2010, but only 0.35 °C per century if the line is fitted from 1854. A straight line describes the longer record poorly, since temperatures dip to their lowest around 1910 to 1920, and the 19th-century part relies on much sparser ship observations.
- A simple box average reproduces the CPC Niño 3.4 index almost exactly (r = 0.99997, rms difference 0.008 °C, 1950 to 2019).
- El Niño variability sits in a broad band of about 2 to 7 years. The individual peaks (e.g. 3.6 and 5.6 years) depend on which years go in, so neither should be quoted as *the* El Niño period.
- The leading EOF is the El Niño pattern, with 49% of the variance, and it follows Niño 3.4 closely (r = 0.95). The second (10%) resembles the central-Pacific "Modoki" pattern, but it is only just separated from the third.
- The EOFs depend on the preprocessing. Without the 12-month rolling mean, the seasonal cycle becomes the leading pattern (77%) and El Niño drops to second.

---

## Running locally

```bash
pip install -r requirements.txt
jupyter lab notebooks/
```

## Data sources

- Argo surface subset and Pivers Island data are loaded from the public course repository [julianmak/OCES3301_data_analysis](https://github.com/julianmak/OCES3301_data_analysis).
- NOAA ERSST v5 sea surface temperature and the CPC Niño 3.4 index in notebook 3 are loaded from the same course repository.
- The TEOS-10 density routine `sigmai_dep` in notebook 1 was provided in the assignment brief (adapted from the GSW MATLAB toolbox, [TEOS-10.org](http://www.teos-10.org)).
- Full references are in the bibliography at the end of each notebook.
