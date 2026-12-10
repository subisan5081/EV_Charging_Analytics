
# ⚡ EV Charging Station Utilization & Performance Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-008272?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📌 Project Overview

An end-to-end Business Intelligence and Data Analytics project developed using Microsoft Power BI to analyse Electric Vehicle (EV) charging operations, revenue, energy consumption, customer behaviour and charging station performance.

The project transforms raw synthetic data into meaningful business insights using Power Query, DAX, star schema modelling and interactive dashboards.

![Executive Overview](03_Screenshots/01_Executive_Overview.png)

---

## 📑 Table of Contents

- [Business Objectives](#-business-objectives)
- [Tools and Technologies](#-tools-and-technologies)
- [Key Performance Indicators](#-key-performance-indicators)
- [Dataset Description](#-dataset-description)
- [Project Workflow](#-project-workflow)
- [Data Cleaning](#-data-cleaning-and-transformation)
- [Data Modelling](#-data-modelling)
- [Dashboard Preview](#-dashboard-preview)
- [DAX Measures](#-dax-measures)
- [Business Insights](#-key-business-insights)
- [Repository Structure](#-repository-structure)
- [Project Downloads](#-project-downloads)
- [How to Run](#-how-to-run-this-project)
- [Author](#-author)

---

## 🎯 Business Objectives

- Monitor EV charging station performance.
- Analyse revenue and energy consumption.
- Identify high-demand charging locations.
- Evaluate charging session completion and failure rates.
- Understand customer behaviour and vehicle preferences.
- Compare charger-type performance.
- Analyse payment method distribution.
- Monitor data quality and identify inconsistencies.
- Support data-driven business decisions.

---

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development |
| Microsoft Excel | Source dataset |
| Power Query | Data cleaning and transformation |
| DAX | Measures and KPI calculations |
| Star Schema | Data modelling |
| GitHub | Version control and documentation |

---

## 📊 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Charging Sessions | 10,347 |
| Total Recorded Revenue | ₹41,59,109.24 |
| Total Energy Consumption | 3,48,091.78 kWh |
| Customer Dimension Records | 2,201 |
| Station Dimension Records | 151 |
| Charger Dimension Records | 12 |
| Average Revenue per Session | ₹401.96 |
| Average Energy per Session | 33.64 kWh |
| Average Sessions per Customer | 4.70 |
| Average Energy per Vehicle | 217.56 kWh |
| Sessions per Station | 68.52 |
| Session Completion Rate | 59.4% |
| Data Quality Score | 87.00% |

> All results are based on synthetic data. Dimension counts may include unknown placeholder records.

---

## 🗃️ Dataset Description

The analytical model consists of 10 core interconnected tables.

### Fact Table

| Table | Description |
|---|---|
| Charging_Sessions_Clean | Charging transactions, energy consumption, revenue and session information |

### Dimension Tables

| Table | Description |
|---|---|
| Customers | Customer demographics and segmentation |
| Vehicles | Electric vehicle information |
| Stations | Charging station information |
| Locations | Geographical information |
| Chargers | Charger specifications |
| Operators | Charging network operators |
| Payments | Payment method information |
| Platforms | Booking platform information |
| Date | Calendar and time-based analysis |

[Download Raw Excel Dataset](01_Dataset/EV_Charging_Unclean.xlsx)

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
    J --> K[GitHub Portfolio]
```

---

## 🧹 Data Cleaning and Transformation

The following techniques were applied using Power Query:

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

The project uses a star schema-based analytical model consisting of one central fact table and nine core dimension tables.

### Modelling Concepts

- Fact and dimension tables
- Primary and foreign keys
- One-to-many relationships
- Single-direction filtering
- Referential integrity validation
- Calendar-based analysis
- Relationship ambiguity management

### Star Schema Data Model

![Star Schema](03_Screenshots/08_Star_Schema.png)

---

## 📈 Dashboard Preview

The project contains four main analytical dashboards and three supporting report pages.

### 1️⃣ Executive Overview

Provides a comprehensive overview of EV charging operations and overall business performance.

**Key Analysis:**

- Total charging sessions
- Total revenue
- Total energy consumption
- Customer and station counts
- Average energy per session
- Monthly charging sessions
- Session status distribution

![Executive Overview](03_Screenshots/01_Executive_Overview.png)

---

### 2️⃣ Revenue & Energy Analysis

Analyses financial performance and electricity consumption across cities, vehicle models and payment methods.

**Key Analysis:**

- Energy consumption by city
- Revenue by vehicle model
- Monthly revenue analysis
- Revenue by payment method
- Average revenue per session
- Average energy per session

![Revenue and Energy Analysis](03_Screenshots/02_Revenue_Energy.png)

---

### 3️⃣ Station & Charger Performance

Evaluates charging station demand and charger-type performance.

**Key Analysis:**

- Charging station revenue
- Sessions by charging station
- Sessions by charger type
- Energy consumption by charger type
- Revenue per station
- Sessions per station

![Station and Charger Performance](03_Screenshots/03_Station_Charger.png)

---

### 4️⃣ Customer & Vehicle Analysis

Explores customer behaviour, vehicle distribution and charging preferences.

**Key Analysis:**

- Customers by home city
- Vehicle model distribution
- Energy consumption by vehicle model
- Charging sessions by customer type
- Average energy per vehicle
- Average sessions per customer

![Customer and Vehicle Analysis](03_Screenshots/04_Customer_Vehicle.png)

---

### 5️⃣ Station Detailed Analysis — Drill-through

A dedicated drill-through page that enables users to investigate individual charging station performance.

**Features:**

- Dynamic station-specific titles
- Station-level KPI cards
- Monthly revenue analysis
- Monthly session analysis
- Payment method analysis
- Session status analysis
- Vehicle model analysis
- Detailed transaction table
- Back navigation button

#### Example: Station 002

| KPI | Value |
|---|---:|
| Total Sessions | 68 |
| Total Energy | 2,478.33 kWh |
| Total Revenue | ₹25,425.27 |
| Average Revenue per Session | ₹373.90 |
| Average Charging Duration | 2.48 Hours |
| Completed Sessions | 44 |
| Cancelled Sessions | 14 |
| Failed Sessions | 10 |
| Session Completion Rate | 64.71% |

![Station Detailed Analysis](03_Screenshots/05_Station_Details.png)

---

### 6️⃣ Data Quality & Validation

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

Remaining data quality issues are documented for transparency and future improvement.

![Data Quality Dashboard](03_Screenshots/06_Data_Quality.png)

---

### 7️⃣ Custom Table Tooltip

A custom report-page tooltip designed to provide additional contextual business information.

**Tooltip Metrics:**

- Total energy consumption
- Total charging sessions
- Total revenue
- Total customers
- Average revenue per session
- Average sessions per customer

![Custom Tooltip](03_Screenshots/07_Custom_Tooltip.png)

---

## 🧮 DAX Measures

DAX measures support KPI calculations, revenue analysis, customer behaviour analysis, operational performance and data quality monitoring.

### Example: Total Sessions

```dax
Total Sessions =
COUNTROWS(Charging_Sessions_Clean)
```

### Example: Total Revenue

```dax
Total Revenue =
SUM(Charging_Sessions_Clean[Charging_Cost_INR])
```

### Example: Total Energy

```dax
Total Energy (kWh) =
SUM(Charging_Sessions_Clean[Energy_kWh])
```

### Example: Average Revenue per Session

```dax
Average Revenue per Session =
DIVIDE(
    [Total Revenue],
    [Total Sessions],
    0
)
```

### Example: Average Energy per Session

```dax
Average Energy per Session =
DIVIDE(
    [Total Energy (kWh)],
    [Total Sessions],
    0
)
```

### Example: Successful Sessions

```dax
Successful Sessions =
CALCULATE(
    [Total Sessions],
    Charging_Sessions_Clean[Session_Status] = "Completed"
)
```

### Example: Session Success Rate

```dax
Session Success Rate =
DIVIDE(
    [Successful Sessions],
    [Total Sessions],
    0
)
```

Format the success rate measure as a percentage.

### Complete DAX Documentation

- [DAX Measures PDF](04_Documentation_and_DAX_Measures/DAX_Measures.pdf)
- [DAX Measures Text File](04_Documentation_and_DAX_Measures/DAX_Measures.txt)

---

## 🚀 Advanced Power BI Features

| Feature | Business Benefit |
|---|---|
| Interactive Slicers | Dynamic report filtering |
| Dropdown Slicers | Space-efficient filtering |
| Custom Tooltips | Additional contextual insights |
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

### Revenue and Energy

- The dataset contains approximately ₹41.59 lakh in recorded charging revenue.
- Total energy consumption is approximately 348K kWh.
- Ahmedabad leads the displayed city-level energy consumption.
- Citroen EC3 leads the displayed vehicle-model energy consumption.

### Charging Station Performance

- DC Fast chargers account for the highest displayed charger-type session volume.
- Approximately 59.4% of charging sessions were completed.
- Approximately 20.5% of sessions failed.
- Approximately 20.1% of sessions were cancelled.

### Customer Behaviour

- Individual customers represent the largest customer-type session segment.
- Customers recorded an average of 4.70 sessions per customer dimension record.
- Revenue is broadly distributed across five payment methods.

### Data Quality

- No duplicate sessions were reported in the validation dashboard.
- Missing revenue values and invalid session timings require further investigation.
- Unknown customer and station identifiers highlight opportunities for improved source-data validation.

---

## 📋 Business Recommendations

- Investigate charging session failures and cancellations.
- Evaluate charging infrastructure in high-demand cities.
- Analyse charger availability before expanding capacity.
- Improve customer and station identifier validation.
- Investigate missing charging revenue values.
- Improve timestamp validation at the source.
- Develop targeted services for frequently charging customer segments.
- Introduce automated data quality monitoring.

These recommendations are illustrative and based on synthetic project data.

---

## 📂 Repository Structure

```text
EV-Charging-Station-Performance-Analytics-PowerBI/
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
├── 04_Documentation_and_DAX_Measures/
│   ├── DAX_Measures.pdf
│   ├── DAX_Measures.txt
│   └── EV_Charging_Analytics_Project_Documentation.docx
│
├── .gitattributes
├── LICENSE
└── README.md
```

---

## 📥 Project Downloads

| Resource | Download Link |
|---|---|
| Raw Excel Dataset | [Download Dataset](01_Dataset/EV_Charging_Unclean.xlsx) |
| Power BI Report | [Download PBIX](02_PowerBI/EV_Charging_Analytics.pbix) |
| Dashboard Screenshots | [View Screenshots](03_Screenshots/) |
| DAX Measures PDF | [Download PDF](04_Documentation_and_DAX_Measures/DAX_Measures.pdf) |
| DAX Measures TXT | [Download TXT](04_Documentation_and_DAX_Measures/DAX_Measures.txt) |
| Complete Project Report | [Download Documentation](04_Documentation_and_DAX_Measures/EV_Charging_Analytics_Project_Documentation.docx) |
| Documentation Folder | [View All Documentation](04_Documentation_and_DAX_Measures/) |

---

## 💻 How to Run This Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/subisan5081/EV-Charging-Station-Performance-Analytics-PowerBI.git
```

Alternatively, click the green Code button and select Download ZIP.

### Step 2: Install Power BI Desktop

Download and install Microsoft Power BI Desktop.

https://powerbi.microsoft.com/desktop/

### Step 3: Open the Power BI File

Navigate to:

```text
02_PowerBI/EV_Charging_Analytics.pbix
```

Open the PBIX file using Power BI Desktop.

### Step 4: Configure the Data Source

If the source file path is different:

1. Open Power BI Desktop.
2. Select Transform Data.
3. Open Data Source Settings.
4. Select Change Source.
5. Choose the downloaded Excel dataset.
6. Click Close & Apply.
7. Refresh the dataset.

### Step 5: Explore the Dashboard

- Navigate between report pages.
- Apply interactive slicers.
- Hover over visuals to view custom tooltips.
- Use drill-through to explore station performance.
- Review the data quality validation page.

---

## ⚠️ Project Limitations

- The project uses synthetic data for educational and portfolio purposes.
- Some records contain missing revenue values.
- Unknown customer and station identifiers remain.
- Invalid session timings require further validation.
- Station and charger counts represent dimension records.
- Physical charger utilization requires additional availability and operating-hour data.
- Real-time monitoring is not implemented.
- Business insights do not represent verified real-world EV market performance.

---

## 🔮 Future Enhancements

- Machine learning-based charging demand forecasting.
- Predictive charger maintenance.
- Real-time IoT charging station monitoring.
- MySQL database integration.
- Python-based exploratory data analysis.
- Automated data refresh.
- Customer segmentation using clustering.
- Dynamic electricity pricing analysis.
- Geographical charging station expansion analysis.
- Physical charger utilization monitoring.

---

## 🎓 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Validation
- Exploratory Data Analysis
- Star Schema Modelling
- DAX Programming
- Business Intelligence
- Data Visualization
- KPI Development
- Dashboard Designing
- Business Problem Solving
- Technical Documentation
- GitHub Version Control

---

## 🏁 Conclusion

The EV Charging Station Utilization & Performance Analytics project demonstrates an end-to-end Business Intelligence workflow, transforming raw EV charging data into an interactive analytical solution.

The project showcases practical skills in Power BI, Power Query, DAX, data modelling, data visualization, data quality validation and business analysis.

---

## 👨‍💻 Author

### Subisan R

**Aspiring Data Analyst | Data Science Enthusiast**

### Technical Skills

- Python
- SQL
- MySQL
- Microsoft Power BI
- Microsoft Excel
- Pandas
- NumPy
- Data Analytics
- Data Visualization

### Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/subisan5081)

---

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

## ⭐ Support

If you find this project useful, consider giving this repository a star.

Thank you for visiting my project!

---

<p align="center">
  <b>⚡ Turning Raw Data into Meaningful Business Insights ⚡</b>
</p>
