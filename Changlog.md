# Changelog

All notable changes to the UGI Calculator will be documented in this file.

## [1.0.0] – 2026-08-15 (Initial Release)

### Added
- R Shiny app (R/UGI_user_EN.R) with interactive graphical interface.
- Python CLI in English (python/UGI_user_EN.py).
- Python CLI in Portuguese (python/UGI_user_PT.py).
- Calibration dataset (data/complete_data.csv) with 100 localities.
- PCA-based infrastructure weights derived from the calibration dataset.
- README.md with instructions, citation, and DOI badge.
- MIT License and .gitignore for R and Python.
- Wiki documentation (Home, Installation, Tutorials, Dataset, Methodology, FAQ, Contributing, Changelog).

### Features
- Calculate UGI scores from 0 to 100.
- Classification: Rural, Semi-Rural, Urban, Highly Urban.
- Component breakdown: population, density, distance, infrastructure.
- Infrastructure assessment across 7 domains and 37 variables.
- JSON download of results (Shiny app).
- Reproducible random seed for simulations (set.seed(123)).

### Validation
- Perfect classification accuracy (Cohen's kappa = 1.00).
- MAE < 0.25 UGI points at minimum sample size (50 localities).
- 5,000 simulations across sample sizes (50, 60, 70, 80, 90).

## Future Releases (Planned)

- [ ] Support for custom infrastructure variables without code changes.
- [ ] Additional language support (Spanish, French).
- [ ] Integration with GIS data for automatic distance calculation.
- [ ] Web-based version (deploy Shiny app to shinyapps.io).
- [ ] Zenodo integration for DOI generation.

[⬅️ Back to Home](Home)