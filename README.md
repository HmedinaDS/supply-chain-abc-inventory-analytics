# 📦 Supply Chain Analytics: ABC Inventory Segmentation & ROP Control

## 📌 Business Overview
This project provides an end-to-end Data Analytics solution for supply chain management. It addresses two critical operational challenges:
1. **Strategic Product Classification (ABC Analysis):** Segmenting SKUs by revenue contribution following the 80/20 Pareto principle.
2. **Inventory Optimization (Reorder Point & Safety Stock):** Establishing automated threshold levels to prevent stockouts and minimize holding costs across +3,800 SKUs.

---

## 📊 Interactive Dashboards (Looker Studio)

### 1. Strategic Sales Revenue & ABC Classification
* **Class A Items:** Account for **79.44%** of total revenue.
* **Class B & C Items:** Represent the remaining 20.56% of sales volume.

![ABC Analysis](docs/page1_abc_analysis.png)

### 2. Operational Inventory & Reorder Thresholds
* Visualizing critical **Reorder Points (ROP)** and **Safety Stock (SS)** levels per managed product.

![ROP Control](docs/page2_rop_control.png)

---
## 🛠️ Tools & Tech Stack
* **ETL & Data Processing:** KNIME Analytics Platform (`.knwf` file included in `/knime`).
* **Data Analysis & Scripting:** R / Python (Pandas, Data Wrangling).
* **Business Intelligence:** Google Looker Studio.

---

## 🚀 How to Replicate
1. Download or clone this repository.
2. Import the `knime/supply_chain_pipeline.knwf` file into KNIME Analytics Platform.
3. Run the workflow to process raw inventory inputs into the clean datasets stored in `/data`.
4. Connect the output CSVs to Looker Studio.

## 📊 Interactive Dashboards & Live Report

* **Live Report:** 🔗 [Open Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/3de5a7da-6e29-4afa-98d9-4972ebf43ed7)

---

### Page 1: Strategic Sales Revenue & ABC Classification
* Focuses on revenue concentration using the Pareto Principle (80/20 rule).
* **Class A Items:** Account for **79.44%** of total revenue across 38 core subcategories.

[![ABC Analysis](docs/page1_abc_analysis.png)]((https://datastudio.google.com/reporting/3de5a7da-6e29-4afa-98d9-4972ebf43ed7))

---

### Page 2: Operational Inventory & Reorder Thresholds
* Focuses on inventory optimization across +3,800 SKUs.
* Visualizes **Reorder Points (ROP)**, **Safety Stock (SS)**, and daily sales metrics.
