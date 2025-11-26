

# **Swiggy Sales Analysis – SQL Project**

## **1. Project Overview**

This project presents a comprehensive SQL-based analysis of Swiggy food delivery data. It focuses on data cleansing, validation, dimensional modelling, and analytical reporting to extract meaningful insights related to customer behavior, restaurant performance, and sales trends. The objective is to transform raw data into a structured analytical model that supports accurate and efficient decision-making.

---

## **2. Scope of the Project**

* Perform complete data cleaning and quality checks on the raw dataset.
* Structure the data using a Star Schema for optimized analytics.
* Develop dimension and fact tables to support business reporting.
* Calculate essential KPIs related to orders, revenue, pricing, ratings, and category performance.
* Enable time-based, location-based, and restaurant-level insights.

---

## **3. Technology Used**

* SQL (Primary Technology)
  Used for data cleaning, transformation, modelling, and analytical queries.

---

## **4. Dataset Information**

The dataset contains food delivery transactions with the following key fields:

* Order Date
* State, City, and Location
* Restaurant Name
* Cuisine/Category
* Dish Name
* Price (INR)
* Rating and Rating Count

---

## **5. Data Cleaning Process**

The data preparation phase includes:

* Identification of null values
* Detection of blank or empty string fields
* Duplicate row detection
* Removal of duplicates using window functions
* Validation of business-critical columns

These steps ensure a reliable and analysis-ready dataset.

---

## **6. Dimensional Modelling**

A Star Schema is implemented to optimize analytical workloads.

### **Dimension Tables**

* `dim_date` – Contains Year, Month, Quarter, and Week attributes
* `dim_location` – Contains State, City, and Location
* `dim_restaurant` – Contains restaurant identifiers
* `dim_category` – Represents categories or cuisines
* `dim_dish` – Represents dish names

### **Fact Table**

* `fact_swiggy_orders` – Stores transactional metrics such as Price, Rating, and Rating Count, with foreign keys referencing all dimension tables

This model improves query performance, reduces redundancy, and supports scalable reporting.

---

## **7. Key Performance Indicators**

The analysis covers the following KPIs:

### **Core Metrics**

* Total Orders
* Total Revenue
* Average Dish Price
* Average Rating

### **Trend Analysis**

* Monthly, Quarterly, and Yearly order trends
* Day-of-week performance patterns

### **Location-Based Analysis**

* Top-performing cities
* Revenue distribution across states

### **Restaurant and Food Insights**

* Best-performing restaurants
* Most ordered dishes
* Category and cuisine performance

### **Customer Spending Segmentation**

Customer spending is analyzed across price ranges:

* Under 100
* 100–199
* 200–299
* 300–499
* 500+

### **Ratings Overview**

* Rating distribution from 1 to 5

---

## **8. Business Impact**

The analysis provides insights that can assist in:

* Identifying high-potential markets
* Enhancing customer engagement strategy
* Improving restaurant onboarding decisions
* Optimizing pricing and promotional activities
* Strengthening operational focus in high-order areas

---

## **9. Project Structure**

```
/SQL Scripts
   Data Cleaning
   Star Schema Creation
   Dimension Loading
   Fact Table Loading
   KPI Computation
   Analytical Queries

Business Requirements Document
README.md
```

---

## **10. Conclusion**

This SQL-based project demonstrates a complete analytical workflow, from data cleaning to modelling and KPI generation. It highlights best practices used in data analytics and business intelligence, making it a strong addition to professional portfolios and enterprise data initiatives.



Just let me know.
