# InsightFlow – Customer Experience & Business Operations Analysis

A Python data analytics project focused on understanding customer behaviour, business performance, operational efficiency, and customer satisfaction using real-world analytical techniques.

## Project Overview

InsightFlow explores how customer behaviour and business operations can be analysed to identify meaningful patterns and improvement opportunities.

The project uses a synthetic dataset of 1,800 records to investigate customer retention, revenue performance, delivery timelines, support ticket trends, and customer satisfaction.

The objective is to transform raw data into actionable business insights and recommendations.

## Tools & Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Information

The project uses a single CSV file containing 1,800 records and 14 columns.

Key fields include:

- Customer_ID
- City
- Age
- Signup_Date
- Order_ID
- Order_Date
- Order_Amount
- Delivery_Date
- Order_Status
- Ticket_ID
- Issue_Type
- Resolution_Time_Hours
- Ticket_Status
- Satisfaction_Score

**Note:** The dataset is synthetic and created for learning and analytical practice.

## Project Workflow

### 1. Data Understanding
- Loaded and inspected the dataset.
- Examined dataset dimensions and data types.
- Analysed numerical and categorical variables.
- Generated descriptive statistics.

### 2. Data Cleaning
- Identified and handled missing values.
- Corrected data types.
- Worked with date and time columns.
- Checked inconsistent values.

### 3. Exploratory Data Analysis (EDA)

**Customer Analysis**
- Total unique customers.
- Repeat customer percentage.
- City-wise unique customer distribution.

**Business Performance**
- Monthly delivered revenue trends.
- Average Order Value (AOV).
- Order status distribution.

**Operations Analysis**
- Average delivery time.
- Orders taking longer than average delivery time.
- Support ticket distribution by issue type.

**Customer Experience**
- Average customer satisfaction score.
- Relationship between ticket resolution time and satisfaction.
- Identification of major customer issues.

### 4. Data Visualization

Used Matplotlib and Seaborn to create visualizations for:
- Monthly revenue trends.
- City-wise customer distribution.
- Support issue distribution.
- Customer satisfaction and resolution time analysis.

### 5. Business Insights & Recommendations

Translated analytical findings into business observations and potential improvement recommendations.

## Key Findings

- **585 unique customers** were identified in the dataset.
- **82.39% repeat customer rate** was observed.
- **₹2,721.71 Average Order Value (AOV)** was calculated for delivered orders.
- **3.7/5 average customer satisfaction score** was observed.
- **5.36 days average delivery time** was calculated.
- **713 orders** took longer than the average delivery time.
- **165 support tickets** were related to late delivery.
- Mumbai had the highest number of unique customers, with 68 customers.

## Business Recommendations

1. Investigate delivery operations to understand the reasons behind longer delivery times.
2. Monitor late-delivery-related support tickets and identify recurring causes.
3. Consider a 30-hour ticket resolution target and monitor its impact on customer satisfaction.
4. Continue monitoring repeat customer behaviour and customer satisfaction trends.

## Project Structure

```text
InsightFlow/
│
├── dataset/
│   └── Customer_Experience_Business_Operations.csv
│
├── images/
│   ├── monthly_revenue.png
│   ├── city_wise_customers.png
│   ├── support_issues.png
│   └── satisfaction_analysis.png
│
├── InsightFlow.ipynb
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `InsightFlow.ipynb` and run the cells.

## Key Learning Outcomes

- Practical application of NumPy and Pandas.
- Data cleaning and exploratory data analysis.
- GroupBy, aggregation, filtering, and pivot tables.
- Date-time analysis.
- Data visualization using Matplotlib and Seaborn.
- Business metric interpretation.
- Converting analytical findings into recommendations.

## Disclaimer

This is an independent learning project using a synthetic dataset. The findings represent analysis of the provided practice data and should not be interpreted as actual company performance.

---

**Author:** [Hritesh Singh]

**Project Type:**  Python Data Analytics Project
