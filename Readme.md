
---

# 🛒 E-Commerce Analytics Database Platform

[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Database](https://img.shields.io/badge/Design-Complete-success?style=for-the-badge)](https://github.com/)
[![Analytics](https://img.shields.io/badge/Analytics-RFM%20|%20Cohort%20|%20Market%20Basket-blue?style=for-the-badge)](#)

A **production-ready SQL database system** for e-commerce businesses. This project goes beyond simple data storage—it's a complete analytics engine designed to transform raw transactional data into powerful business insights. Perfect for data analysts, database designers, and e-commerce professionals.

## ✨ What Makes This Project Special?

This isn't just a bunch of tables. It's a **self-contained analytical ecosystem** that helps answer critical business questions:

*   👑 **Who are my VIP customers?** (RFM Analysis)
*   📉 **Which products are gathering dust?** (Inventory Turnover)
*   🤝 **What items are frequently bought together?** (Market Basket Analysis)
*   📈 **How many customers come back after their first purchase?** (Cohort Analysis)
*   ⚠️ **What stock needs reordering *right now*?** (Automated Alerts)

## 🏗️ Project Architecture

The database is structured into three core layers:

1.  **Operational Layer:** Core tables (`users`, `products`, `orders`) to run the day-to-day business.
2.  **Inventory & Supplier Layer:** Manages stock (`inventory`) and vendor relationships (`suppliers`).
3.  **Analytics Layer:** Pre-built **Views, Stored Procedures, and complex queries** that turn raw data into insights.

### 📁 Database Schema (12 Key Tables)

<details>
<summary><b>Click to expand the table structure</b></summary>
<br>

| Category | Table Name | Purpose |
| :--- | :--- | :--- |
| **👥 Customers** | `users` | Customer profiles and authentication |
| | `user_addresses` | Shipping and billing addresses |
| **📦 Products** | `categories` | Hierarchical product categories |
| | `products` | Core product catalog with pricing |
| | `inventory` | Real-time stock levels and reorder points |
| | `suppliers` & `product_suppliers` | Vendor management and product sourcing |
| **🛒 Orders** | `orders` | Order headers with status and totals |
| | `order_items` | Individual line items for each order |
| **💬 Engagement** | `product_reviews` | Customer ratings and feedback |
| | `shopping_cart` | Abandoned cart tracking |
| **📜 Audit** | `audit_log` | JSON-based change history for critical tables |

</details>

## 🚀 Features & Capabilities

### 1.  **Data Integrity First**
    *   **Referential integrity** (`FOREIGN KEY`) prevents orphaned data.
    *   **Check constraints** ensure valid data (e.g., positive prices, ratings 1-5).
    *   **Automated audit logging** tracks who changed what and when using `JSON`.

### 2.  **Automated Intelligence (Triggers)**
    *   **`before_order_items_insert`**: Automatically calculates `total_price` based on quantity, price, and discount.
    *   **`after_order_insert`**: Instantly updates reserved inventory when an order is placed.
    *   **`users_update_audit`**: Logs any changes to user profiles for security.

### 3.  **Advanced Business Analytics**
This is the heart of the project. It uses advanced SQL techniques like **Window Functions**, **CTEs**, and **Subqueries** to deliver:

    *   **🏆 RFM Analysis:** Segments customers into groups like "Champions," "Loyal," "At Risk," and "Lost" based on their purchase history.
    *   **📊 Cohort Retention Analysis:** Tracks how well you retain customers over time, month-by-month.
    *   **🛒 Market Basket Analysis:** Uncovers product associations (e.g., "Customers who bought a laptop also bought a mouse") to power recommendation engines.
    *   **📦 Inventory Turnover:** Calculates how fast inventory sells and flags items as "High/Medium/Low Demand."
    *   **📈 Moving Averages & Trends:** Calculates 7-day and 30-day revenue averages to smooth out daily fluctuations and spot trends.

### 4.  **Ready-to-Use Reports (Stored Procedures & Views)**
    *   **`GetMonthlySalesReport(p_year, p_month)`**: Generates a complete daily sales breakdown.
    *   **`sp_low_stock_alert(threshold)`**: Returns a list of products that need reordering, including preferred supplier info.
    *   **`customer_lifetime_value` (View)**: See every customer's total orders, value, and average order value at a glance.
    *   **`inventory_status` (View)**: A live dashboard showing available stock, stock alerts ("Reorder Now"), and days since last restock.
    *   **`product_performance` (View)**: Combines sales data, current stock, and average rating for every product.

## 💻 Getting Started in 2 Minutes

Follow these steps to get the database running on your local machine.

### Prerequisites
*   MySQL 8.0+ or MariaDB 10.5+
*   A SQL client (like MySQL Workbench, DBeaver, or the command line)

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/Rayapureddyhemasundhar/E-Commerce-Analytics-Database.git
    cd E-Commerce-Analytics-Database
    ```

2.  **Run the SQL script**
    *   **Option A: Using MySQL Workbench**
        *   Open MySQL Workbench and connect to your server.
        *   Navigate to `File` -> `Open SQL Script` and select the `ECommerce_Analytics_SQL_Platform.sql` file.
        *   Click the lightning bolt ⚡ to execute the entire script.
    *   **Option B: Using Command Line**
        ```bash
        mysql -u your_username -p < ECommerce_Analytics_SQL_Platform.sql
        ```
        *(You will be prompted for your password)*

3.  **Verify the Installation**
    ```sql
    USE ecommerce_analytics;
    SHOW TABLES;
    SELECT 'Installation Successful!' as Status;
    ```

    You should see all 12 tables listed.

## 🔍 Sample Queries to Try

Once installed, run these queries in your SQL client to see the analytics in action:

```sql
-- 1. Find your "Champions" (Best Customers)
SELECT customer_name, total_spent, order_count, customer_segment
FROM rfm_analysis -- This uses the RFM logic
WHERE customer_segment = 'Champions'
ORDER BY total_spent DESC;

-- 2. See what products are often bought together
SELECT product_1, product_2, times_bought_together
FROM product_affinity_analysis
LIMIT 10;

-- 3. Check current stock alerts
SELECT product_name, available_quantity, stock_alert
FROM inventory_status
WHERE stock_alert != 'Sufficient Stock';

-- 4. Run the low stock report procedure (threshold = 15 units)
CALL sp_low_stock_alert(15);

-- 5. View the executive dashboard snapshot
SELECT * FROM executive_dashboard;
```

## 📊 Business Value Summary

| For This Persona... | This Database Provides... |
| :--- | :--- |
| **Business Owner** | An executive dashboard with revenue, orders, AOV, and customer count. |
| **Marketing Manager** | Customer segments (VIP, At Risk) and cohort data to target campaigns. |
| **Sales Analyst** | Top product lists, category performance, and market basket insights. |
| **Inventory Manager** | Automated low stock alerts, turnover rates, and supplier information. |
| **Data Analyst** | A robust, well-documented schema and complex SQL queries to learn from. |

## 🛠️ Built With Advanced SQL

*   **Window Functions:** `NTILE` (for RFM), `LAG` (for MoM growth), `AVG OVER` (for moving averages).
*   **Common Table Expressions (CTEs):** Used to break down complex analytics like RFM and Cohort Analysis into readable steps.
*   **Stored Procedures & Triggers:** For automation and reusability.
*   **Views:** To simplify complex joins for end-users.

## 🤝 Contributing & Feedback

This project is open for suggestions and improvements! Feel free to:
*   **Fork** the repository and experiment.
*   **Open an issue** to report a bug or propose a new feature.
*   **Submit a Pull Request** with your enhancements.

## 📄 License

This project is available for educational and professional use. Please refer to the repository's license file (if added) for more details.

---

**⭐ If you find this project useful, please consider giving it a star on GitHub! It helps others discover it.**

*Happy Analyzing!* 📊✨