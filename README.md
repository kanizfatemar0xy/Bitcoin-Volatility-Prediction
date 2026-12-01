# Bitcoin Volatility Prediction

### Using News & Social Media Sentiment with Explainable AI (SHAP) and Retrieval-Augmented Generation (RAG)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10--3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.7-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-XAI-00C853?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-Narratives-7B1FA2?style=for-the-badge)

**Masters Research Project (COM748)**
*Kaniz Fatema Roxy (B01036656) · Supervisor: Dr Nasir Iqbal*

**[Quick Start](#quick-start-run-the-dashboard) · [Full Pipeline](#re-run-the-full-pipeline-optional) · [Results](#results) · [Project Structure](#project-structure) · [Troubleshooting](#troubleshooting)**

</div>

---

## What this project does

Bitcoin volatility models usually show *when* volatility is high but not *why*. This project combines price data with news and tweet sentiment and adds two layers of explanation:

| Part | What it does |
|------|--------------|
| **3 experiments** | Price + News, Price + Tweets, and Price + Tweets + News |
| **6 ML models** | Random Forest, XGBoost, Gradient Boosting, SVR, LSTM and a Neural Network (18 trained models in total) |
| **SHAP** | Shows which features drive each model's estimates |
| **RAG** | Finds the highest-volatility days and writes a short narrative for each, using the news and tweets around that date |
| **Flask dashboard** | Pick a date, experiment and model to see the model's volatility estimate, its accuracy, a SHAP chart and the nearest RAG narrative |

**Target variable:** `Volatility_7d`, the 7-day rolling standard deviation of daily returns (%), for the same day as the input row.

---

## Quick start: run the dashboard

The trained models, datasets, SHAP plots and RAG outputs are **already in this repository**, so you can open the dashboard straight away without training anything.

These steps are for **Windows PowerShell**. On macOS/Linux, use `python3` and `source venv/bin/activate` instead.

### 1. Requirements

- **Python 3.10, 3.11 or 3.12** (3.11 recommended). Download it from [python.org](https://www.python.org/downloads/) and tick **"Add python.exe to PATH"** while installing.
- **Git** ([git-scm.com](https://git-scm.com/download/win))
- An internet connection is needed for installing packages and for the dashboard's **Live mode**.

### 2. Download the project

```powershell
git clone https://github.com/kanizfatemar0xy/Bitcoin-Volatility-Prediction.git
cd Bitcoin-Volatility-Prediction
```

### 3. Create a virtual environment and install packages

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Once it's active, `(venv)` appears at the start of the prompt. Installing TensorFlow can take a few minutes.

> If PowerShell says *"running scripts is disabled on this system"*, run this once and then try `Activate.ps1` again:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```

### 4. Start the dashboard

Run it **from the project folder** (the app uses relative paths such as `data/` and `models/`):

```powershell
python app.py
```

Then open **http://127.0.0.1:5000** in a browser. Press `Ctrl + C` in PowerShell to stop it.

Next time, you only need:

```powershell
cd Bitcoin-Volatility-Prediction
.\venv\Scripts\Activate.ps1
python app.py
```

### Using the dashboard

| Option | What it does |
|--------|--------------|
| **Experiment** | Exp 1 (Price + News), Exp 2 (Price + Tweets) or Exp 3 (all three) |
| **Model** | Any of the 6 trained models |
| **Date (historical)** | Uses that day's row from the dataset. If the date isn't in the dataset, the nearest available date is used and the page says so. |
| **Date (today / yesterday = Live mode)** | Downloads the last 30 days of BTC-USD prices from Yahoo Finance and today's headlines from Google News and CoinDesk RSS, then scores them with TextBlob. Features that can't be computed live are filled with averages from the training data, so Live results are rough. |
| **Results page** | The model's volatility estimate, R² / RMSE / MAE for that model, the SHAP chart and the nearest RAG event narrative |

---

## Re-run the full pipeline (optional)

You only need this to rebuild the datasets, retrain the models or regenerate the plots. **Each script overwrites the matching outputs in this repo.** LSTM and Neural Network training isn't fully deterministic, so retrained numbers can differ slightly from the tables below.

With the virtual environment active, run the scripts from the project folder, in this order:

```powershell
python scripts/create_master_datasets.py    # Step 1: build the 3 experiment datasets  (~2 min)
python scripts/generate_all_plots.py        # Step 2: EDA plots -> plots/               (~1 min)
python scripts/train_all_experiments.py     # Step 3: train 18 models -> models/        (~30-45 min)
python scripts/shap_analysis.py             # Step 4: SHAP charts -> shap/              (~20-30 min)
python scripts/rag_pipeline.py              # Step 5: RAG narratives -> rag/            (~2 min)
python scripts/evaluate_all_experiments.py  # Step 6: R² / RMSE / MAE -> results/       (~5-10 min)
python app.py                               # Step 7: launch the dashboard
```

> `scripts/generate_prediction_plots.py` is **not** part of the pipeline. It's a plotting template that currently uses placeholder (random) data, so its images in `plots/predictions/` are not real model results. The real actual-vs-predicted charts are made by Step 6 in `results/plots/actual_vs_predicted/`.

### About the data

The `data/` folder already contains the **cleaned, daily-aggregated** input files that Step 1 needs:

| File | Contents | Rows | Date range |
|------|----------|------|-----------|
| `1_price_data.csv` | Daily OHLCV, `Daily_Return`, `Volatility_7d`, `Volatility_30d` | 1,512 | Jan 2021 – Feb 2025 |
| `2_tweets_data.csv` | Daily tweet count and TextBlob sentiment (average, positive / negative / neutral counts) | 887 | Nov 2021 – Sep 2024 |
| `3_news_data.csv` | Daily news count and TextBlob sentiment | 785 | Jan 2021 – Feb 2023 |

These were prepared from the following public Kaggle datasets. You don't need to download them to run the project.

| Source | Kaggle dataset |
|--------|----------------|
| Price | [Bitcoin Historical Data 2014–2025 (Yahoo Finance)](https://www.kaggle.com/datasets/eldintarofarrandi/bitcoin-historical-data-2014-2025-yahoo-finance) |
| Tweets | [Bitcoin Tweets](https://www.kaggle.com/datasets/sujaykapadnis/bitcoin-tweets) |
| News | [Bitcoin News Dataset](https://www.kaggle.com/datasets/ashirwadsangwan/bitcoinnews-dataset) |

Step 1 merges these files by date (2021 onwards) and adds lag features (1, 2, 3 and 7 days), rolling features (MA7, MA30, Return_Std7) and price range:

| | **Exp 1** | **Exp 2** | **Exp 3** |
|---|-----------|-----------|-----------|
| **Output file** | `master_price_news.csv` | `master_price_tweets.csv` | `master_dataset.csv` |
| **Data** | Price + News | Price + Tweets | Price + Tweets + News |
| **Rows** | 755 | 858 | 429 |
| **Train / Test** | 604 / 151 | 686 / 172 | 343 / 86 |
| **Date range** | Jan 2021 – Feb 2023 | Dec 2021 – Sep 2024 | Dec 2021 – Feb 2023 |

All experiments use an **80/20 chronological split** (the test set is the most recent 20% of days). Features are scaled with `StandardScaler` fitted on the training set only.

---

## Models

| Model | Type | Settings |
|-------|------|----------|
| Random Forest | Tree ensemble | 200 estimators |
| XGBoost | Gradient boosting | lr = 0.05, depth = 6 |
| Gradient Boosting | Tree ensemble | lr = 0.05, depth = 4 |
| SVR | Kernel method | RBF kernel, C = 10 |
| LSTM | Deep learning | 64 → 32 units, 10 timesteps |
| Neural Network | Deep learning | 128 → 64 → 32 units |

---

## Results

Test-set results from `results/exp*_results.csv` (volatility in %):

### Experiment 1: Price + News

| Model | R² | RMSE | MAE |
|-------|-----|------|-----|
| Random Forest | 0.9942 | 0.1152 | 0.0520 |
| XGBoost | 0.9973 | 0.0790 | 0.0392 |
| **Gradient Boosting** | **0.9987** | **0.0537** | **0.0247** |
| SVR | 0.8558 | 0.5753 | 0.3984 |
| LSTM | −0.1584 | 1.6799 | 1.4597 |
| Neural Network | 0.9685 | 0.2688 | 0.2083 |

### Experiment 2: Price + Tweets

| Model | R² | RMSE | MAE |
|-------|-----|------|-----|
| **Random Forest** | **0.8898** | **0.4059** | **0.2143** |
| XGBoost | 0.8704 | 0.4403 | 0.2589 |
| Gradient Boosting | 0.8720 | 0.4374 | 0.2549 |
| SVR | 0.2656 | 1.0480 | 0.8156 |
| LSTM | −0.1930 | 1.3320 | 0.9488 |
| Neural Network | 0.8271 | 0.5085 | 0.3832 |

### Experiment 3: Price + Tweets + News

| Model | R² | RMSE | MAE |
|-------|-----|------|-----|
| Random Forest | 0.9855 | 0.1182 | 0.0662 |
| XGBoost | 0.9841 | 0.1241 | 0.0696 |
| **Gradient Boosting** | **0.9918** | **0.0891** | **0.0536** |
| SVR | 0.8702 | 0.3541 | 0.2743 |
| LSTM | 0.3100 | 0.8585 | 0.7243 |
| Neural Network | 0.6969 | 0.5412 | 0.4525 |

**Summary:** tree-based models (Gradient Boosting, XGBoost, Random Forest) give the lowest error in all three experiments. LSTM performs poorly, which is expected with only a few hundred training rows. SVR struggles most on the noisy tweet-sentiment data (Exp 2).

### Notes and limitations

- The target is the **same-day** 7-day volatility. This is not a next-day forecast.
- `Return_Std7` (a feature) is calculated the same way as the target `Volatility_7d`, and `Volatility_30d` and same-day `Daily_Return` are also features. This overlap is a large part of why the tree models reach R² above 0.99. Removing these features, or shifting the target one day ahead, would give a stricter test of how much sentiment adds.
- The datasets are small (429–858 rows), so the deep-learning results should be read with caution.

---

## Explainable AI (SHAP)

SHAP values are computed for all 6 models in all 3 experiments:

| Model | Explainer |
|-------|-----------|
| Random Forest, XGBoost, Gradient Boosting | `TreeExplainer` |
| SVR, Neural Network | `KernelExplainer` |
| LSTM | `KernelExplainer` (flattened sequences, averaged over timesteps) |

Outputs (bar charts, beeswarm plots, a comparison chart and `shap_feature_importance.csv`) are in `shap/exp1`, `shap/exp2` and `shap/exp3`.

**Top features by average mean |SHAP| across the 6 models** (from `shap/exp*/shap_feature_importance.csv`):

| Rank | Exp 1 (Price + News) | Exp 2 (Price + Tweets) | Exp 3 (All) |
|------|----------------------|------------------------|-------------|
| 1 | Return_Std7 (0.867) | Return_Std7 (0.419) | Return_Std7 (0.516) |
| 2 | Volatility_30d | Close_Lag3 | Volatility_30d |
| 3 | News_Neutral_Count_Lag1 | MA30 | Tweet_Avg_Sentiment_Lag7 |
| 4 | News_Neutral_Count | Close | Tweet_Positive_Count_Lag7 |
| 5 | News_Neutral_Count_Lag7 | Price_Range | Tweet_Avg_Sentiment_Lag1 |

`Return_Std7` (recent volatility) dominates every experiment, with a much larger SHAP value than any other feature. Sentiment features come next in Exp 1 and Exp 3. In Exp 2, the first tweet feature (Tweet_Count_Lag7) ranks 12th.

---

## RAG: volatility event narratives

`scripts/rag_pipeline.py` explains the **top 10 highest-volatility days** in each experiment:

1. **Detect** days where `Volatility_7d` > mean + 1.5 × std
2. **Retrieve** news and tweet sentiment from ±3 days around the event, ranked by TF-IDF similarity
3. **Generate** a structured narrative from a template that links price, sentiment and a market-context note. The note comes from a hand-written list of major crypto events by month, kept in the script.
4. **Save** the results as `.txt`, `.json` and `.csv`, plus two plots, in `rag/exp1`, `rag/exp2` and `rag/exp3`

Events in the top 10:

| Event | Dates | Found in |
|-------|-------|----------|
| China crypto mining ban | 23–26 May 2021 | Exp 1 |
| Russia–Ukraine war | 4–6 Mar 2022 | Exp 2, Exp 3 |
| Celsius Network froze withdrawals | 19 Jun 2022 | Exp 1, 2, 3 |
| FTX collapse | 10–15 Nov 2022 | Exp 1, 2, 3 |

---

## Project structure

```
Bitcoin-Volatility-Prediction/
├── app.py                          # Flask dashboard (run from this folder)
├── requirements.txt                # Python packages (model library versions pinned)
├── README.md
│
├── data/
│   ├── 1_price_data.csv            # Daily price + returns + volatility
│   ├── 2_tweets_data.csv           # Daily tweet sentiment
│   ├── 3_news_data.csv             # Daily news sentiment
│   ├── master_price_news.csv       # Exp 1 dataset (made by Step 1)
│   ├── master_price_tweets.csv     # Exp 2 dataset
│   └── master_dataset.csv          # Exp 3 dataset
│
├── models/
│   ├── all_experiments_results.csv
│   └── exp1/ exp2/ exp3/           # each folder contains:
│       ├── random_forest_model.pkl, xgboost_model.pkl,
│       │   gradient_boosting_model.pkl, svr_model.pkl
│       ├── lstm_model.keras, nn_model.keras
│       ├── scaler.pkl, y_scaler.pkl
│       └── results.csv
│
├── plots/
│   ├── individual/                 # price, tweet and news line plots
│   ├── similarity/                 # normalised comparison plots
│   ├── experiments/                # exp1_price_news/, exp2_price_tweets/, exp3_all/
│   └── predictions/                # placeholder images (see note above)
│
├── shap/exp1/ exp2/ exp3/          # SHAP bar, beeswarm, comparison + CSV
├── rag/exp1/ exp2/ exp3/           # narratives (.txt/.json), summary CSV, plots
│
├── results/
│   ├── exp1_results.csv, exp2_results.csv, exp3_results.csv
│   ├── all_experiments_comparison.csv
│   └── plots/                      # metric comparisons + actual_vs_predicted/ (18 charts)
│
├── scripts/
│   ├── create_master_datasets.py   # Step 1
│   ├── generate_all_plots.py       # Step 2
│   ├── train_all_experiments.py    # Step 3
│   ├── shap_analysis.py            # Step 4
│   ├── rag_pipeline.py             # Step 5
│   ├── evaluate_all_experiments.py # Step 6
│   └── generate_prediction_plots.py# template only (placeholder data)
│
└── templates/
    ├── index.html                  # dashboard home
    └── results.html                # results page
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `python` is not recognised | Reinstall Python with **"Add python.exe to PATH"** ticked, or use `py` instead of `python`. |
| `Activate.ps1 cannot be loaded because running scripts is disabled` | Run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` once. |
| `pip install` fails on TensorFlow | Check `python --version`. TensorFlow 2.20 needs Python 3.9–3.13 (64-bit), and 3.11 is the safest choice. |
| `FileNotFoundError: data/...` or "Scaler not found" | Start the app from the project folder: `cd Bitcoin-Volatility-Prediction` and then `python app.py`. |
| Warnings like `InconsistentVersionWarning` when loading models | Install the pinned versions: `pip install -r requirements.txt`. The models were saved with scikit-learn 1.7.2 and Keras 3.12. |
| Live mode shows "Could not fetch live news" | Live mode needs internet access. Historical dates work offline. |
| Port 5000 already in use | Close the other program, or change the last line of `app.py` to `app.run(debug=True, port=5001)`. |

> The dashboard runs in Flask debug mode and is meant for local use on your own computer only. Don't deploy it publicly as it is.

---

## References

| # | Citation |
|---|---------|
| [1] | P. Giudici, *"Explainable AI methods for financial time series,"* Physica A, vol. 641, 2024 |
| [2] | T. L. Huynh, *"Investor sentiment and cryptocurrency market dynamics,"* IEEE Access, vol. 10, 2022 |
| [3] | A. Kumar et al., *"Social media sentiment and financial market volatility,"* IEEE Access, vol. 11, 2023 |
| [4] | S. Nasekin & W. Chen, *"Cryptocurrency volatility forecasting using ML,"* IEEE TNNLS, vol. 32, 2021 |
| [5] | S. Corbet et al., *"Cryptocurrencies as a financial asset,"* IRFA, vol. 62, 2019 |
| [6] | Y. Peng et al., *"Deep learning for cryptocurrency price prediction,"* Expert Systems, vol. 141, 2020 |
| [7] | S. M. Lundberg & S.-I. Lee, *"A unified approach to interpreting model predictions,"* NeurIPS, 2017 |
| [8] | P. Lewis et al., *"Retrieval-augmented generation for NLP tasks,"* NeurIPS, 2020 |
| [9] | O. Izacard & E. Grave, *"Leveraging passage retrieval with generative models,"* arXiv:2007.01282, 2020 |
| [10] | A. Kraaijeveld & J. De Smedt, *"Predictive power of Twitter for cryptocurrency prices,"* JIMF, 2020 |

---

<div align="center">

**COM748 Masters Research Project**
*Kaniz Fatema Roxy · B01036656 · Supervisor: Dr Nasir Iqbal*

</div>
