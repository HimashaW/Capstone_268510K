# Telecom Traffic Forecasting and Proactive Capacity Risk Detection System

 ## Project Overview
 
This project forecasts hourly Internet activity for individual grid cells using historical telecom traffic data, and flags potential high-demand periods through **scenario-based capacity-risk indicators**. It covers the full chain from raw data to an interactive dashboard: data preparation, exploratory analysis, forecasting models, evaluation, and a 1–7 day forecaster.
 
**Status:** modelling pipeline and dashboard complete; documentation under review.
 
## Key Findings
 
All numbers below are for **600 unseen cells** (cells never used for training, early stopping or model selection). WAPE = total absolute error / total traffic (lower is better); bias < 0 means under-prediction.
 
| Model | Normal weeks (validation WAPE %) | Surge (stress-test WAPE %) | Surge bias % | Training time (equal sample) |
|---|---|---|---|---|
| Last week (rule) | 14.0 | 38.2 | −28.0 | none |
| Yesterday (rule) | 17.0 | 22.1 | −9.6 | none |
| LightGBM (L1) | 13.9 | 23.8 | −15.2 | 13 s |
| XGBoost (L1) | 11.8 | 24.4 | −15.3 | 12 s |
| Random Forest | 12.0 | 23.3 | −12.1 | 674 s |
| Ridge | 13.3 | 23.7 | −14.7 | < 1 s |
| LSTM (L1) | 11.3 | 25.7 | −19.1 | 1,254 s |
| Blend (50 % LightGBM + 50 % Yesterday) | 14.5 | 21.4 | −12.4 | 13 s |
 
1. **In normal weeks, machine learning clearly beats the simple rules** (about 11–12 % vs 14–17 %). A paired bootstrap confirms these gaps are not chance.
2. **During the late-December surge, no trained model beats the simple "Yesterday" rule.** Every model under-predicts the surge. This is why the forecaster in notebook 08 adds momentum features, a recent-bias correction and a P90 forecast.
3. **Model choice.** The pre-set selection rule (lowest validation WAPE) picked the LSTM. The final model is XGBoost because its validation difference to the LSTM is small (about half a point), it trains in seconds instead of about 21 minutes, and it is easier to interpret. The stress test was not used to choose.
 
## Dataset
 
The project uses the **Trentino** subset of the Telecom Italia Big Data Challenge dataset, covering 1 November 2013 to 1 January 2014 (62 days) at 10-minute intervals, aggregated to hourly values in notebook 01.
 
Source: https://www.nature.com/articles/sdata201555
 
Problem statement of the dataset: https://www.scribd.com/document/451892578/problem-statement-of-this-dataset
 
### Initial Dataset Inspection
 
The initial inspection used a single-day Telecom Italia text file to assess the data structure before processing the complete dataset. The file is approximately 171 MB and contains 2,459,324 records across eight tab-separated columns without a header row. The records use 10-minute timestamps and include geographical identifiers, country codes, and telecom activity measurements.
 
Missing values were observed in several activity columns. An empty value means no activity was recorded, so it is counted as 0 when summed to hourly totals. The file naming (`-tn-`) indicated the Trentino subset, and the geographical scope was confirmed against the Trentino grid before processing.
 
### Telecommunications
 
The Telecommunication datasets provide data about the telecommunication activity in the city of Milan and in the Province of Trentino. Specifically, three different datasets are released, one for telecommunication activities and two for telecommunication interactions.
 
**Telecommunications activity.** This dataset serves as a measure of the level of interaction between the users and the mobile phone network.
 
- **Square id:** identification string of a given square of the Milan/Trentino grid.
- **Time Interval:** start interval time expressed in milliseconds. The end interval time can be obtained by adding 600,000 milliseconds (10 min) to this value.
- **SMS-in activity:** activity proportional to the amount of received SMSs inside a given Square id and during a given Time interval. The SMSs are sent from the nation identified by the Country code.
- **SMS-out activity:** activity proportional to the amount of sent SMSs inside a given Square id during a given Time interval. The SMSs are received in the nation identified by the Country code.
- **Call-in activity:** activity proportional to the amount of received calls inside the Square id during a given Time interval. The calls are issued from the nation identified by the Country code.
- **Call-out activity:** activity proportional to the amount of issued calls inside a given Square id during a given Time interval. The calls are received in the nation identified by the Country code.
- **Internet traffic activity:** number of CDRs generated inside a given Square id during a given Time interval. The Internet traffic is initiated from the nation identified by the Country code.
- **Country code:** the phone country code of the nation.
 
### Extra
 
In this dataset, CDR count is specifically used for the Internet activity column. The SMS and call activities are represented by separate columns.
 
| Column | What it measures |
|---|---|
| SMS-in | Received SMS activity |
| SMS-out | Sent SMS activity |
| Call-in | Received call activity |
| Call-out | Issued call activity |
| Internet activity | Number of Internet-related CDRs generated |
 
Internet activity is the main forecasting target. The other four activity columns were considered as possible additional features.
 
### Country Code Interpretation
 
The country code column identifies the country associated with telecom activity. A value of 0 represents an unknown country of origin or destination, while values such as 39 and 49 represent Italy and Germany, respectively.
 
During preprocessing, records with country code 0 are retained and not removed, so potentially useful telecom activity is not excluded from the analysis.
 
## Method Summary
 
