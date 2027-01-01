## 📊 Superstore Sales Analysis Dashboard — Power BI (PR-1)

Subject: Power BI
Project: Practical Report 1 (PR-1)


#### 📌 Project Overview

This interactive Power BI dashboard analyzes the Sample Superstore Sales Dataset to uncover key business insights across product categories, regions, and customer segments (Consumer & Corporate). The project covers the complete Business Intelligence workflow—from data loading and cleaning in Power Query Editor to building formatted KPI cards, charts, slicers, filters, cross-filtering interactions, and a detailed order table.

#### 📂 Dataset Information

Dataset Name: Sample Superstore Sales Dataset

Source: Kaggle

Download Link: Superstore Dataset Final on Kaggle

Format: CSV / Excel (.xlsx)

Key Columns: Order_Date, Ship_Date, Ship_Mode, Segment, City, State, Region, Category, Sub category, Product Name, Sales, Quantity, Discount, Profit

#### 🛠️ Tools & Technologies Used

Microsoft Power BI Desktop (Data Visualization & Modeling)

Power Query Editor (ETL & Data Cleaning / M Code)

GitHub (Version Control & Documentation)

#### 📈 Key KPIs Summary (Dashboard Highlights)

Total Sales: 8.28M

Total Profit: 956.76K

Total Quantity Sold: 117K

Average Discount: 0.14

#### ✅ Project Tasks Completed (All 13 Tasks)

1. Data Connection & Transformation (Power Query Editor)

Task 1 (Connect to Data Source): Imported the Superstore dataset via Home → Get Data → Excel/CSV.

Task 2 (Explore Interface): Enabled Column Quality, Column Distribution, Column Profile, and Formula Bar (M Code) in the View tab.

Task 3 (Table Transformations — 8+ Applied Steps):

Renamed columns for better readability (e.g., Sub-Category → Sub category, Order Date → Order_Date, Ship Date → Ship_Date).

Corrected data types (Order_Date → Date, Sales/Discount/Profit → Decimal, Quantity → Whole Number).

Verified and handled null/blank values (Valid 100%, Empty 0%).

Filtered Segment to keep only Consumer and Corporate (removed Home Office).

Split Order ID by delimiter - to extract region/order codes.

Removed unnecessary columns (Row ID, Country, Postal Code).

2. Dashboard Creation & Formatting

Tasks 4 & 5 (Explore Panes): Identified numeric (Σ) vs text fields and visualization types.

Task 6 (KPI Cards): Created 4 KPI cards at the top of the report (Total Sales, Total Profit, Total Quantity, and Average Discount).

Task 7 (Bar Charts): Built 2 Clustered Bar Charts sorted descending with Data Labels enabled:

Total Revenue by Product Category

Total Profit by Region

Task 8 (Visual Formatting):

Applied brand color palette: Red (#CC0000) for primary and Charcoal (#4A4A4A) for secondary visuals.

Set clear titles and subtitle (FY 2024 · Consumer & Corporate Segments).

Formatted KPI values (28 pt, Bold, Charcoal) and removed unnecessary vertical gridlines.

3. Interactivity, Filtering & Layout

Task 9 (Slicers): Added 2 slicers (Region and Category) below the header for dynamic filtering.

Task 10 (Filter Panel):

Page-level filter: Ship_Mode filtered to Standard Class and Second Class.

Visual-level filter: Top 5 Sub category items by Sales applied on the bar chart.

Task 11 (Report Page Formatting):

Configured 16:9 canvas size (1280 × 720) with light grey background (#F5F5F5).

Enabled Snap to Grid and Gridlines.

Created 2 Report Pages:

Dashboard (Executive Overview)

Order_details (Detailed data table with Order_Date, Ship_Date, Category, Sub category, Region, Sales, Quantity, and Profit).

Task 12 (Theme): Applied a built-in professional Power BI theme.

Task 13 (Cross-Filtering): Configured Edit Interactions across charts, slicers, and KPI cards so clicking any visual dynamically filters the rest of the dashboard.

#### 🖼️ Dashboard 

Page 1: Sales Dashboard

Page 2: Order Details Table

Power Query Editor (Applied Steps)

#### 📁 Repository Structure

├── PR1_Power_BI.pbix         # Main Power BI Desktop file
├── dataset/                  # Superstore Sales CSV/Excel dataset
├── theme/                    # Power BI theme file (if exported)
├── screenshots/              # Dashboard & Power Query screenshots
└── README.md                 # Project documentation


🎥 Video Explanation : https://drive.google.com/file/d/19gi9OkMFDw5v4OUQ1iYRJGTc6RQdOk1q/view?usp=sharing

#### 👤 Author

Name: Archana
Course: Power BI — Red & White Skill Education
