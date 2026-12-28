# ☕ Cafe Sales Data Analysis — Python / Pandas / NumPy / Matplotlib

A 5-hour practical assessment project for **Red & White Skill Education**.
The café chain wants to understand its sales — this repo loads, cleans,
analyses, and visualises the `cafe_sales.csv` dataset, then delivers
business insights and suggestions for the café owner.

---

## 📌 Project Objective

- Load and understand the raw café sales data
- Clean the data using Python only (no manual CSV editing)
- Answer business questions with Pandas
- Visualise results with Matplotlib
- Provide 5 findings and 3 actionable suggestions

---

## 🗂️ Dataset

The original file `data/raw/cafe_sales.csv` contains:

| Column | Description |
|---|---|
| order_id | Order number |
| order_date | Date of the order |
| item_name | Name of the item sold |
| category | Item category |
| quantity | Number of units sold |
| unit_price | Price of one unit (Rs.) |
| city | City of the café outlet |
| payment_mode | Method of payment |
| rating | Customer rating (1 to 5) |

**⚠️ The original CSV is never modified.** All cleaning is done in code and
saved as `data/cleaned/cafe_sales_cleaned.csv`.

---

## 🛠️ Tech Stack

- Python 3
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

---

## 🚀 How to Run

bash
# 1. Clone the repo
git clone https://github.com/ashutosrami1317/cafe-sales-python-assessment.git

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook notebooks/cafe_sales_analysis.ipynb


Then run **Kernel → Restart & Run All** to reproduce every result from scratch.

---

## 🧹 Data Cleaning Steps

1. Removed exact duplicate rows (`drop_duplicates`).
2. Standardised text columns (`strip` + `title`) so `VADODARA`,
   `vadodara`, `Vadodara` all become `Vadodara`.
3. Converted `order_date` to `datetime`.
4. Converted `order_id`, `quantity`, `unit_price`, `rating` to numeric types.
5. Filled missing `quantity` with the **median of the same item** (fallback:
   overall median).
6. Filled missing `rating` with the **median rating of the same item**
   (fallback: overall median).
7. Filled missing `city` / `payment_mode` with the **most frequent value**.
8. Added two new columns:
   - `total_amount = quantity × unit_price`
   - `month = order_date.dt.to_period("M")`
9. Saved the cleaned dataset to `data/cleaned/cafe_sales_cleaned.csv`.

---

## 📊 Business Questions Answered

- Total revenue
- Total unique orders
- Average order value
- Top 5 items by **quantity sold**
- Top 5 items by **revenue**
- Highest-earning **category**
- Highest-earning **city**
- Month-by-month sales
- Most used **payment mode**
- Items with **highest** and **lowest** average ratings

All answers are printed in the notebook under the section
**"BUSINESS ANSWERS"**.

---

## 📈 Charts

| Chart | File |
|---|---|
| Bar chart — Top 5 items by revenue | `charts/chart_top_items_revenue.png` |
| Line chart — Monthly sales | `charts/chart_monthly_sales.png` |
| Pie chart — Payment mode distribution | `charts/chart_payment_modes.png` |
| Histogram — Rating distribution | `charts/chart_ratings_histogram.png` |

Every chart has a **title**, **axis labels**, and is saved at 150 dpi.

---

## 💡 Key Findings & Suggestions

See [`docs/insights_and_suggestions.md`](docs/insights_and_suggestions.md)
for the full list (5 findings + 3 suggestions). Summary:

**Findings**
1. Total revenue, total orders, and average order value (see notebook output).
2. Top item by quantity sold vs. top item by revenue.
3. Highest-earning category and city.
4. Most used payment mode.
5. Best and worst rated items.

**Suggestions**
1. Bundle the top-revenue item into combo offers to raise average order value.
2. Focus marketing and stock on the highest-earning city / category.
3. Improve or replace the lowest-rated item and run promotions during slow months.

---

## 🎥 Project Video

A 5–7 minute walkthrough of the code, cleaning steps, charts, and insights
is linked in [`docs/video_link.txt`](docs/video_link.txt).

---

## ✅ Assessment Checklist

- [x] Notebook runs start-to-finish without errors
- [x] No duplicate rows after cleaning
- [x] Missing values handled and explained
- [x] City and text values consistent
- [x] Date and numeric types correct
- [x] `total_amount` and `month` columns correct
- [x] All business questions answered
- [x] Four labelled charts visible
- [x] 5 findings + 3 suggestions written
- [x] Cleaned dataset saved as a new CSV
- [x] Original CSV untouched

---

## 👤 Author

**Ashutosh Rami**
Batch / Branch: `Online Batch/RWGN1`
Red & White Skill Education — 5-Hour Practical Assessment
Date: `12-28-2026`

---

## 📄 License

This project is submitted for educational assessment purposes only.