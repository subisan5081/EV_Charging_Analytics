
# ⚡ EV Charging Station Utilization & Performance Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-008272?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📌 Project Overview

An end-to-end Business Intelligence and Data Analytics project developed using Microsoft Power BI to analyse Electric Vehicle (EV) charging station performance, revenue generation, energy consumption, customer behaviour and operational reliability.

This project transforms raw, unclean synthetic data into meaningful business insights through data cleaning, transformation, star schema modelling, DAX calculations and interactive dashboard development.

---

## 🎯 Business Objectives

- Analyse EV charging station performance.
- Monitor revenue and energy consumption.
- Identify high-demand charging locations.
- Evaluate charging session success and failure rates.
- Analyse customer behaviour and vehicle charging preferences.
- Compare charger-type performance.
- Understand payment method distribution.
- Identify data quality issues.
- Support data-driven business decisions.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Microsoft Excel | Source dataset |
| Power Query | Data cleaning and transformation |
| DAX | Business calculations and KPIs |
| Star Schema | Data modelling |
| GitHub | Version control and project documentation |

---

## 📊 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Charging Sessions | 10,347 |
| Total Revenue | ₹41,59,109.24 |
| Total Energy Consumption | 3,48,091.78 kWh |
| Customer Records | 2,201 |
| Station Dimension Records | 151 |
| Charger Dimension Records | 12 |
| Average Revenue per Session | ₹401.96 |
| Average Energy per Session | 33.64 kWh |
| Average Sessions per Customer | 4.70 |
| Average Energy per Vehicle | 217.56 kWh |
| Sessions per Station | 68.52 |
| Session Completion Rate | 59.4% |
| Data Quality Score | 87.00% |

> Revenue represents recorded charging costs. Dimension counts may include unknown placeholder records.

---

## 🗃️ Dataset Description

The project uses a synthetic EV charging dataset containing 10 core interconnected tables.

### Fact Table

- Charging_Sessions_Clean

### Dimension Tables

| Table | Description |
|---|---|
| Customers | Customer demographics and segmentation |
| Vehicles | Electric vehicle information |
| Stations | Charging station details |
| Locations | Geographical information |
| Chargers | Charger specifications |
| Operators | Charging network operators |
| Payments | Payment method information |
| Platforms | Booking platform details |
| Date | Calendar and time-based analysis |

### Dataset Download

[Download Raw Dataset](01_Dataset/EV_Charging_Unclean.xlsx)

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[Raw Excel Dataset] --> B[Data Extraction]
    B --> C[Power Query Cleaning]
    C --> D[Data Quality Validation]
    D --> E[Star Schema Modelling]
    E --> F[DAX Measures and KPIs]
    F --> G[Dashboard Development]
    G --> H[Interactive Features]
    H --> I[Business Insights]
    I --> J[Project Documentation]
