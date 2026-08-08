# SpaceX Falcon 9 Landing Prediction

**IBM Data Science Professional Certificate — Capstone Project**

A machine learning pipeline that predicts whether a SpaceX Falcon 9 first-stage booster will land successfully, and uses that prediction to estimate launch cost implications — since a reusable, successfully-landed booster costs SpaceX significantly less than one that's lost. Full methodology and findings are written up in the accompanying report, *Data Science Capstone Project Report - LIUHENGYU.pdf*.

## Project Pipeline

The analysis follows the standard data science lifecycle, implemented across a series of Jupyter notebooks:

1. **Data collection** — pull historical launch data from the SpaceX REST API.
2. **Web scraping** — supplement the API with launch details not covered by it (scraped from Wikipedia launch records).
3. **Data wrangling** — clean and structure the combined launch dataset.
4. **EDA with SQL** — explore the data using SQLite queries.
5. **EDA with visualization** — chart relationships between launch features and landing outcome.
6. **Launch site analysis** — use interactive maps (Folium) to analyze geographic characteristics of launch sites.
7. **Interactive dashboard** — `spacex-dash-app.py`, a Plotly Dash app for exploring launch outcomes interactively.
8. **Machine learning prediction** — train and compare SVM, Decision Tree, and k-NN classifiers to select the best-performing landing prediction model.

## Running the Dashboard

```bash
pip install dash pandas plotly
python spacex-dash-app.py
