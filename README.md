# 📊 Exploratory Data Analysis (EDA) - DecodeLabs Project 2

A comprehensive Jupyter Notebook-based exploratory data analysis on a 1,200-row order dataset from the **DecodeLabs/InCodeVision Data Analytics Track**.

## 📋 Project Overview

This project analyzes an order dataset containing **1,200 transactions** across **14 columns**. The analysis uncovers patterns, trends, distributions, and relationships using **Python, Pandas, Matplotlib, and Seaborn** in a **10-cell Jupyter Notebook**.

---

## 🎯 Analysis Performed (10 Cells)

### **Cell 1-3: Setup & Data Loading**
- Libraries import (Pandas, NumPy, Matplotlib, Seaborn, SciPy)
- Dataset structure overview (1,200 rows × 14 columns)
- Data types and missing values check
- Basic statistics (mean, median, std, min, max)

### **Cell 4: Univariate Analysis**
- Distribution analysis for each numeric column
- Mean, Median, Mode, Standard Deviation, Skewness
- Range and spread metrics
- Key metrics: Quantity (avg 2.95), UnitPrice (avg $356.41), TotalPrice (avg $1,053.97)

### **Cell 5: Outlier Detection (IQR Method)**
- Quartile calculations (Q1, Q3, IQR)
- Outlier bounds: Lower Bound = Q1 - 1.5×IQR, Upper Bound = Q3 + 1.5×IQR
- Results:
  - Quantity: 0 outliers (0%)
  - UnitPrice: 156 outliers (13%)
  - TotalPrice: 125 outliers (10.4%)

### **Cell 6: Correlation Analysis**
- Pearson correlation coefficient matrix
- Strong correlations identified:
  - **Quantity ↔ TotalPrice: 0.85** (strong positive)
  - **UnitPrice ↔ TotalPrice: 0.60** (moderate positive)
  - Quantity ↔ UnitPrice: 0.05 (no relation)

### **Cell 7: Data Visualizations**
- **Histograms:** Univariate distributions for all numeric columns
- **Boxplots:** Quartiles, median, and outliers visualization
- **Correlation Heatmap:** Color-coded correlation matrix (coolwarm palette)

### **Cell 8: Categorical Analysis**
- **Product:** 7 types (Phone, Laptop, Monitor, Tablet, Desk, Chair, Printer)
- **PaymentMethod:** 3 types (Online 33%, Credit Card 33%, Debit Card 33%)
- **OrderStatus:** 4 types (Shipped, Delivered, Cancelled, Returned ~25% each)
- **ReferralSource:** 5 types (Instagram, Email, Facebook, Referral, Other)
- **Pie Charts:** Visual distribution for each categorical column

### **Cell 9: Time-Series Analysis**
- Daily sales aggregation by date
- Trend visualization (line plot with markers)
- Metrics:
  - Date range: 2023-01-01 to 2025-06-30
  - Total revenue: $1,264,761.96
  - Average daily sales: $1,884.89
  - Max daily sales: $9,290.49
  - Min daily sales: $24.48

### **Cell 10: EDA Summary Report**
- **Dataset Overview:** 1,200 orders, 2.5-year span
- **Product Insights:** Most popular, product diversity
- **Customer Behavior:** Unique customers, average cart size
- **Key Findings:** Correlation strength, distribution balance, data quality
- **Business Recommendations:** 5 actionable insights

---

## 📊 Key Findings

✅ **Strong Quantity-Price Correlation (0.85):** Bulk orders correlate with higher total prices
✅ **Even Payment Distribution:** No dominant payment method preference
✅ **Balanced Order Outcomes:** Status distribution (~25% each category)
✅ **Consistent Daily Activity:** Stable sales trends over 2.5 years
✅ **Data Quality:** Outliers exist but are not critical; no suspicious patterns
✅ **Clean Dataset:** Inherited from Project 1 (Data Cleaning & Preparation)

---

## 💡 Business Recommendations

1. **Focus Marketing:** Prioritize top 3 products (Phone, Laptop, Monitor) for revenue maximization
2. **Investigate Cancellations:** 25% order failure rate (Cancelled + Returned) warrants analysis
3. **Supply Chain Optimization:** Leverage consistent daily demand for inventory planning
4. **Increase AOV:** Bundle offers combining low-demand products (Printer) with popular items
5. **Maintain Payment Balance:** Current distribution supports all payment methods equally

---

## 🛠️ Tech Stack

- **Language:** Python 3.13
- **Notebook:** Jupyter (via Anaconda)
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Statistics:** SciPy

---

## 📦 Installation & Usage

### **1. Install Dependencies**
```bash
pip install -r requirements.txt
```

### **2. Open Jupyter Notebook**
```bash
jupyter notebook EDA_Analysis.ipynb
```

### **3. Run Analysis**
- Open the notebook in Jupyter
- Run cells **sequentially from Cell 1 to Cell 10**
- Graphs and statistics will display inline

---

## 📁 Files Included

| File | Description |
|---|---|
| `EDA_Analysis.ipynb` | 10-cell Jupyter Notebook with all analysis |
| `Dataset for Data Analytics (1).xlsx` | Source dataset (1,200 rows × 14 columns) |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Git ignore rules |
| `README.md` | This file |

---

## 📊 Dataset Details

**File:** `Dataset for Data Analytics (1).xlsx`

**Dimensions:** 1,200 rows × 14 columns

**Columns:**
- OrderID (Unique identifier)
- Date (Order date)
- CustomerID (Customer reference)
- Product (Item ordered)
- Quantity (Units ordered)
- UnitPrice (Price per unit)
- ShippingAddress (Delivery address)
- PaymentMethod (Payment type)
- OrderStatus (Delivery status)
- TrackingNumber (Shipping reference)
- ItemsInCart (Cart items count)
- CouponCode (Discount code)
- ReferralSource (Marketing source)
- TotalPrice (Order total)

**Date Range:** 2023-01-01 to 2025-06-30
**Total Revenue:** $1,264,761.96

---

## 👤 Author

**Muhammad Tayyeb**
- **Role:** IT / Data Science Student
- **University:** University of Haripur
- **Roll No.:** F23-0607, Section B
- **Track:** DecodeLabs/InCodeVision Data Analytics
- **Project:** Project 2 (Exploratory Data Analysis)

---

## 🔗 Related Projects

- **Project 1 (Data Cleaning & Preparation):** [DecodeLabs_DataCleaning](https://github.com/muhammadtayyeb887/DecodeLabs_DataCleaning)
- **InternGrow Python Track:** [Hangman Game](https://github.com/muhammadtayyeb887/Interngrow-Hangman-Game), [Stock Portfolio Tracker](https://github.com/muhammadtayyeb887/Stock_porfolio_tracker)

---

## 📝 License

Created for educational purposes as part of the **DecodeLabs/InCodeVision Data Analytics Internship**.

---

**Last Updated:** August 2026
**Status:** ✅ Complete
