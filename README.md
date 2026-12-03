# BlocoRocha

Financial Modeling (2270), Nova School of Business and Economics – Group R

BlocoRocha is a fictional asset manager. We design two rules-based global equity funds for a euro-based retail investor, backtest them in Python and present them in an investor prospectus and a website.

- **Website (Streamlit):** https://bloco-rocha-rvpcytzk7lvs5rokcgcafr.streamlit.app/
- **Notebook submitted with the prospectus:** [`notebooks/A07_momentum_growth_filter.ipynb`](notebooks/A07_momentum_growth_filter.ipynb). Notebooks A01–A06 are earlier versions, kept for the record.

## Target client

An **EU-based retail investor** aged 30 to 45, with stable employment, a middle to upper-middle income and an emergency fund held outside their investment portfolio. The client already holds €10,000 in low- to moderate-risk ETFs and allocates 25–30% of this portfolio (€2,500–€3,000) to a higher-risk strategy; the ETFs remain the stable core.

- **Objective:** long-term wealth accumulation, with a higher long-term return than the current ETF portfolio.
- **Horizon:** 20 years, single initial investment (optional annual top-ups are not modelled).
- **Attitude to risk:** willing to take more risk than in the current portfolio. Targets: Summary Risk Indicator class 4 (value-at-risk-equivalent volatility of 12–20%, Commission Delegated Regulation (EU) 2017/653, Annex II) and a maximum fall of 35% from peak. The backtest breaches the drawdown limit; the prospectus discusses it.

## The funds

| Item | Rule |
|---|---|
| Assets | Equities only: dollar-listed United States and euro-listed European companies worth at least €1.5 billion at launch (2005-01-25) |
| Global Equity Early Growth | 50 holdings. Entry: top quartile of 12-1 month momentum and top half of price-to-book, filled to 50 by combined rank. Exit: debt-to-equity up 100% or more year on year, or price-to-book up 10% or less over 12 months |
| Global Equity Momentum Growth | Every company passing both entry filters each month, no exit rules |
| Weights and rebalancing | Equal weights, reset monthly on the 25th (or the next trading day) |
| Currency | Euro; dollar positions hedged into euros, including the hedging carry |
| Costs | 10 basis points per euro traded; share classes E (3% entry, 1.5% management), F (management fee only) and G (management fee and 1% exit), set to give the same 20-year outcome |
| Benchmark | S&P 500 total return, hedged into euros |
| Information | Annual accounts used only six months after the fiscal year-end |

## Run the notebook (Google Colab)

1. Open the notebook with its **Open in Colab** badge and click **Runtime → Run all**.
2. Compustat data come from Wharton Research Data Services (WRDS): store `WRDS_USERNAME` and `WRDS_PASSWORD` as Colab secrets, or type them when asked, and approve the Duo notification.
3. All other data come from APIs at run time (Yahoo Finance via `yfinance`, European Central Bank Data Portal). No data files are needed. The sample period is set by `START` and `END` in Section 0.

## Run the website locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

The website reads the files in `app_data/`, which the notebook writes (Section 9). It does not download data itself.

## Update the website data

1. Run the notebook in Colab to the end. The last cell downloads `app_data.zip`.
2. Unzip it and upload the five files (`nav.csv`, `holdings.csv`, `securities.csv`, `classes.csv`, `meta.json`) to the `app_data/` folder of this repository, replacing the old ones, and commit to `main`.
3. Streamlit Community Cloud redeploys the app from `main` within a few minutes. If the figures do not change, open the app's **Manage app** menu and choose **Reboot app**.

## Repository

| Path | Content |
|---|---|
| `notebooks/` | Backtest notebooks; A08 is the final version |
| `app.py`, `bloco/` | Streamlit website |
| `app_data/` | Data exported by the notebook for the website (derived series only, no raw Compustat data) |
| `assets/`, `.streamlit/` | Logo and website theme |
| `requirements.txt` | Website dependencies |

## AI disclosure

We used generative AI to help with code, code review and writing. We did not use it to formulate the strategy: the target client, the assets, the allocation rule and the benchmark are our own.
