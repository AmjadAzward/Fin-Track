<div align="center">

![FinTrack — Personal finance for your desktop](assets/banner.svg)

[![Live demo on Vercel](https://img.shields.io/badge/Live_demo-Vercel-5145DF?style=for-the-badge&logo=vercel)](https://fintrack-amjad.vercel.app)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/Qt-PySide6-078469?style=for-the-badge&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-006699?style=for-the-badge&logo=sqlite)](https://sqlite.org/)
[![MIT license](https://img.shields.io/badge/License-MIT-C55524?style=for-the-badge)](LICENSE)

**Track spending, plan monthly budgets, and manage accounts offline.**

[Try the demo](https://fintrack-amjad.vercel.app) · [Desktop features](#desktop-features) · [Quick start](#quick-start) · [Local data](#local-data)

</div>

## Browser demo

Add a sample expense and watch the balance and spending chart update. The [interactive demo](https://fintrack-amjad.vercel.app) uses sample USD transactions and resets on reload. It runs separately from your desktop database.

[![FinTrack browser demo showing the account balance, category breakdown and recent transactions](assets/preview.png)](https://fintrack-amjad.vercel.app)

## Desktop features

| Area | What you can do |
| --- | --- |
| Accounts | Set opening balances and transfer money between accounts in the same currency. |
| Transactions | Record income and expenses, search by description, and categorize purchases. |
| Statements | Map CSV or XLSX columns, preview entries, and check for duplicates before importing. |
| Planning | Set category budgets, track savings goals, and schedule recurring payments. |
| Reports | Review cash flow and spending trends, export PDF or XLSX reports, and save transactions as CSV. |

## Quick start

Install Python 3.10 or newer and download or clone this repository. On Windows, double-click `RUN_WINDOWS.bat`. On macOS, run `bash RUN_MACOS.sh`. For manual setup on macOS or Linux, run these commands from the project folder.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Choose **Settings → Load demo data** to explore before creating an account. To try importing, create an account and open the [sample statement](samples/sample_statement.csv). Check the dates in the preview because ambiguous dates default to day first.

## Local data

FinTrack makes no network calls and does not connect to a bank. The application database is stored in the standard application-data location for your operating system:

| Platform | Default location |
| --- | --- |
| Windows | `%LOCALAPPDATA%\FinTrack\fintrack.db` |
| macOS | `~/Library/Application Support/FinTrack/fintrack.db` |
| Linux | `~/.local/share/FinTrack/fintrack.db` |

Money is stored as integer hundredths rather than floating-point values. Reports are currency-specific, and FinTrack never silently combines or converts currencies.

The database, backups, and reports are unencrypted. Protect these files and keep banking credentials out of FinTrack.

## Development

Run `python -m pytest -q` to test the desktop application. To preview the browser demo locally, run `python -m http.server 8000 --directory web` and open [localhost:8000](http://localhost:8000).

Released under the [MIT License](LICENSE).