```

---

## 🧹 Data Cleaning & Transformation

The following data cleaning techniques were applied using Power Query:

- Removed duplicate session records.
- Removed unnecessary spaces using Trim.
- Removed non-printable characters using Clean.
- Standardized inconsistent text values.
- Corrected numerical and date-time data types.
- Handled missing and invalid values.
- Replaced conversion errors with null values.
- Standardized session status categories.
- Standardized peak-hour flags.
- Normalized vehicle identifiers.
- Identified unmatched keys using Left Anti Joins.
- Handled unknown customer and station identifiers.
- Filtered negative energy records.
- Developed data quality validation measures.

---

## 🔗 Data Modelling

The project uses a Star Schema-based analytical model consisting of one central fact table and nine core dimension tables.

### Modelling Concepts

- Fact and dimension tables
- Primary and foreign keys
- One-to-many relationships
- Single-direction filtering
- Referential integrity validation
- Calendar-based analysis
- Relationship ambiguity management

### Data Model Screenshot

![Star Schema](03_Screenshots/08_Star_Schema.png)

---

# 📈 Dashboard Preview

## 1️⃣ Executive Overview

Provides a comprehensive overview of EV charging operations and overall business performance.

### Key Metrics

- Total charging sessions
- Total revenue
- Total energy consumption
- Total customers
- Total charging stations
- Average energy per session
- Monthly charging sessions
- Session status distribution

![Executive Overview](03_Screenshots/01_Executive_Overview.png)

---

## 2️⃣ Revenue & Energy Analysis

Analyses financial performance and electricity consumption across locations, vehicle models and payment methods.

### Key Analysis

- Energy consumption by city
- Revenue by vehicle model
- Monthly revenue analysis
- Revenue by payment method
- Average revenue per session
- Average energy per session

![Revenue and Energy Analysis](03_Screenshots/02_Revenue_Energy.png)

---

## 3️⃣ Station & Charger Performance

Evaluates charging station demand and charger-type performance.

### Key Analysis

- Charging station revenue
- Sessions by charging station
- Sessions by charger type
- Energy consumption by charger type
- Revenue per station
- Sessions per station

![Station and Charger Performance](03_Screenshots/03_Station_Charger.png)

---

## 4️⃣ Customer & Vehicle Analysis

Explores customer behaviour, vehicle distribution and charging preferences.

### Key Analysis

- Customers by home city
- Vehicle model distribution
- Energy consumption by vehicle model
- Charging sessions by customer type
- Average energy per vehicle
- Average sessions per customer

![Customer and Vehicle Analysis](03_Screenshots/04_Customer_Vehicle.png)

---

## 5️⃣ Station Detailed Analysis — Drill-through

A dedicated drill-through page that allows users to investigate individual charging station performance.

### Features

- Dynamic station-specific title
- Station-level KPI cards
- Monthly revenue analysis
- Monthly session analysis
- Payment method analysis
- Session status analysis
- Vehicle model analysis
- Detailed charging transaction table
- Back navigation button

### Example: Station 002

| KPI | Value |
|---|---:|
| Total Sessions | 68 |
| Total Energy | 2,478.33 kWh |
| Total Revenue | ₹25,425.27 |
| Average Revenue per Session | ₹373.90 |
| Average Charging Duration | 2.48 Hours |
| Session Success Rate | 64.71% |

![Station Detailed Analysis](03_Screenshots/05_Station_Details.png)

---

## 6️⃣ Data Quality & Validation

A dedicated validation dashboard developed to monitor data reliability and identify inconsistencies.

| Validation Check | Result |
|---|---:|
| Duplicate Sessions | 0 |
| Missing Session IDs | 0 |
| Missing Energy Values | 0 |
| Negative Energy Records | 0 |
| Invalid Session Timings | 42 |
| Unknown Customer Records | 280 |
| Unknown Station Records | 108 |
| Missing Revenue Values | Approximately 1K |
| Data Quality Score | 87.00% |

The remaining data quality issues are retained and documented for transparency.

![Data Quality Dashboard](03_Screenshots/06_Data_Quality.png)

---

## 7️⃣ Custom Table Tooltip

A custom report-page tooltip designed to display additional contextual business information.

### Tooltip Metrics

- Total energy consumption
- Total charging sessions
- Total revenue
- Total customers
- Average revenue per session
- Average sessions per customer

![Custom Tooltip](03_Screenshots/07_Custom_Tooltip.png)

---

## 🧮 DAX Measures

DAX measures were developed to calculate business KPIs, operational performance, customer behaviour and data quality.

### Total Sessions

```dax
Total Sessions =
COUNTROWS(Charging_Sessions_Clean)
```

### Total Revenue

```dax
Total Revenue =
SUM(Charging_Sessions_Clean[Charging_Cost_INR])
```

### Total Energy

```dax
Total Energy (kWh) =
SUM(Charging_Sessions_Clean[Energy_kWh])
```

### Average Revenue per Session

```dax
Average Revenue per Session =
DIVIDE(
    [Total Revenue],
    [Total Sessions],
    0
)
```

### Average Energy per Session

```dax
Average Energy per Session =
DIVIDE(
    [Total Energy (kWh)],
    [Total Sessions],
    0
)
```

### Successful Sessions

```dax
Successful Sessions =
CALCULATE(
    [Total Sessions],
    Charging_Sessions_Clean[Session_Status] = "Completed"
)
```

### Session Success Rate

```dax
Session Success Rate =
DIVIDE(
    [Successful Sessions],
    [Total Sessions],
    0
)
```

Format the above measure as a percentage.

### Complete DAX Documentation

- [DAX Measures PDF](04_Documentation/DAX_Measures.pdf)
- [DAX Measures Text File](04_Documentation/DAX_Measures.txt)

---

## 🚀 Advanced Power BI Features

| Feature | Business Benefit |
|---|---|
| Interactive Slicers | Dynamic report filtering |
| Dropdown Slicers | Space-efficient filtering |
| Custom Table Tooltips | Additional contextual insights |
| Page Navigator | Easy dashboard navigation |
| Bookmarks | Saved report states |
| Reset Filters | Restore default selections |
| Drill-through | Detailed station-level analysis |
| Dynamic Titles | Context-aware report headings |
| Transaction Tables | Record-level analysis |
| Star Schema | Structured analytical model |
| Data Quality Dashboard | Data reliability monitoring |

---

## 💡 Key Business Insights

- Ahmedabad leads the displayed city-level energy consumption.
- Citroen EC3 leads the displayed vehicle-model energy consumption.
- DC Fast chargers account for the highest displayed charger-type session volume.
- Individual customers represent the largest customer-type session segment.
- Approximately 59.4% of charging sessions were completed.
- Approximately 20.5% of charging sessions failed.
- Approximately 20.1% of charging sessions were cancelled.
- Revenue is broadly distributed across five payment methods.
- Missing revenue values and invalid session timings require further investigation.

---

## 📋 Business Recommendations

- Investigate charging session failures and cancellations.
- Evaluate charging infrastructure in high-demand cities.
- Analyse charger availability before expanding capacity.
- Improve customer and station identifier validation.
- Investigate missing charging revenue values.
- Improve timestamp validation at the source.
- Develop targeted services for frequently charging customer segments.

---

## 📂 Repository Structure

```text
EV_Charging_Analytics/
│
├── 01_Dataset/
│   └── EV_Charging_Unclean.xlsx
│
├── 02_PowerBI/
│   └── EV_Charging_Analytics.pbix
│
├── 03_Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Revenue_Energy.png
│   ├── 03_Station_Charger.png
│   ├── 04_Customer_Vehicle.png
│   ├── 05_Station_Details.png
│   ├── 06_Data_Quality.png
│   ├── 07_Custom_Tooltip.png
│   └── 08_Star_Schema.png
│
├── 04_Documentation/
│   ├── DAX_Measures.pdf
│   ├── DAX_Measures.txt
│   └── EV_Charging_Analytics_Project_Documentation.docx
│
├── .gitattributes
├── LICENSE
└── README.md
```

---

## 📥 How to Run This Project

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `02_PowerBI` folder.
4. Open `EV_Charging_Analytics.pbix`.
5. If necessary, update the Excel source file path through Data Source Settings.
6. Refresh the dataset.
7. Explore the interactive dashboard pages.
8. Use slicers, tooltips and drill-through features.

### Power BI Project File

[Download Power BI Report](02_PowerBI/EV_Charging_Analytics.pbix)

### Project Documentation

[Download Complete Project Report](04_Documentation/EV_Charging_Analytics_Project_Documentation.docx)

---

## ⚠️ Project Limitations

- The project uses synthetic data for educational and portfolio purposes.
- Some records contain missing revenue values.
- Unknown customer and station identifiers remain.
- Station and charger counts represent dimension records.
- Physical charger utilization requires additional operating-hour and availability data.
- Real-time monitoring is not implemented.
- Business insights are illustrative and do not represent verified real-world EV market performance.

---

## 🔮 Future Enhancements

- Machine learning-based charging demand forecasting.
- Predictive charger maintenance.
- Real-time IoT charging station monitoring.
- MySQL database integration.
- Python-based exploratory data analysis.
- Automated data refresh.
- Customer segmentation using clustering.
- Dynamic electricity pricing optimization.
- Geographical charging station expansion analysis.

---

## 🎓 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Exploratory Data Analysis
- Data Modelling
- DAX Programming
- Business Intelligence
- Data Visualization
- KPI Development
- Dashboard Designing
- Data Quality Validation
- Business Problem Solving
- Technical Documentation

---

## 🏁 Conclusion

The EV Charging Station Utilization & Performance Analytics project demonstrates an end-to-end business intelligence workflow, transforming raw EV charging data into an interactive analytical solution.

The project highlights practical skills in Power BI, Power Query, DAX, data modelling, data visualization and business analysis relevant to the role of a Data Analyst.

---

## 👨‍💻 Author

### Subisan R

**Aspiring Data Analyst | Data Science Enthusiast**

- Python
- SQL
- Microsoft Power BI
- Microsoft Excel
- Data Analytics
- Data Visualization

---

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

## ⭐ Support

If you find this project useful, consider giving this repository a star.

**Thank you for visiting my project!**

---

<p align="center">
    ⚡ Turning Raw Data into Meaningful Business Insights ⚡
</p>
