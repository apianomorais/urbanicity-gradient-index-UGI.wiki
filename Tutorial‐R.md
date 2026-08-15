# Tutorial: Using the R Shiny App

This tutorial guides you through calculating the UGI for a new locality using the interactive Shiny application.

## Step 1: Launch the app

Open R or RStudio and run:

shiny::runApp("R/UGI_user_EN.R")

The app will open in your web browser.

## Step 2: Enter basic information

In the "Basic Information" panel, fill in:

- Locality Name: e.g., "Springfield"
- Population Size: e.g., 15000
- Population Density: e.g., 350 (people/km²)
- Distance to Urban Center: e.g., 8 (km)

## Step 3: Assess infrastructure

Navigate through the tabs (Economic, Health, Transportation, etc.) and for each item, select "Yes" if present, "No" if absent.

The Shiny app automatically uses the PCA-derived weights from the calibration dataset.

## Step 4: Calculate UGI

Click the "Calculate UGI Score" button. The app will compute the score and display:

- The final UGI score (0-100)
- Classification (Rural, Semi-Rural, Urban, Highly Urban)
- Component breakdown (population, density, distance, infrastructure)
- Infrastructure summary by category
- Charts and tables

## Step 5: Download results

Click the "Download Results (JSON)" button to save the results as a JSON file for later use.

## Example output

For a locality with:
- Population: 15,000
- Density: 350/km²
- Distance: 8 km
- Infrastructure: most basic services present (schools, health centre, public market, etc.)

The UGI score might be around 45-55, indicating a Semi-Rural to Urban transition.

[⬅️ Back to Home](Home)