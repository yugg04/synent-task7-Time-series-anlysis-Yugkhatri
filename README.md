

# 📊 NIFTY 50 Stock Data Analysis

## 📌 Overview

This project analyzes historical stock data of **NIFTY 50 companies** to uncover trends, identify top and low performers, and improve data quality for reliable insights.

---

## 🚀 Features

* 📅 **Time-series processing** of stock data
* 🧹 **Data cleaning** (missing value handling, invalid row removal)
* 📈 **Trend visualization** for individual stocks
* 🏆 **Top 10 companies** by average closing price
* 📉 **Bottom 10 companies** performance analysis
* 📊 **Aggregation & grouping** for insights

---

## 🛠️ Tech Stack

* **Python**
* **Pandas** – data manipulation
* **Matplotlib** – data visualization

---

## 📂 Dataset

The dataset includes:

* **Date** – trading date
* **Symbol** – company ticker
* **Close** – closing price
* **Volume** – trading volume

---

## ⚙️ Project Workflow

### 1. Data Loading

* Load CSV using pandas
* Inspect initial structure

### 2. Data Preprocessing

* Convert `Date` to datetime
* Sort data chronologically
* Set `Date` as index

### 3. Data Cleaning

* Forward fill missing `Close` values
* Replace missing `Volume` with 0
* Remove invalid rows

### 4. Exploratory Data Analysis

* Count total companies
* Determine date range
* Analyze missing values

### 5. Visualization

* 📈 Line chart for stock trends
* 🏆 Bar chart for top 10 companies
* 📉 Bar chart for bottom 10 companies

---

## 📊 Key Insights

* Identified **top-performing stocks** based on average closing price
* Highlighted **low-performing companies**
* Visualized **market trends over time**
* Improved dataset reliability through **cleaning and preprocessing**

---

## 📸 Sample Outputs

* Line graph of stock price trends
* Bar chart of top-performing companies
* Bar chart of lowest-performing companies

---

## ▶️ How to Run

```bash
# Clone repository
git clone https://github.com/your-username/nifty50-analysis.git

# Install dependencies
pip install pandas matplotlib

# Run notebook
jupyter notebook main.ipynb
```

---


## 👤 Author

**Yug Khatri**

---

## 🤝 Contributing

Contributions are welcome. Fork the repo and submit a pull request.

---

## 📄 License

This project is licensed under the **MIT License**.

---


