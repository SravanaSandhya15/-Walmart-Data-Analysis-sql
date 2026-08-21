# Walmart-Sales-Data-Analysis-sql

##  Purposes of the Project
This project contains SQL queries to analyze Walmart sales data, focusing on product performance, sales trends, and customer behavior.



##  Dataset Structure
The dataset consists of **1,000 rows and 17 columns**:


* **Columns :** `invoice_id`, `branch`, `city`, `customer_type`, `gender`, `product_line`, `unit_price`, `quantity`, `tax_5`, `total`, `date`, `time`, `payment`, `cogs`, `gross_margin_pct`, `gross_income`, `rating`


##  Project Approach

### 1. Data Wrangling 
* Built the `walmart` database structure and created the `sales` table with `NOT NULL` constraints to ensure zero missing/null values.

### 2. Feature Engineering 
* **`time_of_day`**: Categorizes sales into `Morning`, `Afternoon`, and `Evening`.
* **`day_name`**: Extracts the day of the week (`Mon`, `Tue`, `Wed`, etc.).
* **`month_name`**: Extracts the month (`Jan`, `Feb`, `Mar`).

### 3. Exploratory Data Analysis (EDA) 
* **Product Analysis :** Evaluated top-performing product lines and revenue drivers.
* **Sales Analysis :** Analyzed sales trends across time of day and peak months.
* **Customer Analysis :** Studied customer types, gender distribution, and rating patterns.
