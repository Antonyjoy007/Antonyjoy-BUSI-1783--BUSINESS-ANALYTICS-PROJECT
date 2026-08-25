# Seasonal Differences in Customer Review Sentiment and Star Ratings

## MSc Business Analytics Dissertation Repository

**University of Greenwich — 2026**

This repository contains the data and Python/Jupyter notebooks used for the dissertation:

**“Seasonal Differences in Customer Review Sentiment and Star Ratings: A Quantitative Analysis of Selected Competing Traditional UK Supermarket Chains on Trustpilot.”**

The project compares Tesco, Sainsbury's and Morrisons using Trustpilot reviews posted between 1 July 2025 and 30 June 2026.

## Repository structure

```text
01_data/
├── 01_raw/
│   ├── TESCO DATA(1).csv
│   ├── SAINSBURY DATA(1).csv
│   └── MORRISONS DATA(1).csv
├── 02_intermediate/
│   ├── COMBINED DATASET FINAL(1).csv
│   └── PREPROCESSED DATASET FINAL(1).csv
├── 03_final/
│   └── FINAL SAMPLE 600.csv
└── 04_manual_validation/
    ├── MANUAL_VALIDATION_180_BLINDED(3).csv
    └── MANUAL_VALIDATION_KEY_DO_NOT_SHOW_CODERS(3).csv

02_notebooks/
├── TRUSTPILOT_DATA_SCRAPING_CODE.(1).ipynb
├── DATA_PREPROCESSING_NOTEBOOK_FINAL(2).ipynb
└── ANALYSIS_DISSERTATION(2).ipynb

03_documentation/
└── DATA_DICTIONARY.md

README.md
requirements.txt
```

## Data workflow

The three retailer-level datasets contain 18,736 raw reviews in total:

- Sainsbury's: 14,291
- Tesco: 2,643
- Morrisons: 1,802

After date filtering and data cleaning, `PREPROCESSED DATASET FINAL(1).csv` contains 17,094 usable reviews.

A balanced stratified sample with random seed 42 produced `FINAL SAMPLE 600.csv`, containing:

- 200 reviews per retailer
- 150 reviews per season
- 50 reviews in each retailer × season group
- 600 reviews in total

## Manual validation

`MANUAL_VALIDATION_180_BLINDED(3).csv` contains the 180-review blinded human-coding sample.

`MANUAL_VALIDATION_KEY_DO_NOT_SHOW_CODERS(3).csv` contains the corresponding validation key with retailer, season, rating and VADER information withheld from the coders during classification.

## Notebooks

### `TRUSTPILOT_DATA_SCRAPING_CODE.(1).ipynb`
Documents the Selenium, BeautifulSoup and Pandas data-collection workflow.

### `DATA_PREPROCESSING_NOTEBOOK_FINAL(2).ipynb`
Combines the retailer datasets, cleans the review data, applies the study-period filter, assigns seasons and produces the balanced final sample.

### `ANALYSIS_DISSERTATION(2).ipynb`
Contains the final dissertation analysis, including VADER sentiment analysis, manual validation, descriptive statistics, two-way ANOVA, Holm-adjusted comparisons, ordinal logistic regression, Spearman correlation, diagnostics and robustness checks.

## Running the notebooks

Install the required Python packages:

```bash
pip install -r requirements.txt
```

The notebooks use relative paths matching the folder structure above.

## Ethics and data-use note

The research used publicly accessible Trustpilot review content and excluded reviewer names, profile links, photographs, locations and other directly collected profile identifiers.

The CSV files contain written third-party review text. Anyone making the repository public or reusing the data should ensure that doing so is consistent with applicable University research-ethics requirements, data-protection obligations, Trustpilot's current terms and any relevant permissions.

## Author

**Antony Joy**  
MSc Business Analytics  
University of Greenwich  
2026
