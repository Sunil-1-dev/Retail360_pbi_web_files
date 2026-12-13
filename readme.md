# Retail360 – Interactive Retail Analytics Dashboard

An end-to-end retail analytics project developed initially in **Microsoft Power BI** and later converted into a web-based dashboard using **HTML, CSS, and JavaScript** for browser accessibility and deployment.

---

## Project Overview

Retail360 is an interactive retail analytics dashboard designed to explore sales performance, product trends, customer behavior, store performance, returns, and inventory management.

The project started as a Power BI dashboard, where I worked on data modeling, DAX calculations, interactive visualizations, custom tooltips, and drill-through pages.

After developing the Power BI solution, I started converting the dashboard into a web-based application to make it accessible through a browser and prepare it for web deployment.

The goal is to maintain the analytical functionality and visual experience of the original Power BI dashboard while making the solution accessible beyond Power BI Desktop.

---

## Project Development Journey

### Phase 1 – Power BI Dashboard Development

The initial dashboard was developed using Microsoft Power BI.

Key development activities included:

- Importing and transforming Excel data.
- Building relationships between multiple tables.
- Creating a data model for retail analysis.
- Developing DAX measures for business KPIs.
- Designing interactive charts, cards, and slicers.
- Implementing custom report-page tooltips.
- Creating drill-through pages for detailed analysis.
- Designing sidebar navigation for a consistent user experience.
- Applying formatting and layout improvements to create a professional dashboard.

### Phase 2 – Web Dashboard Conversion

After building the Power BI dashboard, I began converting it into a web-based dashboard.

The purpose of this phase is to:

- Recreate the Power BI dashboard experience in a browser.
- Make the dashboard accessible without requiring Power BI Desktop.
- Provide a foundation for web deployment.
- Implement interactive charts and filters using web technologies.
- Support Excel-based data loading.
- Align the web dashboard's calculations with the original Power BI report.

**Development status:** The web version is under development. Data mapping, calculation validation, and feature parity with the original Power BI dashboard are ongoing.

---

## Dashboard Pages

The project is organized into four analytical sections.

### 1. Executive Overview

Provides a high-level summary of overall retail business performance.

Key analytical areas:

- Net Sales
- Gross Profit
- Margin Percentage
- Units Sold
- Sales performance over time
- Current-year versus previous-year comparisons
- Regional sales performance
- Category-level sales contribution

### 2. Product & Sales

Focuses on product performance, sales trends, and profitability.

Key analytical areas:

- Top 10 products by Net Sales
- Sales by product category
- Discount and margin analysis by subcategory
- Store sales performance
- Product-level performance comparisons

### 3. Customer & Store

Provides insights into customer activity and store performance.

Key analytical areas:

- Customer analysis
- Store-level sales performance
- Customer and store comparisons
- Sales distribution across locations
- Store performance indicators

### 4. Returns & Inventory

Focuses on product returns and inventory management.

Key analytical areas:

- Return analysis
- Inventory value
- Below-reorder stock analysis
- Stock availability
- Inventory performance
- Lead-time analysis

---

## Power BI Features Implemented

The original Power BI dashboard includes interactive functionality beyond standard charts and visualizations.

| Feature | Description |
|---|---|
| DAX Measures | Custom calculations for business KPIs and performance metrics |
| Drill-through | Navigate from summary visuals to detailed report pages using selected data |
| Report Page Tooltips | Display additional contextual information when hovering over visuals |
| Page Navigation | Sidebar buttons for navigating between dashboard pages |
| Interactive Slicers | Filter reports by dimensions such as year, region, and category |
| Data Modeling | Relationships between multiple retail data tables |
| Time Intelligence | Year-over-year and month-over-month performance analysis |

---

## Key Business Metrics

The dashboard explores important retail performance indicators, including:

| Metric | Description |
|---|---|
| Net Sales | Revenue after discounts |
| Gross Profit | Net Sales minus Cost Amount |
| Margin % | Gross Profit divided by Net Sales |
| Average Order Value | Net Sales divided by distinct orders |
| Units Sold | Total quantity of products sold |
| Sales YoY % | Year-over-year sales growth |
| Sales MoM % | Month-over-month sales growth |
| Net Sales YTD | Year-to-date net sales |
| Inventory Value | Value of inventory based on the selected snapshot |
| Below Reorder SKUs | Products whose available quantity is below the reorder level |

