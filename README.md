# 📊 Online Retail Executive Analytics Dashboard (Power BI)

![Power BI](https://shields.io)
![Power Query](https://shields.io)
![DAX](https://shields.io)

## 📌 Project Overview
An end-to-end **Executive Analytics & Customer Behavior Dashboard** built in Microsoft Power BI using the **Online Retail Dataset** (540,000+ transactional records). Designed with a modern **Dark Glassmorphism UI**, this interactive dashboard helps stakeholders track revenue performance, seasonal sales trends, geographic market dominance, customer segmentation, and peak shopping hours.

---

## 🖼️ Dashboard Preview

<img width="2000" height="1146" alt="image" src="https://github.com/user-attachments/assets/29ff1bbb-9ba8-4bb1-a826-c7ca8e9ba1f7" />


---

## 🎯 Key Performance Indicators (KPIs)

| Metric | Value | YoY Growth |
| :--- | :--- | :--- |
| **Total Revenue** | **$8.11M** | `+14.2% vs LY` |
| **Total Orders** | **17,012** | `+8.7% vs LY` |
| **Unique Customers** | **4,205** | `+11.4% vs LY` |
| **Average Order Value (AOV)** | **$476.79** | `+5.1% vs LY` |

---

## 🛠️ Data Cleaning & ETL (Power Query)
Raw retail transaction logs required extensive preprocessing before modeling:
1. **Removed Canceled Orders:** Filtered out invoices starting with `'C'` (credit/return transactions with negative quantities).
2. **Handled Missing Values:** Removed rows with null `CustomerID` and empty `Description` fields to ensure accurate customer-level segmentation.
3. **Filtered Invalid Entries:** Excluded zero or negative values in `Quantity` and `UnitPrice`, as well as non-product operational codes (`POST`, `M`, `D`, `BANK CHARGES`, `AMAZONFEE`).
4. **Feature Engineering:** Created `Total Sales` (`Quantity * UnitPrice`) and extracted `Month Name` and `Hour` from `InvoiceDate` for time-series and hourly peak analysis.

---

## 🧮 Key DAX Measures & Logic

```dax
Total Revenue = SUM('OnlineRetail'[Total Sales])

Total Orders = DISTINCTCOUNT('OnlineRetail'[InvoiceNo])

Unique Customers = DISTINCTCOUNT('OnlineRetail'[CustomerID])

Avg Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
```

* **Customer Segmentation:** Categorized customers into **Occasional (`65.12%`)**, **Frequent (`28.63%`)**, and **Wholesale (`6.25%`)** tiers based on order frequency and total spend.
* **Dynamic Peak Hour Highlighting:** Applied conditional formatting via DAX to highlight peak sales hours (**10:00 AM – 3:00 PM**).

---

## 💡 Key Business Insights
* **Market Concentration:** The **United Kingdom** generates the overwhelming majority of total revenue, followed by the **Netherlands**, **EIRE (Ireland)**, **Germany**, and **France**.
* **Top-Performing Products:** *Paper Craft, Little Birdie* (`$168K`) and *Regency Cakestand 3 Tier* (`$123K`) lead product revenue.
* **Seasonal Peak:** Sales surge significantly in **October and November**, driven by pre-holiday retail demand.
* **Peak Shopping Window:** Customer purchasing activity peaks consistently between **10:00 AM and 3:00 PM**, making it the optimal window for promotional campaigns and inventory readiness.
* **Revenue Drivers:** While **Occasional** buyers make up `65.12%` of the customer base, **Frequent (`28.63%`)** and **Wholesale (`6.25%`)** segments drive high repeat volume and bulk order value.

---

## 📂 Repository Structure
* `Online Retail Dashborad/sales_retail.pbix` – Complete Power BI Desktop report file with data model, DAX measures, and custom theme.
* `Online Retail Dashborad/sales_retail.pdf` – Exported static PDF version of the executive dashboard.
* `OnlineRetail.zip` – Compressed raw retail transaction dataset (`OnlineRetail.csv`).
* `dashboard_preview.png` – High-resolution preview image of the final dashboard.
* `README.md` – Project documentation and analytical summary.

---

## 🚀 How to Use
1. Download `sales_retail.pbix` from the `Online Retail Dashborad` folder.
2. Open it using **Microsoft Power BI Desktop**.
3. Use the top-right interactive slicers (**Year/Month**, **Country**, and **Product Category**) to filter KPIs and visuals dynamically.

---

### 👤 Author
**Shrey Anghan**  
*Data Analyst | Python & SQL Developer | Power BI*  
🔗 GitHub: [@anghanshrey](https://github.com)
📫 Connect with me on [LinkedIn](https://linkedin.com)
