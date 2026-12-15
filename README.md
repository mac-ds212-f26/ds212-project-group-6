---
editor: 
  markdown: 
    wrap: 72
---

# Project Title

# Democracy Throughout the Years: 1950–2000

**COMP/STAT 212 – Final Project \| Fall 2026 \| Group 6**

**Team Members:** Alara Yener, Andy Zhu, and Ciara Xu

## Project Overview

This project explores how political regimes around the world changed
between 1950 and 2000. Using data from TidyTuesday, V-Dem, and Our World
in Data, we examine the relationship between democracy, voting rights,
population distribution, and geographic regions.

Our analysis focuses on three main research questions:

-   How are democracy and full suffrage related, and how has the gap
    between them changed over time?
-   How has the distribution of the population across different
    political regimes changed between 1950 and 2000?
-   How do changes in political regimes differ across continents?
-   Research question: **How have global political regime types changed
    from 1950 to 2000?**

This repository contains our datasets, exploratory data analyses,
project proposal, case study, and final report (`index.qmd`).

## Software Requirements

We recommend using the following software to reproduce this project:

-   R version 4.5.1 or later
-   RStudio version 2024.12.1 Build 563 or later
-   Quarto version 1.6 or later
-   Git (for cloning the repository)

The main R packages used include `tidyverse`, `ggplot2`, `dplyr`,
`scales`, `vdemdata`, `sf`, `rnaturalearth`, `countrycode`, `knitr`, and
`plotly`.

## How to Run the Project

1.  Install R, RStudio, Quarto, and Git.

2.  Clone this GitHub repository or download and extract the ZIP file.

3.  Open `project.Rproj` in RStudio.

4.  Run the following commands in the R console to restore the required
    packages: install.packages("renv") renv::restore()

5.  If `vdemdata` is missing, install it using:
    renv::install("vdeminstitute/vdemdata")

6.  Open `index.qmd` and click **Render** to generate the final HTML
    report.

To render the entire project website, run the following command in the
RStudio Terminal: quarto render

## Expected Output

The final output is a Quarto website containing our research questions,
visualizations, key findings, limitations, and conclusions.

The main visualizations include:

-   **Line Chart:** Changes in democracy and full suffrage from 1950 to
    2000.
-   **Stacked Bar Chart:** A comparison of political regimes by country
    count and population in 1950 and 2000.
-   **Regional Bar Chart:** The distribution of political regimes across
    continents in 1950 and 2000.
-   **Interactive World Map:** An animated visualization of political
    regimes from 1900 to 2025, with a year slider and country-level
    hover information.

### Example Visualization

![Political Regimes by Country and
Population](regime-country-population.png)

Our findings show that democracy became more widespread between 1950 and
2000, although voting rights expanded faster than democracy. By 2000,
approximately 48% of the countries and territories in our sample were
democracies, representing approximately 53% of the population in our
sample.
