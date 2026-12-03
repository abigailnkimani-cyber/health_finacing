# Health System Financing and Access

Data Analytics Final Capstone

## Question
Do countries that finance health through pooled public funding achieve broader service coverage and better protection from financial hardship than those that rely on household payments, and where does Kenya sit?

## Data
World Bank DataBank, Health Nutrition and Population Statistics (HNP and WDI). The download has 217 countries and 15 indicators for 2000 to 2025, and the analysis uses 2000 to 2023.

Indicators cover health expenditure (per capita, share of GDP, out-of-pocket, government and external shares), the UHC service coverage index, under-5 and maternal mortality, skilled births, life expectancy, immunization, and physicians, nurses and hospital beds.

## Progress
- Cleaned the raw file and reshaped it to long and wide formats.
- Counted usable rows for each research question.
- Next: exploratory charts, income group metadata, and a second download for financial protection indicators.

## Files
- data_cleaning.ipynb`: cleaning and reshaping notebook
- `requirements.txt`: Python packages
- `data/`: raw and processed data

## Run
```
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
jupyter lab
```
Place the DataBank CSV in the project folder and set `DATA_PATH` in the notebook's configuration cell.

## Limitations
The UHC index and financial protection indicators are sparse. Findings will be framed as associations, not causal claims.

## Authors
Abigail Kimani
