# Expense Tracker

A beginner-friendly personal expense tracker built with Python, Flask, SQLite, HTML, CSS and Chart.js.

## Features
- User registration, login and logout
- Monthly dashboard: income, expenses and balance
- Add, edit, delete and search income/expense transactions
- Filter transactions by type and date range
- Monthly category budgets with spending progress
- Monthly reports and category breakdown chart
- Export all transactions to CSV
- Responsive dark-themed interface

## Run on Windows (VS Code / PowerShell)

1. Install Python 3.10 or newer.
2. Open this folder in VS Code.
3. Create a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

4. Install packages:

   ```powershell
   py -m pip install -r requirements.txt
   ```

5. Start the app:

   ```powershell
   py app.py
   ```

6. Open `http://127.0.0.1:5000` in your browser and create an account.

The SQLite database (`expense_tracker.db`) is created automatically on first run.

## Important
- This is a learning/portfolio starter project. Do not deploy it publicly without adding production security protections.
- Before deployment, set a long random `SECRET_KEY` environment variable and turn off Flask debug mode.
- Never commit your real database or secrets to a public GitHub repository.
