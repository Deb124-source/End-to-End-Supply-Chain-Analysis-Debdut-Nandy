# Supply Chain Intelligence | End-to-End Power BI Analytics Dashboard

An interactive, multi-page Business Intelligence solution built with **Microsoft Power BI** to analyse supply chain operations, monitor business performance, and generate actionable insights across inventory, logistics, procurement, suppliers, and transportation costs.

The project transforms structured supply chain data into an integrated analytical dashboard, enabling business stakeholders to monitor operational KPIs, identify inefficiencies, and make data-driven decisions.

---

## A Dashboard image (1 of 5)

<img src="dashboards/WhatsApp Image 2026-12-31 at 11.46.35 AM (4).jpeg" width="200">

## Project Overview

Supply chain operations involve multiple interconnected business processes, from procurement and inventory management to shipment tracking and transportation.

Monitoring these activities independently makes it difficult to identify operational bottlenecks and understand their impact on overall business performance.

**Supply Chain Intelligence** addresses this challenge through a five-page interactive Power BI dashboard that brings key operational metrics and business insights into a unified reporting environment.

### Project Objectives

- Monitor overall business and supply chain performance.
- Analyse inventory levels and identify replenishment requirements.
- Evaluate shipment reliability and delivery efficiency.
- Compare supplier performance, procurement costs, and product quality.
- Analyse transportation expenditure and logistics efficiency.
- Support informed operational and strategic decision-making.

---

## Dashboard Architecture

The dashboard consists of five interconnected analytical pages.

### 01. Executive Overview & Business Performance

Provides a high-level overview of business operations and overall performance.

**Key Analysis:**
- Total Revenue
- Total Orders
- Total Shipping Cost
- Average Order Value
- Monthly Revenue Trends
- Orders by Customer Type
- Shipment Status Distribution
- Revenue by Destination Region

### 02. Inventory & Warehouse Analytics

Focuses on inventory monitoring, stock distribution, and warehouse operations.

**Key Analysis:**
- Closing Stock
- Units Received
- Units Sold
- Stock at Risk
- Monthly Inventory Trends
- Stock Distribution by Product Category
- Warehouse Capacity Utilisation
- Inventory Replenishment Alerts
- Inventory Stock Health Distribution

### 03. Delivery Performance Analytics

Evaluates shipping reliability and delivery efficiency across different regions and shipping methods.

**Key Analysis:**
- Total Shipments
- On-Time Delivery Percentage
- Delayed Shipments
- Average Delivery Days
- Monthly Delivery Performance
- Delivery Status Distribution
- Shipping Method Performance
- Regional On-Time Performance
- Average Delivery Delay Analysis
- Shipment Tracking Details

### 04. Supplier Performance Analytics

Analyses supplier reliability, procurement activities, product quality, and supplier-related operational performance.

**Key Analysis:**
- Total Suppliers
- Total Purchase Orders
- Supplier On-Time Delivery
- Supplier Defect Rate
- Supplier Rating Comparison
- Supplier Distribution by Region
- Monthly Procurement Spending
- Supplier Quality Analysis
- Average Supplier Lead Time
- Supplier Procurement Details

### 05. Logistics Cost & Efficiency

Examines transportation expenditure and identifies opportunities for logistics cost optimisation.

**Key Analysis:**
- Total Shipping Expenditure
- Average Cost per Shipment
- Total Shipments
- Average Delivery Time
- Monthly Shipping Expenditure
- Shipping Cost Distribution by Method
- Regional Transportation Cost
- Average Shipping Cost by Method
- Shipping Cost vs Delivery Time
- Transportation Cost Details

---

## Tech Stack & Tools

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and data visualisation |
| Power Query | Data transformation and preparation |
| DAX | Calculated measures and analytical KPIs |
| Data Modelling | Relationships between business entities |
| CSV | Structured source data |
| Git & GitHub | Version control and project documentation |

---

## Data Modelling

The project uses a relational data model to connect different supply chain business entities.

**Core data tables:**

- Orders
- OrderLines
- Products
- Customers
- Warehouses
- InventorySnapshots
- Shipments
- Suppliers
- PurchaseOrders

Relationships between these tables enable cross-functional analysis of business performance, inventory, procurement, and logistics.

---

## Key Technical Implementations

### 1. DAX Measures

Developed analytical measures to calculate business KPIs, including:

- Total Revenue
- Average Order Value
- Total Shipping Cost
- On-Time Delivery Percentage
- Average Delivery Days
- Supplier Defect Rate
- Procurement Cost
- Average Actual Lead Time
- Cost per Shipment

### 2. Interactive Data Visualisation

Implemented multiple Power BI visual types:

- KPI Cards
- Line Charts
- Clustered Bar Charts
- Clustered Column Charts
- Donut Charts
- Scatter Charts
- Detailed Data Tables

### 3. Conditional Formatting

Used conditional formatting to highlight important operational indicators, including inventory risk, delivery status, supplier quality, and procurement performance.

### 4. Interactive Filtering

Designed slicers to allow users to explore data across different dimensions, including:

- Date
- Region
- Product Category
- Customer Type
- Shipping Method
- Shipment Status
- Supplier

---

## Business Value

The dashboard is designed to support business stakeholders in:

- Identifying inventory replenishment requirements.
- Monitoring delivery delays and shipment reliability.
- Comparing supplier quality and procurement performance.
- Understanding regional transportation expenditure.
- Evaluating shipping methods based on cost and delivery efficiency.
- Identifying operational patterns through historical trends.

Rather than presenting isolated metrics, the dashboard connects different supply chain functions to provide a broader view of operational performance.

---

## Project Structure

```text
Supply-Chain-Intelligence/
│
├── supply-chain-dataset/
│   ├── Orders.csv
│   ├── OrderLines.csv
│   ├── Products.csv
│   ├── Customers.csv
│   ├── Warehouses.csv
│   ├── InventorySnapshots.csv
│   ├── Shipments.csv
│   ├── Suppliers.csv
│   └── PurchaseOrders.csv
│
│__
└── Supply_Chain_Intelligence.pbix
│
├── dashboards/
│   ├── executive_overview.png
│   ├── inventory_analytics.png
│   ├── delivery_performance.png
│   ├── supplier_performance.png
│   └── logistics_efficiency.png
│
└── README.md
```

*Adjust the file names and folder structure to match the actual repository.*

---

## Learning Outcomes

Through this project, I explored and implemented:

- End-to-end Business Intelligence workflow development.
- Relational data modelling in Power BI.
- Advanced DAX calculations and KPI development.
- Operational and supply chain performance analysis.
- Interactive dashboard design.
- Data-driven business problem-solving.
- Translating business requirements into analytical solutions.

---

## Future Improvements

- Integration of real-time shipment tracking data.
- Predictive inventory demand forecasting.
- Supplier risk scoring and classification.
- Advanced logistics cost optimisation.
- Automated dashboard refresh and reporting.
- Integration with cloud-based data pipelines.

---

## Author

**Debdut Nandy**

Aspiring Machine Learning Engineer | Data Analyst

---

## Project Status

**Status:** Dashboard Development Completed — Final Validation and Documentation

**Platform:** Microsoft Power BI Desktop

**Project Type:** Business Intelligence | Data Analytics | Supply Chain Management

---
