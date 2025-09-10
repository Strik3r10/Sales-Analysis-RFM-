## Table of Contents 📋

- [Introduction](#introduction)
- [Installation](#installation)
- [Usage](#usage)
- [RFM Analysis](#rfm-analysis)
- [Analysis](#analysis)
- [Dashboard](#dashboard)
- [Contributing](#contributing)
- [License](#license)

## 📖 Introduction

In today's data-driven world, businesses heavily rely on analyzing sales data to make informed decisions and optimize their operations and maintain good relations with customers. This repository serves as a guide to leverage the power of SQL and RFM analysis to gain valuable insights from sales data. 

SQL (Structured Query Language) is a powerful tool for managing and querying relational databases, while RFM analysis is a technique used to segment customers based on their purchasing behavior. Here we will be using SQL to extract data from a database and perform RFM analysis to segment customers based on their purchasing behavior and identify the most valuable customers.

## 📦 Installation 

To get started with the sales data analysis project, follow these steps:

1. Clone the repository:

   ```bash
   git clone https://github.com/Strik3r10/Sales-Analysis-RFM-
   cd RFM-sales-analysis
   ```

2. Open RFM_sales.sql file in SQL server or your SQL development kit.

3. Add the Dataset 'sales_data.csv' to the database and run the code.

## 🚀 Usage 

To perform sales data analysis using SQL and RFM analysis, follow these steps:

1. Open your preferred SQL client and connect to the database where you imported the sales data.

2. Explore the provided SQL scripts in the repository. These scripts cover various aspects of sales data analysis, such as data cleaning, segmentation, and RFM analysis.

3. Execute the SQL queries in your SQL client to perform the desired analysis.

4. Analyze the results and gain insights from the sales data.

## 📊 RFM Analysis 

RFM analysis is a technique used to segment customers based on their purchasing behavior. It involves evaluating three key dimensions:

* **Recency (R):** Measures the time elapsed since the customer's last purchase. Customers who made recent purchases are more likely to be engaged and responsive.
* **Frequency (F):** Measures the number of purchases made by a customer over a specific period. Frequent customers are often more valuable to the business.
* **Monetary Value (M):** Measures the total value of purchases made by a customer. Customers with higher monetary value contribute more to the business revenue.

By analyzing these dimensions, RFM analysis assigns scores to each customer and categorizes them into different segments, such as:

* **High-Value Customers:** Customers with high RFM scores, indicating recent, frequent, and high-value purchases. These customers are crucial for business growth and should be retained.
* **Low-Value Customers:** Customers with low RFM scores, indicating infrequent, low-value purchases. Strategies should be developed to convert them into high-value customers or determine if they are worth retaining.
* **Churned Customers:** Customers who haven't made purchases for a long time. Identifying these customers can help in implementing targeted re-engagement strategies.

RFM analysis provides a powerful framework for understanding customer behavior and tailoring marketing strategies accordingly.

## 📈 Analysis

Here are a few examples of the analysis you can perform using this repository:

* Calculate the total revenue for a specific time period or for each month.
* Identify the top-selling products or categories.
* Segment customers based on their RFM scores and views.
* Analyze customer retention and churn rates.
* Identify high-value or best customers based on RFM analysis.

Feel free to explore the repository and customize the SQL queries according to your specific requirements.

## 📊 Dashboard

The project includes comprehensive visualizations showing:

### Sales Distribution Analysis
- Revenue distribution across different sales ranges
- Product line performance metrics
- Geographical sales mapping

### RFM Customer Segmentation
- Customer segments based on Recency, Frequency, and Monetary values
- Visual representation of customer behavior patterns
- Actionable insights for targeted marketing strategies

### Key Metrics Tracked:
- **Total Sales:** $3,627,983 across 57,756 transactions
- **Product Categories:** Classic Cars, Motorcycles, Planes, Ships, Trains, Trucks and Buses, Vintage Cars
- **Order Status:** Shipped, Cancelled, Disputed, In Process, On Hold, Resolved
- **Time Period:** 2003-2004 sales data
- **Geographic Coverage:** Primarily USA with international presence

![Dashboard Overview](dashboard-preview.png)

## 🤝 Contributing

Contributions to this repository are welcome! If you have any ideas, suggestions, or improvements, please follow these steps:

1. Fork the repository.

2. Create a new branch:
   ```bash
   git checkout -b feature/your-feature
   ```

3. Make your changes and commit them:
   ```bash
   git commit -m 'Add some feature'
   ```

4. Push your changes to your forked repository:
   ```bash
   git push origin feature/your-feature
   ```

5. Open a pull request.

Once your pull request is submitted, it will be reviewed, and any necessary feedback or changes will be communicated.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🛠️ Technologies Used

- SQL Server
- RFM Analysis Framework
- Data Visualization Tools
- CSV Data Processing