- **Data preparation.** Raw 10-minute records are converted to local time and aggregated to hourly Internet activity per cell. Three days with large data outages (5, 19 and 30 December) are flagged and never used as ground truth.
- **Cells.** "Perfect" cells (no missing hour on normal days) are kept: 6,039 cells. About 10 % (600 cells) are held out as **unseen cells**, chosen stratified by activity level.
- **Time split.** Train 10 Nov – 14 Dec; validation 15 – 20 Dec; **stress test 21 Dec – 1 Jan** (the holiday surge).
- **No leakage.** Every input is known at least 24 hours before the hour being forecast. Gap days used as inputs are filled from earlier weeks only.
- **Features.** Lags (24 h, 168 h), the cell's recent level and its growth, hour, weekday, weekend, and a cell-type cluster. The target is traffic relative to the cell's recent level, converted back to traffic.
- **Models.** Last-week, Yesterday and level-adjusted rules; Ridge; Random Forest; LightGBM; XGBoost; LSTM; and a blend. In the fair comparison (notebook 05) every trained model uses the same rows, weights and L1 loss.
- **Evaluation.** WAPE and bias on unseen cells; a paired bootstrap (resampling whole cells and whole days) tests whether differences between models are real.
- **Forecaster.** Direct 1–7 day forecaster with P50 and P90 outputs and a recent-bias correction (notebook 08). A recursive forecaster was tried first and is kept as an ablation.
- **Capacity-risk indicators.** Capacity is an **assumption**: each cell's 99th-percentile traffic in the training weeks × 1.2. Forecasts are expressed as utilisation against that capacity and grouped into Low / Medium / High / Over capacity. The dataset contains no real capacity data.
 
## Pipeline and Repository Structure
 
Run the notebooks in order. The "Original name" column maps to the file and folder names that appear inside the notebooks and in Google Drive.
 
| # | Notebook | Purpose | Original name / Drive folder |
|---|---|---|---|
| 01 | `01_data_prep.ipynb` | Raw files to hourly traffic per cell; gap-day detection | Step 1 |
| 02 | `02_perfect_cells.ipynb` | Selects the 6,039 perfect cells (its modelling table is a prototype and is not used later) | Step 2 / `step3b_perfect_cells` |
| 03 | `03_eda.ipynb` | Weekly pattern, cell profiles, the late-December surge | Step 3 |
| 04 | `04_baselines_lightgbm.ipynb` | Baselines, first LightGBM, the 600 unseen cells | Step 4 file; called "Step 5" inside / `step5_models` |
| – | `archive/04b_model_comparison_superseded.ipynb` | First model comparison (unequal training setups); superseded by 05 | Step 5 file; "Step 6" inside / `step6_model_comparison` |
| 05 | `05_fair_model_comparison.ipynb` | Fair comparison with bootstrap intervals and the selection rule | Step 6B / `step6b_fair_comparison` |
| 06 | `06_final_model.ipynb` | Final XGBoost model and forecasts for 15 Dec – 1 Jan | Step 7 / `step7_final_model` |
| 07 | `07_prepare_app_data.ipynb` | Builds the data files the dashboard reads (coordinates, capacity levels) | "Step 8" app-data notebook |
| 08 | `08_direct_forecaster.ipynb` | Final 1–7 day direct forecaster with P90 and bias correction | Step 9 |
| – | `ablation/08a_recursive_forecast.ipynb` | Recursive 14-day forecast; fails on the surge and motivated 08 | "Step 8" recursive notebook |
| – | `app/app.py` | Interactive dashboard | [add run command here] |
 
```
.
├── README.md
├── requirements.txt
├── 01_data_prep.ipynb … 08_direct_forecaster.ipynb
├── archive/
├── ablation/
├── app/
└── results/            # step6b_summary.csv, step6b_bootstrap.csv
```
 
## Reproducibility
 
- Notebooks were run in Google Colab with data stored in Google Drive (paths such as `/content/drive/MyDrive/telecom_italia/...` are set in the first cell of each notebook).
- The random seed is 42 throughout. The LSTM was trained with a single seed and 5 epochs.
- Notebook 05 takes roughly 30–60 minutes on free Colab (a GPU speeds up the LSTM). Setting `LSTM_EPOCHS = 3` or `RUN_FULL_DATA = False` gives a quicker first run.
- The raw data and large model files are not included in this repository. Download the dataset from the source above.
- Install dependencies with `pip install -r requirements.txt`.
 
## Limitations
 
- **The stress test was seen during design.** The late-December surge was examined in the exploratory analysis, and the forecaster in notebook 08 was tuned after observing the recursive forecaster fail on it. The surge results for notebook 08 are therefore development results, not a clean final test.
- **The stress window is a single holiday period.** The training period has about five weeks and contains no Christmas, so the surge tests out-of-distribution behaviour. Confidence intervals by day rest on only 5 validation days and 11 stress days.
- **Models under-predict the surge**, and no trained model beats "Yesterday" during it.
- **Final model differs from the rule's pick.** The pre-set rule selected the LSTM; XGBoost was chosen for speed and interpretability (see Key Findings).
- **Capacity is assumed**, and the capacity-risk levels have not been validated against real network data.
- **Forecasts beyond 1 January 2014 cannot be checked**, because the dataset ends there. Public holidays such as Epiphany are not modelled.
- **Scope.** Results cover cells with complete hourly data ("perfect" cells), which favours consistently active cells over very quiet ones. Unseen cells are cells not used for training; they still use their own recent history as input.
- **Inputs near data gaps are approximate.** The day after each gap day (and the same weekday one week later) uses filled values for some lag features.
- **No statistical baseline.** ETS/MSTL per cell was not run.
 
