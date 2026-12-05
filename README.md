# Power BI Data Analytics | ShopNest Store Performance Report 📊

## 🖼 Dashboard Performance Preview

![ShopNest Dashboard Preview](PowerBI%20Dashboard.png)

---

## 📌 Project Overview

This repository hosts a Business Intelligence capstone project developed as part of the **Skillovilla Data Analytics curriculum**, analyzing multi-table e-commerce transactional datasets for **ShopNest** (`Nexusgoods` dataset). The dataset includes Portuguese-language product category names alongside regional state codes (such as `SP`), and the report examines historical sales performance, regional demand, payment behavior, and delivery delay patterns from **2016 to 2018**.

---

## 📂 Dataset Source & Template Setup Guide

### 1. Required Source Files
This report uses the **Nexusgoods E-Commerce dataset** provided via the **Skillovilla LMS**. Because `.pbit` templates store schema, queries, and visuals without embedded raw data, you will need the following **9 CSV files** locally to populate and refresh the template:

1. `Nexusgoods_orders_dataset.csv` *(loaded as query `Nexusgoods_orders_dataset (1)`)*
2. `Nexusgoods_order_items_dataset.csv`
3. `Nexusgoods_order_payments_dataset.csv`
4. `Nexusgoods_order_reviews_dataset.csv`
5. `Nexusgoods_customers_dataset.csv`
6. `Nexusgoods_products_dataset.csv`
7. `Nexusgoods_sellers_dataset.csv`
8. `Nexusgoods_geolocation_dataset.csv`
9. `product_category_name_translation.csv`

### 2. Steps to Open, Load Data & Refresh (`CAPESTONE PROJECT POWER BI.pbit`)
1. Download `CAPESTONE PROJECT POWER BI.pbit` from this repository and place the 9 source CSV files in a local folder.
2. Open `CAPESTONE PROJECT POWER BI.pbit` in **Power BI Desktop**. *(Note: This template does not use custom folder-path parameters; it connects directly to local CSV file paths defined in Power Query.)*
3. Go to **Home → Transform data → Data source settings**.
4. Select each listed CSV source, click **Change Source...**, and point it to the corresponding CSV file on your machine.
5. Click **Close & Apply**, then select **Home → Refresh** to load all tables and populate the visuals.

---

## 🗄 Data Model Architecture

The semantic model follows a **star-like relational schema** centered around order and line-item fact tables:

* **Core Fact Tables:**
  * `Nexusgoods_orders_dataset (1)` (`order_id` primary key): Order timestamps, customer mapping, and delivery status.
  * `Nexusgoods_order_items_dataset`: Line-item `price` and `freight_value`, linked many-to-one (`* : 1`) to `orders` via `order_id`, and many-to-one (`* : 1`) to `products` via `product_id`.
* **Supporting Fact / Bridge Tables:**
  * `Nexusgoods_order_payments_dataset`: Linked many-to-one (`* : 1`) to `orders` via `order_id` (`payment_type`, `payment_installments`, `payment_value`).
  * `Nexusgoods_order_reviews_dataset`: Linked many-to-one (`* : 1`) to `orders` via `order_id` (`review_score`, review timestamps).
* **Dimension Tables:**
  * `Nexusgoods_customers_dataset`: Linked one-to-many (`1 : *`) to `orders` via `customer_id` (`customer_city`, `customer_state`).
  * `Nexusgoods_products_dataset` & `product_category_name_translation`: Linked via `product_category_name` to map Portuguese category names to English (`product_category_name_english`).
  * `Nexusgoods_sellers_dataset` & `Nexusgoods_geolocation_dataset`: Geographic attributes for regional analysis.

---

## 📐 Metric Definitions, Currency & Key DAX Measures

* **Currency & Scope:** All monetary values (`$13.59M`, `$5.2M`, `$1.3M`) are reported in **USD ($)** and sum item-level prices across the full historical dataset (**2016–2018**) unless sliced interactively via `customer_state` or `order_year`.
* **Delayed Orders Definition:** An order is flagged as delayed (`1`) when its actual customer delivery timestamp exceeds the estimated delivery date.
* **Payment Share Basis:** Payment method percentages reflect **share of payment transaction count** (`COUNT` of `payment_type` records in `Nexusgoods_order_payments_dataset`).

### Key DAX Formulas

```dax
// 1. Total Item Sales (\$13.59M)
Total Sales = SUM(Nexusgoods_order_items_dataset[price])

// 2. Row-Level Calculated Column for Delivery Delays
is_delay_status = 
IF(
    'Nexusgoods_orders_dataset (1)'[order_delivered_customer_date] > 'Nexusgoods_orders_dataset (1)'[order_estimated_delivery_date],
    1,
    0
)

// 3. Delayed Order Count
Delayed Orders = SUM('Nexusgoods_orders_dataset (1)'[is_delay_status])
```

---

## 📈 Key Findings & Proposed Actions

| Analytical Area | Key Pattern Identified | Calculation / Filter Context | Proposed Business Action |
| :--- | :--- | :--- | :--- |
| **Regional Revenue** | **`SP` state** generated the highest sales at **$5.2M** (out of **$13.59M** total). | `Total Sales` grouped by `customer_state` across 2016–2018 (`All` years). | Prioritize regional fulfillment capacity and inventory staging near `SP` distribution hubs to protect core revenue. |
| **Delivery Bottlenecks** | **`bed_bath_table`** logged the highest volume of delayed orders at **4.3K delayed deliveries**. | Sum/count of `is_delay_status = 1` joined across `orders`, `order_items`, and `product_category_name_english`. | Audit carrier SLA timelines for bulky home-goods shipments and adjust estimated delivery windows for `bed_bath_table` SKUs. |
| **Category Performance** | **`health_beauty`** led individual product category sales at **$1.3M**. | `Total Sales` (`SUM(price)`) sliced by `product_category_name_english`. | Expand promotional bundles and stock depth for top-performing `health_beauty` items during Q2 peak demand. |
| **Payment Behavior** | **Credit cards** accounted for **75.24%** of all payment transactions. | Share of `payment_type` record count (`COUNT`) in `Nexusgoods_order_payments_dataset`. | Maintain seamless multi-installment credit card checkout flows while offering targeted incentives for alternative payment methods. |

---

## 🛠 Tech Stack & Skills Demonstrated

* **BI & Visualization:** Power BI Desktop (Interactive Slicers, Page Navigation Buttons, Custom Visuals)
* **Query & Modeling:** Power Query (M), Star-Schema Data Modeling, Relationship Cardinality
* **Analytics:** DAX (Aggregations, Conditional Calculated Columns, Context Filtering)
