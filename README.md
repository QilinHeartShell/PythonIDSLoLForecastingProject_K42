# PythonIDSLoLForecastingProject_K42

# League of Legends Player Churn Forecasting System

This repository hosts the end-to-end data science pipeline and forecasting models to predict daily 30-day-inactivity player churn on the League of Legends (LoL) Korea Server. It features data translation, extensive diagnostic checks (such as detecting sampling-order biases), time-series stationarity validation, and a comparison of classic and machine-learning models (ARIMA, Prophet, and XGBoost).

---

## 📂 Project Folder Structure

```text
├── README.md                                # This documentation file
├── LOL RAW DATA.xlsx                        # Raw player dataset (Excel format)
├── test_predictions.csv                     # Model forecast outputs on the test set
├── model_comparison.csv                     # Evaluation metrics (MAE, RMSE, MAPE) for all models
├── table_5_2_correlations.csv               # Pearson correlations with lag features
├── cv_mae_train_only.csv                    # Cross-validation MAE scores during tuning
├── plots/
│   ├── churn_eda_plot.png                   # Overall historic daily churn trend
│   ├── acf_pacf.png                         # Autocorrelation and Partial Autocorrelation plots
│   ├── arima_forecast_plot.png              # Baseline ARIMA model predictions
│   └── model_comparison_plot.png            # Visual performance of all models against actuals
└── lol_churn_forecasting.ipynb              # Main Google Colab / Jupyter Notebook
```

---

## 📋 Data Requirements

The primary input dataset must be an Excel spreadsheet named `LOL RAW DATA.xlsx` containing individual player profiles. 

### Required Columns:
* `CASE`: Unique row identifier.
* `OBS DATE`: Date when player attributes were observed.
* `LASTLOGIN`: Player's last recorded login datetime.
* `TIER`: Matchmaking rank tier (e.g., Challenger, Master, Diamond, Platinum, Gold).
* `T_POSITION`: In-game preferred lane role (originally containing Korean characters such as `탑`, `정글`, `미드`, `서폿`, `원딜`).
* `LEVEL` / `TOTALMATCH` / `LOSINGSTREAK`: Continuous gaming engagement features.

---

## ⚙️ Setup & Installation

1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd lol-churn-forecasting
   ```

2. **Set Up Python Environment**:
   It is highly recommended to use a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\\Scripts\\activate`
   ```

3. **Install Dependencies**:
   Install all required time-series, visualization, and modeling libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost prophet openpyxl statsmodels
   ```

---

## 🚀 Execution Steps

### Running in Google Colab
1. Open **Google Colab** and upload the `lol_churn_forecasting.ipynb` notebook.
2. Click on **Runtime → Restart session and run all** (or press `Ctrl + F9`).
3. When prompted, upload the `LOL RAW DATA.xlsx` file via the upload widget.
4. The pipeline will automatically execute from top to bottom, perform all checks, and generate all output plots and CSVs.

### Key Pipeline Phases:
1. **Ingestion & Translation**: Dynamically maps Korean positioning strings to English alternatives and enforces datetime formats.
2. **Target Generation**: Defines binary churn as `Days_Since_Last_Login > 30`.
3. **Diagnostic Checks**: Validates data quality and exposes systemic **Sampling-Order Bias** (identifying rank shifts across scraping dates).
4. **Baseline Modeling**: Fits an ARIMA(1,1,1) model as a forecasting baseline.
5. **Machine Learning & Tuning**: Trains and evaluates optimized Meta Prophet and XGBoost regressors on a 10-day testing subset.
6. **Export**: Saves performance tables and line charts directly to your active directory.
