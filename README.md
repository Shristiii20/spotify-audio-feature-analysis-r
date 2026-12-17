
# Analyzing Global Music Trends Using Spotify Audio Features

### A Data-Driven Analysis in R

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Spotify](https://img.shields.io/badge/Spotify-1DB954?style=flat-square&logo=spotify&logoColor=white)
![Conference](https://img.shields.io/badge/useR!-2026-1DB954?style=flat-square)

## Overview

A statistical research project investigating the relationship between Spotify audio features and track popularity using exploratory data analysis, Pearson correlation, and hierarchical regression in R.

The study analyzes 114,000 tracks to evaluate the explanatory contribution of eight audio characteristics to music popularity.

## Conference Recognition

Accepted as a poster contribution at **useR! 2026**, an international conference on R and statistical computing.

- **Location:** Warsaw, Poland
- **Dates:** July 6–9, 2026
- **Abstract ID:** #207
- **Presentation:** Pre-recorded virtual presentation
- **Authors:** Shristi Y and Dr. Prince Sharma
- **Institution:** Indian Institute of Information Technology Una


  [Research Report](./report) 
  [Conference Poster](./poster) 
  [Conference Certificate](./conference/certificate.png)


## Dataset

| Attribute | Details |
|---|---|
| Observations | 114,000 tracks |
| Variables | 22 |
| Selected Predictors | 8 |
| Target Variable | Track Popularity (0–100) |

Audio features include danceability, energy, valence, acousticness, instrumentalness, speechiness, tempo, and loudness.

## Methodology

1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Pearson correlation analysis
4. Hierarchical OLS regression
5. ANOVA and nested model comparison
6. Statistical interpretation and visualization

## Results

| Model | Predictor Block | R² | Adjusted R² |
|---|---|---:|---:|
| Model 1 | Danceability, Energy, Valence | 0.0057 | 0.0056 |
| Model 2 | + Acousticness, Instrumentalness, Speechiness | 0.0218 | 0.0218 |
| Model 3 | + Tempo, Loudness | 0.0224 | 0.0223 |

### Key Findings

- All eight predictors were statistically significant in the full regression model.
- Danceability showed a positive association with track popularity.
- Model 2 contributed the largest incremental improvement in explained variance.
- Audio features collectively explained approximately 2.24% of the observed variance in popularity.

The findings highlight the distinction between statistical significance and practical explanatory power.

## Visualizations

The analysis includes popularity distributions, correlation heatmaps, scatter plots, boxplots, and regression coefficient plots.

[View all visualizations](./figures)

## Tech Stack

**Language:** R

**Libraries:** tidyverse, ggplot2, dplyr, janitor, corrplot, broom, patchwork, scales, viridis.

**Statistical Methods:** Descriptive Statistics, Pearson Correlation, Multiple Linear Regression, Hierarchical Regression, ANOVA.

## Repository Structure

```text
spotify-audio-feature-analysis-r/
├── data/       # Dataset
├── figures/    # Statistical visualizations
├── poster/     # Conference poster
├── report/     # Research report
├── scripts/    # R source code
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Shristiii20/spotify-audio-feature-analysis-r.git
```

Install the required R packages:

```r
install.packages(c(
  "tidyverse", "ggplot2", "dplyr",
  "janitor", "corrplot", "broom",
  "patchwork", "scales", "viridis"
))
```

Open the project in RStudio, verify the dataset paths, and execute the analysis scripts in the `scripts/` directory.

## Authors

**Shristi Y**  
B.Tech — Computer Science and Engineering (Data Science)  
Indian Institute of Information Technology Una

**Dr. Prince Sharma**  
Co-author and Faculty Mentor  
Indian Institute of Information Technology Una
