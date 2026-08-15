# Frequently Asked Questions (FAQ)

## General Questions

### What is the UGI?
The Urbanicity Gradient Index (UGI) is a continuous measure from 0 to 100 that quantifies the degree of urban development in a locality.

### What does a score of exactly 50 mean?
The 50-point threshold represents the boundary between rural (≤ 50) and urban (> 50) characteristics. Scores close to 50 indicate transitional/peri-urban areas.

### Can I compare UGI scores across different countries?
Yes, the UGI is designed for cross-regional comparison. However, the weights were calibrated using a Brazilian dataset. For other regions, recalibration with local data is recommended.

## Usage Questions

### What if I don't have all 37 infrastructure variables?
The scripts automatically fill missing columns with 0 (absent). For accurate results, collect as many variables as possible.

### Can I use the UGI for intra-urban analysis (e.g., neighborhoods)?
The current version assigns a single score to an entire locality. For intra-urban analysis, apply the framework to disaggregated spatial units (e.g., census tracts).

### How do I interpret the component scores?
Each component score shows how many points that dimension contributed to the final UGI. A high infrastructure score (e.g., 35/40) indicates strong service provision.

## Technical Questions

### Why does my script say "File not found"?
Run the script from the project root (where the data/ folder is located). If you moved the script, adjust the file path to data/complete_data.csv.

### Can I run the Shiny app without RStudio?
Yes, from the terminal:
R -e "shiny::runApp('R/UGI_user_EN.R')"

### What Python packages are required?
See the Installation page. In short:
pandas numpy scikit-learn matplotlib seaborn

## Reproducibility Questions

### How can I reproduce the paper's results?
1. Clone the repository.
2. Run the R Shiny app or Python CLI.
3. The scripts automatically use the complete_data.csv dataset.

### Are the 5,000 simulations reproducible?
Yes. The R environment includes the full simulation code with a fixed random seed (set.seed(123)).

## Data Questions

### Where does complete_data.csv come from?
It was compiled from direct observation, IPECE municipal profiles, IBGE data, and Cox (2023). See the Dataset page for details.

### Can I add my own locality to the dataset?
Yes. Add new rows to the CSV and recalibrate, or use the interactive calculator for a single locality.

[⬅️ Back to Home](Home)