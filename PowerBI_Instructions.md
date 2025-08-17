# Sales Dashboard Creation Guide - Tableau & Power BI

## 📁 Dataset Ready
**File**: `Superstore_Sales_BI_Ready.csv`
- 1,000 sales records
- Optimized columns: Order Date, Region, Category, Sales, Profit, Month-Year, Month, Year, Quarter

---

## 🔵 POWER BI Instructions

### Step 1: Import Data
1. Open Power BI Desktop
2. Click "Get Data" → "Text/CSV"
3. Select `Superstore_Sales_BI_Ready.csv`
4. Click "Load"

### Step 2: Create Visuals
**Visual 1 - Line Chart (Sales Over Time)**
- Drag `Month-Year` to X-axis
- Drag `Sales` to Y-axis
- Visual Type: Line Chart
- Title: "Sales Over Time"

**Visual 2 - Bar Chart (Sales by Region)**
- Drag `Region` to X-axis
- Drag `Sales` to Y-axis
- Visual Type: Clustered Column Chart
- Title: "Sales by Region"

**Visual 3 - Donut Chart (Sales by Category)**
- Drag `Category` to Legend
- Drag `Sales` to Values
- Visual Type: Donut Chart
- Title: "Sales by Category"

### Step 3: Add Filters
- Add `Region` slicer (Dropdown)
- Add `Category` slicer (Dropdown)

### Step 4: Format & Export
- Apply professional theme
- Export as PDF: File → Export → Export to PDF

---
## 📊 Expected Insights (from your data)
1. **East region leads** with 26.0% of total revenue
2. **Technology category** dominates with 45.5% of sales
3. **Q2 shows peak performance** seasonally
4. **Office Supplies** most profitable (20.1% margin)