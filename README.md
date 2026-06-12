# Bangalore House Price Prediction 🏠

My first machine learning project — a house price predictor for Bangalore properties, complete with a mini website to actually use it. Built this while learning data science through Dhaval Patel's course on Codebasics.

---

## What it does

You put in a location, square footage, number of bedrooms and bathrooms, and it spits out an estimated price. The model was trained on real Bangalore housing data, so the predictions are based on actual market patterns.

The project is split into three parts — the model, a backend server that serves predictions, and a simple frontend to interact with it.

---

## Project structure

```
model/     → Jupyter notebook, data cleaning, model training, saved model
server/    → Python Flask server that loads the model and handles prediction requests
client/    → HTML/CSS/JS frontend where you enter details and get a price
```

---

## Tech used

- **Python** — data processing and model
- **Jupyter Notebook** — EDA, cleaning, training
- **scikit-learn** — building and evaluating the regression model
- **Flask** — backend API server
- **HTML / CSS / JS** — frontend UI
- **NumPy / Pandas** — data handling

---

## Running it locally

**1. Start the server**

```bash
cd server
pip install -r requirements.txt
python server.py
```

**2. Open the frontend**

Just open `client/app.html` in your browser. Make sure the server is running first or the predictions won't work.

---

## What I learned building this

- How to clean messy real-world data (missing values, outliers, inconsistent location names)
- Feature engineering — converting categorical locations into usable features
- Training and evaluating a regression model with cross-validation
- How to save a model with pickle and serve it via a REST API
- Connecting a frontend to a Python backend

---

## Credits

Built following the [Codebasics Data Science Project](https://www.youtube.com/c/codebasics) tutorial by Dhaval Patel. The dataset is from Kaggle — Bangalore House Price Data.

---

## Note

This was a learning project. The predictions are based on historical data and shouldn't be used for actual real estate decisions.
