# Installation Guide

This page provides instructions for installing the required dependencies for both the R Shiny app and the Python CLI.

---

## R / Shiny App

### Requirements
- R (≥ 4.0)
- RStudio (recommended, but optional)

### Install packages
Open R or RStudio and run:

```r
install.packages(c(
  "shiny",
  "shinydashboard",
  "DT",
  "plotly",
  "shinycssloaders",
  "shinyWidgets",
  "readr",
  "dplyr",
  "ggplot2",
  "jsonlite",
  "R6"
))