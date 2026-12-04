# Rain and Reef Water: Predicting Enterococcus at West Maui Beaches
ICS 173 Final Project Proposal: Ashley Getz

## 1. Track
**C: Hawaiʻi Open Data** (approved)

## 2. Question
How well does one day of rain before collection predict enterococcus colony-forming units per 100 mL at West Maui beaches?

## 3. Stakeholder and decision
Dive operators on West Maui would use this prediction to determine when not to schedule dives. Because lab results take about 24 hours, operators could check the prediction the morning after it rains instead of waiting for the test.

## 4. Data sources
| Source | URL | What I will use | How I get it |
|---|---|---|---|
| Hawaiʻi Department of Health, Clean Water Branch Beach Water Quality Data (via PacIOOS ERDDAP) | https://pae-paha.pacioos.hawaii.edu/erddap/tabledap/cwb_water_quality.html | Sample date, beach name, latitude/longitude, enterococcus (CFU/100 mL), 2010–present, West Maui sites (1,000+ samples) | Pulled by code (ERDDAP CSV URL in notebook 01) |
| Open-Meteo Historical Weather API | https://open-meteo.com/en/docs/historical-weather-api | Daily rainfall (`precipitation_sum`, mm) at West Maui beach coordinates | **Pulled by code** (API request in Python) |

## 5. Plan
- **Target:** enterococcus (CFU/100 mL) for each water sample.
- **Features:** rainfall on the day before collection, month (seasonality), and beach (one-hot encoded so each beach can differ).
- **Split:** time-ordered: train on earlier years, test on the most recent years (no random shuffling).
- **Baseline:** predict each beach's average enterococcus level from the training years.
- **Model 1:** Linear regression.
- **Model 2:** Regression tree / random forest (zyBook Ch. 11), which can capture non-linear effects such as heavy rain causing sudden spikes.
- **Metric:** RMSLE as the main metric, because bacteria counts are highly skewed (most samples are low, a few after storms are very high), plus MAE for an easy-to-read error in CFU/100 mL. I will also report results for individual dive sites (Kahekili, Olowalu).
- Taking the suggestion, I will compare 1-, 2- and 3-day rain totals and try the yes/no version (> 130)
