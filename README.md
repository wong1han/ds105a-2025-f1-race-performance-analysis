# F1 Performance Analysis - 2025 Season

## Overview
This project was built during the DS105 course (2025/2026 Autumn Term) at LSE.
It analyzes 2025 Formula 1 sessions to examine key factors influencing race performance, including:
- Tyre degradation
- Weather impact on lap times
- Optimal pit stop windows

## Team Members
- Yihan ([wong1han](https://github.com/wong1han)) --- Tyre degradation analysis
- Zain ([zain-001](https://github.com/zain-001)) --- Weather impact analysis
- Poppy ([p-v-elliot](https://github.com/p-v-elliot)) --- Pip stop window analysis

## Data Source
All data is sourced from [OpenF1](https://openf1.org) - a free, open API requiring no authentication or API keys.

## Setup

### Requirements
Install the following Python packages:
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels sqlite3
```

### Project Structure
```
├── data/
│   ├── raw/                    # Raw JSON data from OpenF1
│   └── processed/              # Cleaned CSV files and SQLite database
├── notebooks/
│   ├── 01_data_collection.ipynb              # Fetching data from OpenF1
│   ├── 02_data_cleaning.ipynb                # Data preprocessing
│   ├── 03_build_database.ipynb               # Creating SQLite database
│   ├── 04(1)_tyre_degradation_analysis.ipynb # Tyre degradation modeling
│   ├── 04(2)_tyre_degradation_visualisation.ipynb # Tyre degradation plots
│   └── 04_data_analysis_q2.ipynb             # Weather impact analysis & plots
├── docs/                       # Project website (HTML)
└── src/                        # Helper functions and utilities
```

## Running the Analysis

**Run notebooks in the following order:**

1. **Data Collection**: `01_data_collection.ipynb`
   - Fetches data from OpenF1 API
   - Saves raw JSON files to `data/raw/`

2. **Data Cleaning**: `02_data_cleaning.ipynb`
   - Processes raw data
   - Outputs cleaned CSVs to `data/processed/`

3. **Database Setup**: `03_build_database.ipynb`
   - Creates SQLite database (`data/processed/database.db`)
   - Consolidates cleaned data

4. **Analysis Notebooks** (can be run independently after steps 1-3):
   - `04(1)_tyre_degradation_analysis.ipynb` - Statistical analysis of tyre wear
   - `04(2)_tyre_degradation_visualisation.ipynb` - Visualizations and plots
   - `04_data_analysis_q2.ipynb` - Weather and temperature effects

## Key Findings
Visit our [project website](https://wong1han.github.io/ds105a-2025-f1-race-performance-analysis/) for detailed findings and visualizations.

## Notes
- No API keys or authentication required
- All data is from the 2025 F1 season
- The SQLite database (`database.db`) can be queried directly for custom analysis
