# Household Power Consumption Time Series Forecasting

## Project Overview
This project analyzes and forecasts household electricity consumption using time series data. The goal is to build predictive models to estimate future power usage, leveraging both classical statistical methods and deep learning approaches.

## Dataset
The dataset (`household_power_consumption.txt`) contains over 2 million rows and 9 columns, with minute-level measurements of household electricity usage. Key columns include:

| Column Name               | Description                                                                                   |
|--------------------------|----------------------------------------------------------------------------------------------|
| Date                     | Calendar date (dd/mm/yyyy)                                                                    |
| Time                     | Time of day (hh:mm:ss)                                                                        |
| Global_active_power      | Total active power consumed (kilowatts, kW)                                                   |
| Global_reactive_power    | Reactive power used (kilowatts, kW)                                                           |
| Voltage                  | Electrical potential difference supplied (volts, V)                                           |
| Global_intensity         | Electrical current drawn (amperes, A)                                                         |
| Sub_metering_1           | Energy consumption in the kitchen (watt-hours, Wh)                                            |
| Sub_metering_2           | Energy used in the laundry room (watt-hours, Wh)                                              |
| Sub_metering_3           | Energy used by water heater and air conditioner (watt-hours, Wh)                              |

## Data Preprocessing
- Converted date and time columns to a single datetime index.
- Converted object-type columns to numeric types.
- Handled missing values (less than 5%) by dropping them.
- Resampled data to weekly and hourly frequencies for analysis and modeling.

## Exploratory Data Analysis
- Visualized electricity consumption trends and seasonality.
- Decomposed the time series to observe trend, seasonality, and residuals.
- Performed Fourier analysis to confirm yearly seasonality.
- Conducted stationarity tests (ADF) and autocorrelation analysis (ACF, PACF).

## Modeling Approaches
### Classical Models
- **ARIMA**: Built and tuned ARIMA models for baseline forecasting.
- **SARIMA**: Incorporated seasonality for improved accuracy. SARIMA outperformed ARIMA based on MAPE.

### Deep Learning Models
- **RNN**: Implemented a simple recurrent neural network.
- **LSTM**: Used Long Short-Term Memory networks for sequence modeling.
- **BiLSTM**: Applied bidirectional LSTM for enhanced learning.
- Data was scaled and sequences were created for model input.

## Results
- SARIMA model provided better accuracy than ARIMA for weekly forecasts.
- Among deep learning models, LSTM outperformed RNN and BiLSTM for hourly forecasts.
- Model performance was evaluated using MAPE (Mean Absolute Percentage Error).

## Visualizations
- Plots of actual vs predicted electricity consumption for all models.
- Comparison bar charts for MAPE scores.
- Residual analysis for deep learning models.

## How to Run
1. Open `ElectricPowerConsumption.ipynb` in Jupyter Notebook or VS Code.
2. Ensure required Python packages are installed: `numpy`, `pandas`, `matplotlib`, `seaborn`, `statsmodels`, `scikit-learn`, `tensorflow`, `plotly`, `missingno`.
3. Run the notebook cells sequentially to reproduce the analysis and results.

## File Structure
- `ElectricPowerConsumption.ipynb`: Main analysis and modeling notebook.
- `household_power_consumption.txt`: Raw dataset (not synced if >50MB).
- `README.md`: Project documentation.

## Author
Created by [Shekhar Suman].

## License
This project is for educational purposes.
