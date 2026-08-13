#  IceAnalytics

Data cleaning and product analytics on user-generated content activity. This project processes a raw events dataset (`product_activity.csv`), fixes data quality issues, quarantines irrecoverable rows, computes engagement metrics, and exports audit-ready deliverables.

> **[Versión en español](README.es.md)**

---

## Project overview

Each row in the raw dataset is an **event** (a post created by a user), not a user itself. `IceAnalytics` walks a full analytics workflow in a single Jupyter Notebook (`analisis.ipynb`):

1. **Initial exploration** — Load the raw data, inspect dimensions, dtypes, nulls, duplicates, value frequencies, and logical checks (e.g. posts dated before signup, inconsistent `days_since_signup`).

2. **Deep cleaning & quarantine strategy** — Strip/normalize categorical columns, fix typos through mapping dictionaries (`plan_type`, `post_category`, `device_type`), parse dates, and recompute `days_since_signup`. Rows with hard errors (unparseable dates, posts before signup, values outside the fixed dictionaries) are sent to a **quarantine** file with a `reason_code`, keeping the core analysis unbiased.

3. **Engagement & bias analysis (event vs. user)** — Engagement metrics (votes) by plan, device, category, and country, plus a demonstration of the bias of averaging over event rows instead of unique users (e.g. `8.29` posts/user on rows vs. `4.31` on unique users).

4. **Community behavior: concentration & trends** — Top 1% "Power Users" analysis and monthly/weekly activity + engagement trends.

5. **Final metrics audit (raw vs. clean)** — A comparative `metrics_summary.csv` that makes the impact of the cleaning process transparent.

6. **Bonus: visualization** — Boxplot + histogram showing mean vs. median asymmetry of votes (viral outliers pulling the average).

7. **Product decisions** — Evidence-based recommendations (prioritize the Mobile segment, retention program for Power Users, algorithm visibility boost for new/average creators, and new tracking metrics such as dwell time and vote classification).

---

## Repository contents

| File | Description |
| --- | --- |
| `analisis.ipynb` | Jupyter Notebook with the full analysis pipeline |
| `product_activity.csv` | Raw input dataset (8782 event rows) |
| `clean_product_activity.csv` | Cleaned core dataset (exported deliverable) |
| `quarantine_product_activity.csv` | Quarantined rows with `reason_code` (exported deliverable) |
| `metrics_summary.csv` | Raw vs. clean metrics comparison (exported deliverable) |
| `requirements.txt` | Python dependencies |

---

## Requirements

- Python 3.9+
- [Jupyter](https://jupyter.org/) (Notebook / Lab)
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

---

## How to run

1. Clone or download this repository and open a terminal in the project folder.

2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter and open `analisis.ipynb`:

   ```bash
   jupyter notebook
   ```

5. Run the cells in order (`Run All` works). At the end you will get the three exported deliverables (`clean_product_activity.csv`, `quarantine_product_activity.csv`, `metrics_summary.csv`).

> The notebook reads `product_activity.csv` from the same folder, so make sure it is present before executing.

---

## Key results (sample)

- Raw rows: `8782` → clean core: `8511` (99 rows / 1.15% quarantined, 172 exact duplicates removed).
- `days_since_signup` mismatches vs. recomputation: `51.11%`.
- Top 1% of users (19 Power Users) generate `5.79%` of posts and attract `5.74%` of votes.
- Average posts/user: `8.29` computed over events (biased) vs. `4.31` over unique users (unbiased).
