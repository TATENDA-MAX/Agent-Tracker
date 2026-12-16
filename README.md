# Insurance Agent Debt Tracker

A Streamlit app that tracks how much insurance agents owe the company, and which payments are overdue.

## How it works

- The company is owed **50%** of each sale.
- Payment is due **one day after** the sale date.
- An agent's payments are applied to their **oldest sales first**.

The app shows a summary per agent, a list of overdue sales and the age of each agent's oldest debt. Data is stored in a local SQLite file, `insurance_tracker.db`, which is not committed.

## Getting started

```bash
git clone https://github.com/TATENDA-MAX/Agent-Tracker.git
cd Agent-Tracker
pip install -r requirements.txt
streamlit run app.py
```

Upload your files in the sidebar and click **Process Uploads**. To try it out, use `sample_sales.csv` and `sample_receipts.csv`.

| File | Columns |
|---|---|
| Sales | `Date, Agent, Client, Amount` |
| Receipts | `Date, Agent, Amount` |

Uploads are added to the existing data, so uploading the same file twice counts it twice.

## Tests

```bash
python test_logic.py
python test_db.py
```

**Warning:** `test_db.py` clears `insurance_tracker.db` in the current folder. Don't run it where you keep real data.
