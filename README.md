# 🛒 Blinkit Sales Analysis Dashboard (Power BI)

An interactive **Power BI dashboard** analyzing Blinkit grocery sales across outlets, locations, item categories, and fat content to uncover what drives revenue and where the business can grow.

![Blinkit Dashboard](images/Blinkit-Dashboard.png)

---

## 🎯 Business Objective

Blinkit sells thousands of grocery items through outlets of different sizes, types, and locations. This project answers questions such as:

- Which **outlet types, sizes, and locations** generate the most revenue?
- Which **item categories** and **fat content** segments sell best?
- How do **average sales and customer ratings** vary across outlets?
- How has performance changed by **outlet establishment year**?

---

## 📊 Dashboard Overview

**KPI cards:** Total Sales · Average Sales · Number of Items · Average Rating

**Visuals:**
- Fat Content split (Low Fat vs Regular) and Fat Content by Outlet Tier
- Sales by Item Type (16 categories)
- Outlet Establishment trend (by year)
- Outlet Size distribution (Small / Medium / High)
- Outlet Location Tier funnel (Tier 1 / 2 / 3)
- Outlet Type matrix (Total Sales, No. of Items, Avg Sales, Avg Rating, Item Visibility)

**Interactivity:**
- Filter panel: Outlet Location Type, Outlet Size, Item Type
- Metric toggle buttons to switch the Item Type chart between Total Sales, Avg Sales, No. of Items, and Avg Rating

---

## 📈 Key Results

| KPI | Value |
|---|---|
| Total Sales | $1.20M |
| Average Sales per Item | $141 |
| Number of Items | 8,523 |
| Average Rating | 3.96 |

---

## 💡 Key Insights

- **Supermarket Type 1 dominates**: $787.55K in sales (about 65% of total) from 5,577 items, far ahead of the other outlet types.
- **Average sales per item are nearly identical (~$140) across all outlet types.** Revenue differences come from volume (number of items sold), not price or item value.
- **Low Fat items outsell Regular**: $776.32K vs $425.36K (about 65% vs 35%).
- **Top categories:** Fruits & Vegetables and Snack Foods lead at about $0.18M each, followed by Household and Frozen Foods.
- **Tier 3 cities lead** with $472.13K in sales, ahead of Tier 2 ($393.15K) and Tier 1 ($336.40K).
- **Medium-sized outlets** contribute the most revenue ($507.90K), followed by Small ($444.79K) and High ($248.99K).
- **Outlet establishment:** outlets established in 2018 show the highest sales ($205K), a clear outlier against a steady ~$130K for most other years.
- **Ratings are consistent (about 4) across outlet types.** Grocery Stores show higher item visibility (0.10 vs 0.06) but much lower sales, so visibility alone doesn't drive revenue.

---

## 🗂️ Dataset

**File:** `BlinkIT_Grocery_Data.xlsx` (8,523 rows × 12 columns)

| Column | Description |
|---|---|
| Item Identifier | Unique product ID |
| Item Type | Product category (Dairy, Snack Foods, Meat, etc.) |
| Item Fat Content | Low Fat / Regular |
| Item Weight | Product weight |
| Item Visibility | Share of display area allocated to the item |
| Outlet Identifier | Unique outlet ID |
| Outlet Establishment Year | Year the outlet was established (2011-2022) |
| Outlet Size | Small / Medium / High |
| Outlet Location Type | Tier 1 / Tier 2 / Tier 3 |
| Outlet Type | Grocery Store, Supermarket Type 1/2/3 |
| Sales | Sales amount |
| Rating | Customer rating (1-5) |

### 🧹 Data Cleaning
- Standardized inconsistent **Item Fat Content** labels (`LF`, `low fat`, `reg`, `Low Fat`, `Regular`) into two clean categories: **Low Fat** and **Regular**
- Verified data types and column formats before modeling

> **Note:** `Item Weight` has missing values (about 1,460 rows), which do not affect the sales KPIs shown in this dashboard.

---

## 🧮 DAX Measures

```DAX
Total Sales = SUM(Blinkit[Sales])
Avg Sales   = AVERAGE(Blinkit[Sales])
No of Items = COUNT(Blinkit[Item Identifier])
Avg Rating  = AVERAGE(Blinkit[Rating])
```

> Update the table and column names to match your model.

---

## 🛠️ Tech Stack

- **Power BI Desktop**: visuals, bookmarks, filters, interactivity
- **DAX**: KPI measures
- **Power Query**: data cleaning and transformation
- **Excel**: source data

---

## 📁 Repository Structure

```
├── Blinkit_project.pbix
├── data/
│   └── BlinkIT_Grocery_Data.xlsx
├── images/
│   └── Blinkit-Dashboard.png
└── README.md
```

---

## ▶️ How to Use

1. Clone or download this repository.
2. Open `Blinkit_project.pbix` in **Power BI Desktop**.
3. If prompted, point the data source to `data/BlinkIT_Grocery_Data.xlsx`.
4. Use the filter panel and metric buttons to explore the data.

---

## 🚀 Future Improvements

- Add year-over-year and month-over-month trend analysis
- Add profit and margin metrics
- Add top and bottom N items per outlet
- Publish to Power BI Service with scheduled refresh

---

## 👤 Author

**Pratik Divekar**
📍 Pune, India
🔗 💻 [GitHub](https://github.com/PratikDivekar4211)

⭐ If you found this project useful, consider giving it a star!# Blinkit-Sales-Analysis-Dashboard
Interactive Power BI dashboard analyzing Blinkit grocery sales by outlet type, size, location, item category, and fat content, with KPI cards, slicers, and dynamic metric toggles.
