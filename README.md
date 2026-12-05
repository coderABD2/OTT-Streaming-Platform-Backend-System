# 🎬 OTT Streaming Platform – Backend System

A database-driven **OTT Streaming Platform Backend System** built using **MySQL**. This project manages users, subscription plans, content, genres, watch history, and payments using SQL queries, stored procedures, functions, and views.

---

## 📌 Project Description

This project provides a database solution for an OTT streaming platform where users can subscribe to different plans, access available content, maintain watch history, and make payments. The system helps manage platform data efficiently while maintaining data integrity through primary keys, foreign keys, and unique constraints.

---

## 🚀 Key Features

- 👤 **User Management:**
  - Add new users using stored procedures.
  - Update and delete user details.
  - Fetch all registered users.
  - Check duplicate email addresses.
  - Count total registered users.

- 🎥 **Content Management:**
  - Add new movies and web series.
  - Update and delete content details.
  - Display content sorted by rating.
  - View high-rated content.
  - Find content released after a specific year.

- 📦 **Subscription Plan Management:**
  - Add new subscription plans.
  - Update existing plan details.
  - Count total available plans.
  - Prevent duplicate plan names.

- 🔗 **Subscription Management:**
  - Assign subscription plans to users.
  - Fetch user subscription details using joins.
  - Display active subscribers.
  - Count users per subscription plan.
  - Find plans having more than 10 users.
  - Check subscription status using a function.

- 📺 **Watch History Management:**
  - Add watch history using stored procedures.
  - Display users' watch history.
  - Count views for each content.
  - Find the most-watched content.
  - Display user and watched content details.

- 💳 **Payment Management:**
  - Record payments using stored procedures.
  - Fetch payment history.
  - Calculate total revenue.
  - Calculate revenue per subscription plan.
  - Find users who paid more than the average payment amount.

---

## 🛠️ Tech Stack & Database

- **Database:** MySQL
- **Database Tool:** MySQL Workbench
- **Query Language:** SQL
- **Database Concepts:** Primary Keys, Foreign Keys, Joins, Subqueries, Group By, Having, Order By
- **Advanced SQL:** Stored Procedures, Functions, Views, Aggregate Functions

---

## ⚙️ Database Tables

The project contains the following main tables:

1. 👤 `users`
2. 📦 `subscription_plans`
3. 🔗 `user_subscriptions`
4. 🎬 `content`
5. 🏷️ `genres`
6. 🔖 `content_genre`
7. 📺 `watch_history`
8. 💳 `payments`

---

## 📂 SQL Modules

- **Module 1:** 👤 User Management
- **Module 2:** 🎥 Content Management
- **Module 3:** 📦 Subscription Plan Management
- **Module 4:** 🔗 Subscription Management
- **Module 5:** 📺 Watch History Management
- **Module 6:** 💳 Payment Management

---

## 👁️ Database Views

- 🎬 `high_rated_content` – Displays high-rated content.
- 👤 `user_subscription_details` – Displays user and subscription details.
- 💰 `revenue_summary` – Displays revenue summary.

---

## ⚡ Stored Procedures

- 📝 `register_user`
- 🔗 `add_subscription`
- 📺 `add_watch_history`
- 💳 `record_payment`
- ❌ `cancel_subscription`

---

## 🧮 SQL Functions

- 💰 `get_total_revenue`
- 🔢 `count_user_subscriptions`
- ✅ `check_subscription_status`
- 👀 `get_total_views`

---

## 🔒 Data Integrity & Validation

- 🔑 Primary Key and Foreign Key constraints.
- 📧 Prevent duplicate email addresses.
- 📦 Prevent duplicate subscription plan names.
- 🔗 Maintain relationships between database tables.
- ✅ Validate data during database operations.

---

## ▶️ How to Run the Project

1. Install **MySQL Server** and **MySQL Workbench**.
2. Open MySQL Workbench and connect to your database.
3. Create a new SQL script.
4. Execute the database table creation queries.
5. Insert the required sample records.
6. Execute the SQL modules, views, stored procedures, and functions.
7. Run the queries to test the project functionality.

---

## 🎯 Project Objective

The main objective of this project is to understand and implement **Database Management System (DBMS)** concepts using MySQL. 
It demonstrates how SQL queries, joins, subqueries, stored procedures, functions, and 
views can be used to manage an OTT streaming platform database efficiently.

---
<img width="642" height="503" alt="Screenshot 2026-12-03 121640" src="https://github.com/user-attachments/assets/a561a92b-6e0d-462d-b45d-9919df02b83b" />
<img width="1042" height="317" alt="Screenshot 2026-12-03 121348" src="https://github.com/user-attachments/assets/ac99c726-c67a-4fac-9551-575bf334d657" />
<img width="551" height="506" alt="Screenshot 2026-12-03 121108" src="https://github.com/user-attachments/assets/70c80368-043a-4a52-a7ea-54ce4105f4fc" />
<img width="692" height="373" alt="Screenshot 2026-12-03 120932" src="https://github.com/user-attachments/assets/02ccda08-1ece-4e71-8b03-3843bf6cf586" />
<img width="983" height="305" alt="Screenshot 2026-12-03 121842" src="https://github.com/user-attachments/assets/b7dca9c9-4787-4a04-b1c5-3cf388173205" />
<img width="980" height="392" alt="Screenshot 2026-12-03 121815" src="https://github.com/user-attachments/assets/0909b8bd-726d-443e-bf4b-02ee3476a0c2" />
<img width="330" height="427" alt="Screenshot 2026-12-03 121743" src="https://github.com/user-attachments/assets/8a1ae9b0-b5dd-4014-b686-681bd9151eaf" />