---

## Dataset Information

The project uses an Excel-based retail practice dataset containing multiple related tables.

The dataset is synthetic and intended for learning, portfolio development, and analytical practice. It does not represent actual company transactions.

### Dataset Tables

| Table | Description |
|---|---|
| Orders | Order-level information |
| OrderLines | Individual products and quantities within orders |
| Customers | Customer information |
| Products | Product details and categories |
| Stores | Store information |
| Returns | Product return records |
| Inventory | Inventory snapshots and stock information |
| Targets | Sales targets |
| START_HERE | Dataset documentation |

### Dataset Overview

- 22,000 Orders
- 40,881 OrderLines
- 5,000 Customers
- 200 Products
- 16 Stores
- 2,214 Returns
- 35,200 Inventory records
- 700 Sales Target records

**Date coverage:** January 2024 – November 2026.

**Data source:** Retail360 practice dataset provided as an Excel workbook.

---

## Technology Stack

### Power BI Development

- Microsoft Power BI Desktop
- Power Query
- DAX
- Data Modeling
- Interactive Visualizations

### Web Development

- HTML5
- CSS3
- JavaScript
- Chart.js
- SheetJS (xlsx.js)
- Visual Studio Code
- Live Server

---

## Project Structure

```text
Retail360/
│
├── index.html
├── style.css
├── README.md
│
└── data/
    └── Retail360_Dataset.xlsx

```

---


## How to Access the Dashboard

### Live Dashboard

The Retail360 dashboard is deployed on Vercel. You can access the interactive web application directly without installing anything or manually uploading the dataset.

**Live Demo:** [https://retail360-beta.vercel.app](https://retail360-beta.vercel.app)

### Run Locally

If you want to explore or modify the project locally:

1. Clone the repository:

   ```bash
   git clone https://github.com/Sunil-1-dev/Retail360_pbi_web_files.git
   ```

2. Open the project folder in Visual Studio Code.

3. Install the **Live Server** extension.

4. Open `index.html`, right-click, and select **Open with Live Server**.

5. The dashboard automatically loads the Excel dataset from the `data/` folder.

**Note:** Manual Excel upload is also available as an alternative.


---

## Project Objectives

The main objectives of this project are:

1. Develop an interactive retail analytics dashboard using Power BI.
2. Apply data modeling and DAX to solve practical business analysis problems.
3. Implement advanced Power BI features such as tooltips and drill-through.
4. Analyze sales, products, customers, stores, returns, and inventory.
5. Convert the Power BI dashboard into a web-based application.
6. Explore ways to make interactive analytics accessible through web deployment.
7. Validate web-based calculations against the original Power BI report.

---

## Current Development Status

| Component | Status |
|---|---|
| Power BI dashboard | Developed |
| Four analytical report pages | Developed |
| DAX measures | Developed |
| Report page tooltips | Implemented |
| Drill-through pages | Implemented |
| Sidebar navigation in Power BI | Implemented |
| Web dashboard layout | Developed |
| Excel data integration | In progress |
| Power BI and web calculation validation | In progress |
| Web deployment | Planned |

---

## Future Improvements

- Complete accurate mapping of all nine Excel sheets.
- Align web calculations with Power BI DAX measures.
- Improve interactive filtering across all dashboard pages.
- Recreate the original Power BI tooltip experience in the web version.
- Implement detailed drill-through-style navigation in the web version.
- Improve responsive design for different screen sizes.
- Optimize dashboard performance.
- Deploy the completed dashboard to a public web hosting platform.

---

## Learning Outcomes

Through this project, I am gaining practical experience in:

- Data cleaning and transformation.
- Relational data modeling.
- DAX calculations and business metrics.
- Power BI dashboard development.
- Interactive reporting and data exploration.
- Front-end web development.
- Excel data integration using JavaScript.
- Converting BI reports into browser-based applications.
- Preparing analytical projects for web deployment.

---

## Author

**Sunil Khadka**

Data Analyst | Power BI | SQL | Python | Data Visualization | AI | ML

---

## Acknowledgement

This project was developed as a practical portfolio project to strengthen my skills in business intelligence, data analytics, and web development.

The Retail360 dataset is synthetic and used for educational and demonstration purposes.

---

**If you find this project interesting, feel free to explore the repository and follow its development.**
