# What drives Belgian electricity demand?

Project Advanced Mathematics. Author: Ilias.

**Website:** https://mins51.github.io/advanced-math-project/

## Question
How do temperature and the time of day affect electricity demand in Belgium, and can a simple model predict it?

**Why:** electricity is hard to store, so the grid must match production to demand at every moment. Knowing when demand is high and how much the weather changes it helps to plan power plants, imports and storage.

## Data sources
- **Electricity demand:** Elia open data, dataset `ods001` ("Measured and forecasted total load", Belgium, 15-minute values), 2023 to 2024. https://opendata.elia.be
- **Temperature:** Open-Meteo historical weather archive, hourly air temperature at 2 m in Brussels (50.85 N, 4.35 E), 2023 to 2024. https://open-meteo.com

**Cleaning (in `analysis.ipynb`, with pandas):** times converted to Brussels local time, the four 15-minute demand values of each hour averaged to one hourly value, then merged with the temperature of the same hour. Result: `belgium_demand_temperature.csv`, 17,542 hourly rows, no missing values.

## Analyses
1. **Daily demand pattern:** average demand for each hour of the day, weekdays vs weekends, plus the Pearson correlation between demand and temperature (Figure 1).
2. **Prediction model:** linear regression (least squares) with hour-of-day dummy variables, a weekend dummy and temperature:
   `demand ≈ a_hour + b · weekend + c · temperature`.
   Trained on 2023, tested on 2024 (a year the model never saw). Scored with RMSE and R² (Figure 2).

## Main findings
- Demand is lowest at night (about 7,600 MW at 3 h) and highest on weekday mornings (about 10,500 MW at 11 h), with a second peak around 18 h.
- Weekends are about 1,000 to 1,500 MW lower during the day.
- Correlation between demand and temperature: r = -0.282 (weak and negative, because the daily rhythm dominates).
- The model predicts 2024 with **RMSE = 625 MW** (about 7% of average demand) and **R² = 0.778**.
- Temperature effect: **-98.4 MW per °C** (at the same hour and day type).
- Limitations: no holidays (the model misses the New Year and Christmas dips), linear temperature effect, no solar or wind data, one weather station, only two years.

## Repository structure
| File | Content |
|---|---|
| `index.html` | The project website (source of the GitHub Pages site) |
| `analysis.ipynb` | Python notebook (Google Colab): data cleaning, both analyses, code that makes the figures |
| `ods001.csv` | Raw Elia demand data |
| `temperature.csv` | Raw Open-Meteo temperature data |
| `belgium_demand_temperature.csv` | Cleaned hourly dataset (time, demand_MW, temperature) |
| `figure1_hourly_profile.pdf` / `.png` | Figure 1: demand by hour, weekday vs weekend |
| `figure2_prediction.pdf` / `.png` | Figure 2: real vs predicted daily demand in 2024 |
| `README.md` | This file |

## How to reproduce
1. Open `analysis.ipynb` in Google Colab (or Jupyter).
2. Put `ods001.csv` and `temperature.csv` in the same folder as the notebook.
3. Run all cells from top to bottom. This recreates the clean dataset, both analyses and both figures (PDF and PNG).

Packages: pandas, numpy, matplotlib, scikit-learn.
