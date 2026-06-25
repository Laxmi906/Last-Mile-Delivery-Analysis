# Last Mile Delivery Delay Analysis

## 📌 Overview

This project was completed as part of the **MiniHack: AI Data Intelligence Challenge**. The objective was to analyze a real-world last-mile delivery dataset using Python and Data Analytics techniques to identify the major factors contributing to delivery delays and provide actionable business insights.

The dataset consists of **2,080 delivery records** across **20 attributes**, representing delivery operations in multiple Indian cities over one year.

---

# 🎯 Problem Statement

Last-mile delivery is one of the most critical stages of the supply chain. Delays during this phase directly affect customer satisfaction and operational efficiency.

The objective of this project is to identify the root causes of delivery delays by answering the following business questions:

1. Do peak-hour orders (8–10 AM and 5–8 PM) experience higher delays than off-peak orders?
2. How do different weather conditions affect delivery delays, and which order type is most impacted during rain?
3. Is there a statistically significant difference in delays between riders with less than 2 years of experience and riders with more than 4 years of experience?
4. Build a dashboard to compare city-wise performance, monthly delay trends, and vehicle-wise delivery performance.

---

# 📂 Dataset Information

* **Total Records:** 2,080
* **Total Features:** 20
* **Dataset Type:** Last-Mile Delivery Data
* **Domain:** Logistics & Supply Chain

Key features include:

* Order Date & Time
* City
* Zone
* Vehicle Type
* Order Type
* Delivery Delay
* Weather Condition
* Rider Experience
* Rider Rating
* Delivery Status

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy

---

# 🔄 Process

The project was completed using the following workflow:

### 1. Data Loading

* Imported the dataset using Pandas.
* Explored the dataset structure, shape, and column information.

### 2. Data Cleaning

* Removed duplicate records.
* Converted date and time columns into the appropriate datetime format.
* Extracted hour and month from the dataset for analysis.

### 3. Exploratory Data Analysis (EDA)

* Analyzed delay patterns during peak and off-peak hours.
* Studied the impact of weather conditions on delivery delays.
* Compared delays across different order types and vehicle types.
* Visualized delivery performance using box plots, bar charts, and line charts.

### 4. Statistical Analysis

* Performed an Independent Two-Sample t-test to compare delivery delays between riders with:

  * Less than 2 years of experience
  * More than 4 years of experience

### 5. Dashboard

A three-panel dashboard was created to visualize:

* City-wise On-Time Delivery Rate
* Monthly Delay Trend
* Vehicle Type Comparison

---

# 📊 Results

### Q1: Peak Hour Delay

* Peak-hour deliveries showed an average delay of **23.25 minutes**.
* Off-peak deliveries showed an average delay of **7.38 minutes**.

**Conclusion:** Peak-hour orders experience significantly higher delays.

---

### Q2: Weather vs Delay

| Weather Condition | Median Delay (mins) |
| ----------------- | ------------------: |
| Clear             |                 6.1 |
| Partly Cloudy     |                 5.5 |
| Rain              |                29.4 |
| Fog               |                37.9 |

**Most affected order type during rain:** **Medicine** (34.65 minutes)

---

### Q3: Rider Experience

* **T-Statistic:** -0.4754
* **P-Value:** 0.6347

**Conclusion:** No statistically significant difference was found between riders with less than 2 years of experience and riders with more than 4 years of experience.

---

### Q4: Dashboard Insights

The dashboard highlights:

* City-wise on-time delivery performance
* Monthly delivery delay trends
* Vehicle-wise average delivery delay

**Suggested Operational Improvement:**

Improve resource allocation during peak hours and optimize vehicle deployment in low-performing cities to reduce delivery delays and improve on-time delivery rates.

---

# 💡 Key Insights

* Peak traffic hours are the primary contributor to delivery delays.
* Fog and rain significantly increase delivery time.
* Medicine deliveries are the most affected during rainy conditions.
* Rider experience showed no statistically significant impact on delays.
* Operational improvements should focus on traffic management, weather-aware planning, and vehicle allocation rather than rider experience alone.

---

# 🚀 How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook or Google Colab.
4. Run all cells sequentially to reproduce the analysis and visualizations.

---

# 📜 License

This project was developed for educational purposes as part of the **MiniHack: AI Data Intelligence Challenge**.
