# Chicago Pothole Resolution Prediction

CS 418 final project by Ammar, Angelo and Michael.

We study what is associated with how long Chicago's 311 system takes to close pothole requests (by area, season, complaint type and weekly volume), and whether closure time can be predicted from information available when a request is created.

## Contents
| Path | What it is |
|---|---|
| `chicago_potholes_final_project.ipynb` | All code: data cleaning, EDA, feature building, models, results and conclusions |
| `report/final_report.pdf` (`.docx`) | 3-page final report |
| `report/progress_report.pdf` | Progress report (November 2026) |
| `results/` | Model comparison and tuning tables, and key figures |

## Data
The data is too large for the repository, so it is referenced here and cleaned by the notebook (Sections 1–2; Section 5 writes the cleaned CSVs).
- **City of Chicago 311 Service Requests**, dataset `v6vf-nfxy`: https://data.cityofchicago.org/Service-Requests/311-Service-Requests/v6vf-nfxy. Export filtered to "Pothole in Street Complaint" and "Alley Pothole Complaint", snapshot November 12, 2026 (243,872 requests, January 2023–November 2026).
- **NOAA GHCN-Daily**, Chicago O'Hare station `USW00094846`: https://www.ncei.noaa.gov/access/search/data-search/daily-summaries
- **U.S. Census Bureau ACS 5-year detailed tables** (2017–2021 through 2020–2024), by ZIP code tabulation area, through the Census API (a free API key is required).

### Citations
- City of Chicago. (2026). *311 Service Requests* [Data set]. Chicago Data Portal. https://data.cityofchicago.org/d/v6vf-nfxy
- Menne, M. J., et al. (2012). *Global Historical Climatology Network – Daily (GHCN-Daily), Version 3* [Data set]. NOAA National Climatic Data Center. https://doi.org/10.7289/V5D21VHZ
- U.S. Census Bureau. (2022–2026). *American Community Survey 5-year estimates*, Detailed Tables, by ZIP Code Tabulation Area [Data set]. Census Data API. This product uses the Census Bureau Data API but is not endorsed or certified by the Census Bureau.

## How to run
1. Open the notebook in Google Colab and mount Google Drive.
2. Put the 311 export and `USW00094846.csv` in a Drive folder and set `CSV_PATH` in Section 1.
3. Run all cells; enter a Census API key when prompted. Results are written to `pothole_final_results/` next to the data.

Requirements: pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, requests.

## Main results
- Season is the strongest pattern: summer requests waited about six times longer than winter ones (median 32.0 vs 4.9 days).
- Weekly request volume does not explain delays (Spearman −0.21, sign changes between years).
- Tree models with a log target predict 2026 closure time about 12% better than the median (about 21 vs 24 days MAE), but our pre-declared validation rule selected Ridge, which was 4.7% worse than the median on 2026.
- Weather, Census and workload features did not reliably improve 2026 predictions.

## Team contributions
| Member | ML / statistical technique | Visualizations |
|---|---|---|
| Ammar | Ridge regression with Census ACS features; ZIP-match sensitivity check | Reports by area; closure time by area; status and duration diagnostics |
| Michael | Histogram gradient boosting (log target vs absolute-error loss) with weather features | Closure time by season; street vs alley; model comparison |
| Angelo | XGBoost with operational-history features; validation-based selection; permutation importance; weekly Spearman correlation | Monthly reporting; volume vs closure time; citywide backlog; feature importance |
