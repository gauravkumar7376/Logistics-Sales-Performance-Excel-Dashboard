# Logistics & Sales Excel Dashboard

An interactive **Microsoft Excel dashboard** built from 10,000 e-commerce orders to track delivery performance, warehouse delays, customer ratings, and sales.

## 1. Project Overview

Analyze e-commerce logistics data in Excel to find where deliveries slow down, how delays affect customer ratings, and where shipping costs can be reduced.

## 2. Tools Used

- **Microsoft Excel** – Data cleaning, formulas, Pivot Tables, charts, and slicers
- **Gamma / PowerPoint** – Project report and presentation

## 3. What I Did

1. **Data Cleaning (Excel):** Imported `indian_ecommerce_logistics_data.csv`, checked for duplicates/blanks, and standardized dates, currency (₹), and text labels.
2. **Helper Columns:** Added `Month`, `Total Price`, `Shipping %`, and `On Time Count` using Excel formulas.
3. **Pivot Tables:** Built Pivot Tables on the `Analyse` sheet to summarize monthly trends, regional performance, shipping modes, ratings, and category costs.
4. **Excel Dashboard:** Created a single-page interactive dashboard with KPI cards, charts, a regional map, and Month, Region, and Category slicers.

## 4. Dashboard Preview

<!-- Replace with your GitHub image URL -->
<img width="838" height="576" alt="Screenshot 2026-12-28 220637" src="https://github.com/user-attachments/assets/613d1115-dbed-4d0e-b066-0edfec44a7a3" />


**Key Metrics**

| Metric | Value |
|---|---:|
| Total Orders | 10,000 |
| Average Rating | 4.1 |
| Avg Shipping Cost | ₹441.3 |
| Avg Order Value | ₹1,675.1 |
| On-Time Deliveries | 8,862 (88.62%) |
| Avg Dispatch Delay | 7.50 hrs |

## 5. Key Insights

- **Oct–Nov Drop:** On-time deliveries stay steady Jan–Sep but dip sharply in Oct–Nov.
- **Shipping Modes:** Standard is most reliable (93%), while Express (81%) and Same Day (67%) lag behind.
- **Delays Hurt Ratings:** Longer delivery delays directly lead to 1-star and 2-star reviews.
- **Regional Gaps:** North leads in sales, but South and North warehouses have the slowest dispatch times (~7.6–7.7 hrs).
- **Segments & Costs:** Consumer drives most sales (₹19.82M), and Apparel has the highest shipping cost share (~21%).

## 6. Recommendations

- Add extra staff and carrier capacity before Q4 to prevent the Oct–Nov dip.
- Tighten cutoff times or use local couriers to fix Same Day reliability (67%).
- Speed up dispatch workflows in South and North warehouses.
- Send proactive delay alerts to protect customer ratings.
- Negotiate better carrier rates or lighter packaging for Apparel (~21% shipping cost).

## 7. Project Files

| File | Description |
|---|---|
| `indian_ecommerce_logistics_data.csv` | Raw dataset (10,000 orders) |
| `Logistics & Sales Performance Analysis Excel Dashboard.xlsx` | Cleaned data, Pivot Tables, and interactive **Excel dashboard** |
| `Logistics & Sales Performance Analysis Report.pdf` | Project documentation |
| `Logistics & Sales Performance Analysis Presentation.pptx` | Final presentation |
| `LICENSE` | Project license |

## 8. How to Use

1. Download or clone this repository.
2. Open `Logistics & Sales Performance Analysis Excel Dashboard.xlsx` in Microsoft Excel.
3. Go to the `Dashboard` sheet and use the slicers to filter by Month, Region, or Category.
4. Check the PDF report and presentation for full insights.

---

**Skills:** Microsoft Excel | Excel Dashboard | Pivot Tables | Excel Formulas | Slicers | Data Cleaning
```[cite: 21, 22, 23, 24, 25]
