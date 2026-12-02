# NOAA-Tides

A Streamlit dashboard and native Android app for viewing a week of NOAA tide predictions in a polished, high-contrast interface inspired by modern tide tools.

## Run Web App Locally

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

## Android App

A native Android app built with **Kotlin** and **Jetpack Compose** lives in its own repo: [cs669/NOAA-Tides-Android](https://github.com/cs669/NOAA-Tides-Android).

## Features

- Fetches NOAA CO-OPS tide predictions for a station id
- Searches the full NOAA tide station catalog by city, name, state, or station id
- Saves recently selected stations for quick reuse
- Groups forecasts into a seven day view
- Interactive weekly tide curve chart with touch inspection
- Summary cards for current tide height, water temperature, station info, and update time
- Water temperature from the station's NOAA sensor when it has one, or from a satellite sea surface model when it doesn't
- Worldwide coastal towns too. Search any place name and pick a 🌍 result to get modeled tides, highs and lows, and water temperature from [Open-Meteo](https://open-meteo.com/). These are model numbers against mean sea level, so they're good for planning a beach day but not for navigation. Open-Meteo is free for non-commercial use with no API key
