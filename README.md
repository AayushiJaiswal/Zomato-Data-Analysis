# 🍽️ Zomato Data Analysis – Bangalore Restaurant Strategy

---

## 📌 Project Overview

This project focuses on analyzing restaurant data from Bangalore to derive actionable business insights for launching a successful restaurant. The goal is to identify key factors influencing restaurant ratings, customer behavior, pricing strategies, and service offerings.

---

## 🎯 Business Problem

> What is the optimal strategy to open a high-performing restaurant in Bangalore based on data-driven insights?

This includes:

* Selecting the best location
* Defining pricing strategy
* Choosing service models (online/offline)
* Identifying high-demand cuisines
* Understanding customer behavior

---

## 📊 Dataset Description

* 📍 Location: Bangalore
* 🍽️ Attributes: Cuisine, Cost, Ratings, Votes
* 📦 Services: Online Order, Table Booking
* 📈 Size: ~50,000+ records

---

## 🧹 Data Cleaning & Preprocessing

* Removed missing and inconsistent values (`NEW`, `-` in ratings)
* Converted `rate` and `approx_cost` into numeric format
* Dropped irrelevant columns (e.g., `dish_liked`, `phone`)
* Handled categorical null values using `Unknown`
* Standardized formats for analysis

---

## 📊 Exploratory Data Analysis (EDA)

### ⭐ Rating Distribution

![Rating Distribution](images/ratevscount.png)

* Most restaurants fall between **3.5 – 4.5**
* Very few restaurants are extremely low or high rated

---

### 📦 Online Order vs Rating

![Online Order](images/online_vs_rating.png)

* Minimal difference in ratings
* Online ordering improves reach, not necessarily satisfaction

---

### 🪑 Table Booking vs Rating

![Table Booking](images/booking_vs_rating.png)

* Restaurants with table booking show **higher and more consistent ratings**
* Indicates better service quality and premium experience

---

### 💰 Cost vs Rating

![Cost vs Rating](images/cost_vs_rating.png)

* Mid-to-high priced restaurants perform better
* Extremely high prices do not guarantee higher ratings

---

### 📈 Votes vs Rating

![Votes vs Rating](images/votes_vs_rating.png)

* Strong positive relationship between **votes and ratings**
* Popular restaurants tend to maintain better quality

---

## 🔥 Key Insights

* Majority of restaurants are in the **average-to-good rating range (3.5–4.5)**
* **Table booking** is strongly associated with higher ratings
* **Mid-to-high pricing** yields optimal performance
* **Online ordering** has minimal impact on ratings but improves accessibility
* **Customer engagement (votes)** correlates with higher ratings

---

## 💼 Business Recommendations

Based on data analysis:

### 📍 Location Strategy

* Target high-demand areas (e.g., Koramangala, BTM, Indiranagar)
* Balance between competition and demand

---

### 💰 Pricing Strategy

* Focus on **mid-range pricing (₹800–₹2000 for two)**
* Avoid extreme low-cost or luxury-only positioning

---

### 🍽️ Cuisine Strategy

* Offer **multi-cuisine options**
* Focus on high-demand categories:

  * North Indian
  * Chinese
  * Fast Food

---

### 📦 Service Model

* Adopt a **hybrid model**:

  * Dine-in experience
  * Online delivery (Zomato/Swiggy)

---

### 🪑 Table Booking

* Strongly recommended
* Enhances customer experience and ratings

---

### 📣 Customer Acquisition

* Focus on:

  * Increasing reviews and votes
  * Social media presence
  * Online visibility

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 📂 Project Structure

```
Zomato-Data-Analysis/
│
├── data/
│   └── zomato.csv
│
├── notebooks/
│   └── Zomato-Data-Analysis.ipynb
│
├── images/
│   └── (visualizations)
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Future Scope

* Predict restaurant success using Machine Learning
* Perform sentiment analysis on customer reviews
* Build recommendation system for cuisines

---

## 🎯 Conclusion

This project demonstrates how data analysis can be used to make informed business decisions. By combining customer behavior, pricing trends, and service features, we can design a restaurant strategy that maximizes success probability in a competitive market.

---

## 👤 Author

**Aayushi Jaiswal**
BTech – Information Science & Engineering
Aspiring Data Analyst | Full Stack Developer

---

## ⭐ If you found this useful, consider giving it a star!
