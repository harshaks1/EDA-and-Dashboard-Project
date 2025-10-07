
# 📊 EDA and Dashboard Project (E-Commerce Sales Analysis)

## 📌 Project Description

This project is a comprehensive **Exploratory Data Analysis (EDA) and Dashboard** focused on **E-Commerce Sales Analysis**.
It provides a complete workflow starting from **data cleaning, preprocessing, and feature engineering** to **interactive visualization and dashboards** using **Streamlit**.

The goal is to enable **business users and analysts** to quickly uncover insights about sales, profits, product categories, and regional performance without needing advanced technical skills.

---

## ⚙️ Project Requirements

To run this project locally, you need:

* **Python** 3.7 or higher (tested with Python 3.10)
* **Libraries**:

  * Pandas
  * Matplotlib
  * Seaborn
  * Plotly
  * Streamlit
  * Jupyter Notebook (optional, for EDA)

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## 🗄️ Database / Dataset Setup (Short)

* The project uses a **CSV dataset** stored in:

  ```
  E-Commerce-Sales-Analysis/data/ecommerce_sales.csv
  ```
* Ensure the dataset file is placed in the `data/` folder.
* The CSV should contain columns such as **Order Date, Sales, Profit, Category, Sub-Category, Region** etc.
* You can replace it with your own dataset (make sure column names match or update the code accordingly).

---

## 🚀 How to Run Locally

1. **Clone the repository**

   ```bash
   git clone <repo-link>
   cd EDA-and-Dashboard-project/E-Commerce-Sales-Analysis
   ```

2. **Create and activate virtual environment**

   ```bash
   python -m venv .venv
   .venv\Scripts\activate     # On Windows
   source .venv/bin/activate  # On Mac/Linux
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Streamlit dashboard**

   ```bash
   streamlit run app.py
   ```

5. Open your browser and go to:

   ```
   http://localhost:8501
   ```

---

## 📊 Features

* **Data Cleaning & Preprocessing** (handle missing values, transformations)
* **Exploratory Data Analysis (EDA)** in Jupyter Notebook
* **Interactive Dashboard** with filters and KPIs using **Streamlit**
* **Visualizations**: sales/profit analysis, category performance, regional breakdown
* **Downloadable Reports**


