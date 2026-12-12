# ⚡ Industrial Energy Waste Detection System

An AI-powered web application that detects potential energy waste in industrial facilities using **Isolation Forest** anomaly detection.
Built as the capstone project of the **Samsung Innovation Campus (SIC) – AI Course** (Oct – Dec 2025).

## Overview
Industrial facilities consume energy from many fuel types, and it is often hard to tell whether high consumption is normal or a sign of waste.
This system analyzes a facility's energy profile and flags abnormal consumption patterns in real time.

- **Dataset:** U.S. EPA Industrial Combustion Energy dataset (2014) — 20,117 facility records
- **Model:** Isolation Forest (unsupervised anomaly detection, scikit-learn)
- **Result:** recall above 75% in detecting wasteful facilities
- **Interface:** interactive Streamlit dashboard

## How it works
1. **Data cleaning & preprocessing** — dropped irrelevant columns, handled missing values, encoded the cogeneration flag (Y/N → 1/0), and one-hot encoded fuel types.
2. **Scaling** — features standardized with `StandardScaler`.
3. **Modeling** — Isolation Forest trained to separate normal from anomalous consumption.
4. **Smart defaults** — average thermal (MMBtu) and electricity (GWht) consumption per fuel type are pre-filled in the app, and can be edited to match the facility's real data.
5. **Prediction** — the user enters fuel type, industry sector (NAICS), reporting year, cogeneration status, and energy consumption; the app returns *Normal* or *Possible energy waste*.

## Repository contents
| File | Description |
|---|---|
| `app.py` | Streamlit web application |
| `DataAnalysis.ipynb` | Exploratory data analysis |
| `Isolation_Forest.ipynb` | Data preprocessing, model training and evaluation |
| `industrialcombenergy-2014.csv` | Original dataset |
| `clean_industrial_energy_encoded1.csv` | Cleaned and encoded dataset |
| `isolation_forest_model.pkl` | Trained Isolation Forest model |
| `scaler.pkl` | Fitted StandardScaler |
| `fuel_defaults.pkl` | Average consumption per fuel type (used as default inputs) |

## Run locally
```bash
pip install streamlit pandas numpy scikit-learn joblib
streamlit run app.py
```

## Tech stack
Python · Pandas · NumPy · Scikit-learn · Isolation Forest · Streamlit · Jupyter

## Team
Developed as a team project as part of the Samsung Innovation Campus AI Capstone Program.
**My role:** Data Engineering & Preprocessing Coordinator — data cleaning, missing-value handling, feature scaling and normalization.
