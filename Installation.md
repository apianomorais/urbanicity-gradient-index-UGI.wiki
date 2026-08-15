# Installation Guide

This page provides instructions for installing the required dependencies for both the R Shiny app and the Python CLI.

## R / Shiny App

### Requirements
- R (>= 4.0)
- RStudio (recommended, but optional)

### Install packages
Open R or RStudio and run:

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

### Run the app

shiny::runApp("R/UGI_user_EN.R")

## Python CLI

### Requirements
- Python >= 3.7
- pip (package manager)

### Install packages

pip install pandas numpy scikit-learn matplotlib seaborn

### Run the script (English version)

python python/UGI_user_EN.py

### Run the script (Portuguese version)

python python/UGI_user_PT.py

## Verify installation

To check if everything is working, run the Python script and enter a test locality (e.g., population 10,000, density 500 people/km², distance 10 km). You should see a UGI score between 0 and 100.

[⬅️ Back to Home](Home)