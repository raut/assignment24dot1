# data/

This folder holds every file the notebooks read or write.

**What the repository includes.** The cached source data notebook 01 reads:
the Alpha Vantage option chains in `raw/alphavantage/` (about 355 MB, 660
monthly files) and the small Yahoo, Cboe, FRED and earnings files in `raw/`.
With these in place, Run all needs no API key and no download, and gives the
same results as the reported run. The Alpha Vantage files are included for
evaluation of this personal research project and will be removed afterwards.

**What it leaves out.** The OptionsDX files (a manual download, used only for
the cross-check in section 11 of notebook 01, which is skipped when they are
absent) and everything the notebooks rebuild: `interim/` (notebook 01, a few
minutes), `processed/` (notebook 02) and `exports/` (notebook 03).

**Quick start.** Copy this `data/` folder to Google Drive as `MyDrive/data`
(or keep it here for a local run), then run notebooks 01, 02 and 03 in order.

## Where the notebooks look for it

| Environment | Data folder |
|---|---|
| Google Colab | `/content/drive/MyDrive/data`<br>(Google Drive, mounted in the setup cell) |
| Local run | `data/` at the repository root<br>(run the notebooks from the root) |

Either default can be overridden with the `DATA_DIR` environment variable.

## Layout

| Path | Written by | Contents |
|---|---|---|
| `raw/` | 01 | Downloaded and cached source data:<br>prices, splits, benchmarks, VIX,<br>rates, earnings, `metadata.json`,<br>pre-cleaning audit |
| `raw/alphavantage/<ticker>/` | 01 | Alpha Vantage `HISTORICAL_OPTIONS`<br>chains, one Parquet file per month<br>(the primary option source) |
| `raw/optionsdx/<ticker>/` | user | OptionsDX archives, downloaded<br>manually; used only as a cross-check |
| `interim/` | 01 | Cleaned tables and the<br>post-cleaning audit |
| `processed/` | 02 | Model-ready rows and splits,<br>read by notebook 03 |
| `exports/` | 03 | Dashboard records, only when<br>`EXPORT_DASHBOARD_ARTIFACTS = True` |

Folder names are lower case, including ticker subfolders (e.g. `raw/alphavantage/spy/`).

## Rebuilding the cache (fallback)

If the Alpha Vantage files are no longer in the repository, notebook 01
downloads whatever is missing (or everything when `REFRESH_DATA = True`).
A full download takes about 3 hours. To rebuild from scratch you need:

* an Alpha Vantage API key with access to `HISTORICAL_OPTIONS`, supplied as
  the Colab secret or environment variable `ALPHAVANTAGE_API_KEY` (or typed
  when prompted). Never write the key into a notebook or file in the
  repository;
* optionally, the OptionsDX end-of-day call files for SPY, QQQ, AAPL, NVDA and
  TSLA, downloaded manually into `raw/optionsdx/<ticker>/`, for the
  cross-check in section 11 of notebook 01.

The other sources (Yahoo Finance via `yfinance`, DoltHub earnings, FRED rates)
need no key. Then run notebooks 01, 02 and 03 in order.
