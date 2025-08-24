# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a healthcare data analytics project focused on heart disease prediction using clinical data. The project contains a cleaned dataset of 302 patient records with 14 attributes for analysis and visualization.

## Data Architecture

### Core Dataset Structure
- **Primary dataset**: `data_cleaned.csv` (302 records, 14 attributes)
- **Target variable**: Binary classification for heart disease presence (0/1)
- **Feature categories**:
  - Demographics: age, sex
  - Clinical measurements: trestbps (blood pressure), chol (cholesterol), thalach (max heart rate)
  - Diagnostic indicators: cp (chest pain type), fbs (fasting blood sugar), restecg (resting ECG), exang (exercise-induced angina)
  - Cardiac metrics: oldpeak (ST depression), slope (ST slope), ca (major vessels), thal (thalassemia)

### File Structure
- `data.xlsx` - Original raw data file
- `data_cleaned.csv` - Processed dataset ready for analysis
- `variable description.xlsx` - Data dictionary with variable definitions
- `Tableu portion.twbx` - Tableau workbook for data visualization
- `.Heart_Disease_Project.ipynb.icloud` - Jupyter notebook (stored in iCloud)

## Working with the Data

### Data Access
The cleaned dataset is the primary working file. All 14 variables are numeric with categorical variables already encoded:
- Binary variables: sex (0=female, 1=male), fbs, exang, target
- Categorical variables: cp (0-3), restecg (0-2), slope (0-2), ca (0-4), thal (0-3)

### Analysis Environment
This appears to be set up for:
- Jupyter notebook analysis (evidence of .ipynb file and checkpoints)
- Tableau visualization (existing .twbx workbook)
- Standard data analytics workflow with Excel data dictionary reference

### Data Integrity
The dataset is already cleaned and ready for machine learning or statistical analysis. No missing value handling or data preprocessing should be necessary for the cleaned CSV file.