# 🌐 Northwind 360: Global Sales & Shipping Pulse Dashboard

**▶️ Live Video Walkthrough:** [Click Here to Watch the Dashboard Explanation Video](https://drive.google.com/file/d/1NMcKH6Jbhki3coR_4cWbhyFPbx-uBRWS/view?usp=drive_link)

## 1. Short Description / Purpose
The Northwind 360 Dashboard is a visually engaging and highly analytical Power BI report designed to help users explore and track the financial and operational health of Northwind Traders. The dashboard focuses on highlighting macro-level KPIs, real-time Month-to-Date (MTD) pacing, Year-over-Year (SPLY) growth, and supply chain efficiency. This tool is intended for use by C-suite executives, sales managers, and operations teams who seek to uncover trends in product dependency, mitigate logistical risks, and make data-driven corporate strategies.

## 2. Tech Stack
The dashboard was built using the following tools and technologies:
* 📊 **Power BI Desktop** – Main data visualization platform used for end-to-end report creation and UI/UX design.
* 📂 **Power Query (M Language)** – Data transformation (ETL) layer used for cleaning raw data, handling missing values, and shaping database tables.
* 🧠 **DAX (Data Analysis Expressions)** – Used for engineered calculated measures, Time Intelligence functions (MTD, PMTD, SPLY), and complex business logic.
* 📝 **Data Modeling** – A highly optimized Star Schema architecture established among central fact tables (Orders) and dimension tables (Customers, Products, Dates) to enable seamless cross-filtering and rapid aggregation.
* 📁 **File Format** – `.pbix` for development/deployment and `.png` for dashboard previews.

## 3. Data Source
**Source:** Maven Analytics - Northwind Traders Dataset.
Data encompasses historical transactional records on over 800+ global orders, including granular details on pricing, discounts, freight costs, and shipping dates. It also includes comprehensive dimensional lookup data covering 90+ Customers, 70+ Products, Categories, and Shipping Vendors.

## 4. Features / Highlights

### Business Problem
As a global wholesaler, Northwind Traders relies heavily on an efficient supply chain and strong enterprise customer relationships to drive revenue. However, with operational data scattered across disparate database systems, tracking the exact correlation between sales growth and rising freight costs is a significant challenge. Key questions such as: *Are shipping expenses eating into our profit margins? Which product categories are lagging behind last month's pace? Which VIP clients are driving our Year-over-Year growth?* ... are difficult to answer quickly with raw, fragmented data.

### Goal of the Dashboard
To deliver an automated, interactive visual tool that:
* Enables leadership to monitor historical health and real-time sales pacing in a single app-like environment.
* Supports proactive decisions regarding vendor contract negotiations and VIP client management.
* Uncovers immediate trends in product category reliance, shipping cost variances, and true business growth by stripping away seasonality.

### Walkthrough of Key Visuals
* **Key KPIs (Top Row):** Persistent tracking of Total Revenue (1.27M), Total Orders (830), Average Freight Cost ($78.24), and Avg Shipping Days (8.49).
* **Executive Slicer Panel:** Interactive dropdowns let users instantly filter all visuals across the entire report by Year, Category, and Country.
* **Revenue vs. Freight Cost (Combo Chart):** Plots the Total Freight Cost line over Total Revenue bars to ensure shipping expenses aren't secretly outpacing sales growth.
* **Product Mix (Donut & Bar Charts):** Highlights the 80/20 rule, visually breaking down the dominance of categories like Beverages (21.16%) and Dairy (18.53%).
* **Real-Time Pacing (Gauge Chart):** An MTD vs. PMTD gauge provides an immediate visual indicator of current monthly revenue strictly against the exact same day last month.
* **Short-Term Category Variance (Horizontal Bar Chart):** Isolates exact product performance by showing the MTD minus PMTD revenue difference, acting as an early-warning system for lagging product lines (e.g., Beverages showing a -260K drop).
* **Seasonal Trend Comparison (Dual Line Chart):** Plots current Total Revenue directly against SPLY (Same Period Last Year) Revenue to visually prove true business growth.

### Business Impact & Insights
* **Sales Strategy Optimization:** Visualized the company's heavy reliance on the 'Beverages' category, signaling a need for targeted cross-selling campaigns for underperforming product lines.
* **VIP Account Retention:** Identified a small cluster of top-tier enterprise clients (e.g., SAVEA, ERNSH) driving the majority of YoY growth, allowing the sales team to prioritize VIP account management.
* **Logistical Risk Mitigation:** Exposed discrepancies in vendor performance by comparing freight costs vs. revenue, prompting a strategic review of shipping contracts (e.g., high volume vs. on-time delivery rates).
* **Operational Efficiency:** Replaced static, manual spreadsheet reporting with an "always-on" interactive environment, saving hours of weekly labor and enabling immediate, data-driven decisions.

## 5. Screenshots / Demos

**Page 1: Executive Overview**
*(Provides instant visibility into overall financial health, historical pacing, and global footprint.)*
![Executive Overview Dashboard](https://github.com/rohankhadye11/Northwind-360-Sales-Shipping-Pulse/blob/main/Snapshot%20of%20executive%20overview.png)

**Page 2: MTD Operations & Performance Tracking**
*(Acts as an operational pulse for real-time pacing and category variance.)*
![MTD Operations Dashboard](https://github.com/rohankhadye11/Northwind-360-Sales-Shipping-Pulse/blob/main/Snapshot%20of%20MTD%20Report.png)

**Page 3: Year-over-Year Growth & Category Variance**
*(Focuses on long-term strategic growth by stripping away seasonality and tracking client SPLY.)*
![SPLY Growth Dashboard](https://github.com/rohankhadye11/Northwind-360-Sales-Shipping-Pulse/blob/main/Snapshot%20of%20Same%20Period%20Last%20Year%20Report.png)
