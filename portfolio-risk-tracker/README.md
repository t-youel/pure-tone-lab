# Portfolio Risk Tracker (prototype)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/t-youel/pure-tone-lab/blob/claude/epic-newton-lbzein/portfolio-risk-tracker/portfolio_risk_tracker.ipynb)

A Google Colab notebook that describes in plain English where a portfolio's risk is rising or falling, which holdings drive it, and how wide the range of likely outcomes is. It uses Google's open-source **TimesFM 2.5** model (`google/timesfm-2.5-200m-pytorch`, Apache-2.0) and checks it honestly against simple baselines. Everything runs free in Colab, on CPU or the free GPU.

> For research and risk awareness only. This is not investment or trading advice.

## Run it
1. Click the badge above, or in Colab choose *File → Open notebook → GitHub* and paste this repository.
2. Edit the **CONFIG** cell (tickers, weights, thresholds), or set `holdings_source = "fidelity_csv"` to import your real positions (see below).
3. *Runtime → Run all.* The first run downloads the model (about 1 GB). Expect 3 to 8 minutes on CPU.
4. To keep the snapshot history between sessions, set `save_to_google_drive=True`.

## Using your Fidelity positions
1. On Fidelity.com, open **Positions** (all accounts or one), and use **Download** to save the CSV. If you have several exports, select them all at once in the upload, or give a list of paths in `csv_path`.
2. In CONFIG set `"holdings_source": "fidelity_csv"`. Run the notebook and pick the file when the upload button appears in Step 1b.
3. For **private-market funds** (interval funds, non-traded REITs/BDCs, tender-offer funds), map each one to a market-priced stand-in in `proxies`, e.g. private equity → `PSP`, private credit → `BIZD`, real estate → `VNQ`. Name the groups with `stand_in_labels`, e.g. `{"PSP": "Private equity"}`. Their reported prices are smoothed and would understate risk; Step 10b shows by how much.
4. Check the holdings table it prints. Anything marked **LEFT OUT** (individual bonds/CDs by CUSIP, options, symbols Yahoo can't find) can be included by adding a stand-in fund to `CONFIG["fidelity"]["proxies"]`, e.g. `{"912797XX1": "SHV"}`.

Details:
* **Groups** (`CONFIG["groups"]`) combine holdings into sleeves, e.g. `{"Tech": ["QQQ", "SMH"]}`. Each sleeve is measured from its members' own prices, weighted by value, and a member joins when it starts trading. `small_holdings` sweeps positions below a share (e.g. 1%) into a group, so a portfolio with 100+ positions stays readable.
* The same holding in several accounts is merged.
* Money-market and cash positions (SPAXX, FDRXX, …) count as zero-risk cash, and so does "Pending Activity" by default.
* `accounts` limits the import to some accounts, by name or by the last 4 digits of the account number.
* `min_weight` drops tiny positions.

Privacy: the account-number column is dropped as soon as the file is read and is never displayed or saved. By default the uploaded file is deleted from the Colab session after reading. Only ticker symbols leave the notebook, to download prices.

## What the notebook does
| Step | What you get |
|---|---|
| 1b | Holdings from CONFIG or a Fidelity positions CSV |
| 2 | Daily adjusted closes (yfinance), log returns, and 20-day annualized realized volatility, for each holding and for the portfolio (daily-rebalanced to target weights) |
| 4 | TimesFM volatility forecast for the next 20 trading days, as a 10/50/90% band |
| 5 | TimesFM price range, 10/50/90% |
| 6 | Portfolio value range and 1-month 5% VaR, three ways: from forecast volatility, from the forecast value band, and historical |
| 7 | **Honesty check**: walk-forward backtest at every month-end over the last 2 years, comparing TimesFM with naive (last value) and historical-average volatility. Reports MAE and the 10–90% band hit-rate, then gives a plain-English verdict. If TimesFM does not clearly win, the notebook uses the best baseline from that point on |
| 8 | Risk contribution: share of risk vs share of money |
| 9 | Correlation heatmap, change vs normal, and a rolling average correlation. Flags when holdings start moving together |
| 10 | Current and worst drawdown per holding and for the portfolio |
| 10b | **Smoothing check** for private-market funds: compares the fund's reported (appraisal-based) price with its market-priced stand-in, including a de-smoothed volatility estimate |
| 10c | **Liquidity**: the share of the money that can be reached daily, versus periodic or limited withdrawals. Real fund terms go in `CONFIG["liquidity"]["overrides"]` |
| 11 | Traffic-light alert table (volatility, VaR, correlation, drawdown), with thresholds set in CONFIG |
| 12 | Dated CSV snapshot each run, plus charts of how the metrics change across snapshots |
| 13 | One-screen **Risk Summary**: overall level, top 3 drivers, alerts, and what changed since the last snapshot |

## Weekly runs without a new export
Set `save_positions=True` once, when importing a Fidelity export. The notebook saves the positions (shares and values, never account numbers) to `positions_file`. Later runs can use `holdings_source = "positions_file"`:
* holdings with a Yahoo price are revalued as **shares × latest price**;
* holdings listed in `revalue.with_stand_in` (e.g. an index annuity subaccount) **move with their stand-in** since the export date;
* everything else (cash, private funds with no daily price) **keeps its exported value**.

You'll get a warning once the export is older than `max_export_age_days`. Download a fresh export after trades.

Other options: stand-ins can be **blends** (`{"ABCDX": {"BIZD": 0.5, "BKLN": 0.5}}`), `thresholds_portfolio` sets different alert levels for the portfolio as a whole, and the **concentration** check flags any one holding or group above a share of the money.

## Snapshot format
Each run writes `risk_snapshot_YYYY-MM-DD.csv` in long format: `run_date, as_of, entity, metric, value`. Alert levels are stored as 0 = green, 1 = yellow, 2 = red. The long format means new metrics can be added later without breaking old files.

## Next step: from notebook to a simple app
The notebook already separates configuration, reusable functions and short "run" lines. The plan is to lift the functions out without rewriting them.

1. **Package the logic (about 1 day).** Move the functions into a small Python package (`risk_tracker/`), with modules for `data.py`, `forecast.py` (TimesFM and baselines), `backtest.py`, `risk.py` (contribution, correlation, drawdown, VaR), `alerts.py`, `snapshots.py` and `report.py`. Move CONFIG into a `config.yaml`. Add a CLI entry point, `python -m risk_tracker run --config config.yaml`, that writes the snapshot plus an HTML/PNG report. The notebook then just imports the package. Add unit tests on synthetic prices, like the offline test used to check this notebook.
2. **Store history properly (about half a day).** Write the snapshots to a small database instead of loose CSVs: SQLite or DuckDB in a cloud bucket, or a Google Sheet for the simplest setup. Keep one row per (run_date, entity, metric).
3. **Run it on a schedule (about half a day).** Use a free **GitHub Actions** cron job (for example Mondays at 07:00) that installs the package, runs the CLI on CPU and commits or uploads the snapshot. TimesFM on CPU takes a few minutes, which fits the free tier. Cache the Hugging Face model between runs. Google Cloud Run Jobs with Cloud Scheduler is an alternative if you want it inside Google Cloud.
4. **Email the weekly summary (about half a day).** Render the Risk Summary as HTML with two or three inline charts. Send it with an email API (SendGrid, Mailgun or Resend have free tiers) or Gmail SMTP with an app password. Store the keys as repository secrets. Send immediately, outside the weekly schedule, if any alert turns 🔴.
5. **Web dashboard (1–2 days).** A **Streamlit** app (free on Streamlit Community Cloud) that reads the snapshot store. It would show the current traffic lights, the forecast charts, the risk-contribution bars and a history tab. A config editor lets you try different weights or thresholds without touching code. The dashboard only *reads* results, so it stays fast and never runs the model on page load.
6. **Hardening before you rely on it.** Add data-quality checks (stale prices, gaps), keep a log of model and package versions per run, re-run the honesty check every run and record the verdict with each snapshot (already stored as `vol_model_is_timesfm`), and add an optional second data source in case Yahoo Finance changes.
