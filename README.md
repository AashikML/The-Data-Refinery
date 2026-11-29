# ⚡ The Data Refinery

![Python](https://shields.io)
![SQLite](https://shields.io)
![Pandas](https://shields.io)

> *Transforming raw e-commerce records into structured, actionable insights with pure SQL and Python.*

---

## 🧐 Overview
**The Data Refinery** is a manual, end-to-end ETL pipeline built from scratch without black-box wrappers. Every step was written line by line to master relational constraints, database transactions, and SQL-to-Pandas data movement.

```text
[Raw Data] ──▶ [SQLite Schema] ──▶ [SQL Cleaning] ──▶ [Revenue Filtering] ──▶ [Pandas DataFrame]
```

---

## 🛠️ 5-Stage Pipeline Breakdown

1. **Schema & Relational Setup**
   - Initializes a local SQLite (`3.45.1`) database (`ecommerce.db`).
   - Defines `customers` (parent) and `orders` (child) tables enforced by `FOREIGN KEY` constraints for referential integrity.

2. **Raw Data Ingestion**
   - Inserts customer profiles (such as *Aashik* and *Ismarika*) alongside multi-status order transactions.

3. **SQL Data Cleaning**
   - Standardizes `pending` orders into `completed` via `UPDATE` statements and removes `cancelled` entries using `DELETE` queries.

4. **Analytical Querying**
   - Aggregates spend across tables with `INNER JOIN`, `GROUP BY`, and `HAVING` to isolate high-value customers exceeding **₹20,000**.

5. **Pandas Integration**
   - Executes queries through `sqlite3`, commits transactions, closes connections cleanly, and loads final metrics into a **Pandas DataFrame (`2.2.3`)**.

---

## 🚀 Quick Start

1. **Clone the repo:**
   ```bash
   git clone https://github.com
   cd The-Data-Refinery
   ```

2. **Install Pandas:**
   ```bash
   pip install pandas==2.2.3
   ```

3. **Run the pipeline:**
   Open `Data_Refinery_ETL.ipynb` in Jupyter or VS Code and run all cells to generate `ecommerce.db` and display the filtered results.

---

## 🧠 Motivation & Vision
True engineering mastery starts with core fundamentals. Building database schemas, transaction safety, and query logic manually lays the foundation for designing scalable, production-grade data systems under **`AashikML`**.

---

## 👨‍💻 Author
* **Name:** Aashik Pandit (`AashikML`)
* **Background:** Class 9 Student & Data Engineering Builder
* **GitHub:** [github.com/AashikML](https://github.com)
* **LinkedIn:** [://linkedin.com]([https://www.://linkedin.com](https://www.linkedin.com/in/aashikml/).
* **X (Twitter):** [@TheAashikML](https://x.com/TheAashikML)
* **Email:** [aashikpandit.ml@gmail.com](mailto:aashikpandit.ml@gmail.com)

---
*“Code it manually, understand it deeply, and build it to scale.”* 🚀
