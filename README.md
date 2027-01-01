# 🎬 Netflix Content Analytics Dashboard | Microsoft Excel Project

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-E50914?style=for-the-badge&logo=netflix&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An end-to-end **Data Cleaning, Exploratory Data Analysis (EDA), and Interactive Dashboard** project built in **Microsoft Excel** analyzing Netflix's catalog of **8,807 Movies & TV Shows**. This project transforms raw, messy metadata into clean, actionable business insights using Excel formulas, Pivot Tables, dynamic charts, and interactive Slicers.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Workflow Architecture (Flowchart)](#-workflow-architecture)
- [Dataset Overview & Raw Data](#-dataset-overview--raw-data)
- [Data Cleaning & Quality Check](#-data-cleaning--quality-check)
- [Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [Exploratory Data Analysis (EDA)](#-exploratory-data-analysis-eda)
  - [Content Type Analysis](#-content-type-analysis)
  - [Release Year Trends](#-release-year-trends)
  - [Country-Wise Distribution](#-country-wise-distribution)
  - [Top Genres Analysis](#-top-genres-analysis)
- [Interactive Dashboard](#-interactive-dashboard)
- [Key Business Insights](#-key-business-insights)
- [Excel Skills & Features Used](#-excel-skills--features-used)
- [How to Use This Project](#-how-to-use-this-project)

---

## 🎯 Project Overview

The goal of this project is to analyze Netflix's global content library (`Netflix.xlsx`) to understand:
- What is the split between **Movies** and **TV Shows**?
- How has Netflix's content release trend evolved over the decades (`1925–2021`)?
- Which **countries** produce the most content on Netflix?
- Which **genres** dominate the platform?
- How clean and complete is the underlying dataset?

---

## 🔄 Workflow Architecture

```mermaid
flowchart TD
    A[📥 Raw Data: 8,807 Records] --> B[🧹 Data Cleaning]
    B --> C[✅ Data Quality Check & Audit]
    C --> D[📊 KPI Analysis]
    D --> E1[🎞️ Content Type Analysis]
    D --> E2[📅 Release Year Analysis]
    D --> E3[🌍 Country Analysis]
    D --> E4[🎭 Genre Analysis]
    E1 & E2 & E3 & E4 --> F[📈 Interactive Excel Dashboard]
    F --> G[🎛️ Dynamic Slicers: Type, Year, Country, Rating]

    style A fill:#1f77b4,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#ff7f0e,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#d62728,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#9467bd,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#E50914,stroke:#333,stroke-width:2px,color:#fff
    style G fill:#2ca02c,stroke:#333,stroke-width:2px,color:#fff
```

---

## 📥 Dataset Overview & Raw Data

The raw dataset consists of **8,807 rows** and **12 columns**, containing details such as `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, and `description`.

### Raw Data Snapshots:
| View | Screenshot |
| :--- | :--- |
| **Core Metadata** (`show_id`, `type`, `title`, `director`, `cast`, `country`) | ![Raw Data 1](raw_fileds%201.png) |
| **Dates & Specs** (`date_added`, `release_year`, `rating`, `duration`, `listed_in`) | ![Raw Data 2](raw_fileds%202.png) |
| **Descriptions** (`description`) | ![Raw Data 3](raw_fileds%203.png) |

---

## 🧹 Data Cleaning & Quality Check

Before analysis, the raw dataset underwent thorough profiling and cleaning. Missing values in categorical columns were standardized to `"Not Available"` to prevent formula errors and maintain consistency in charts and Pivot Tables.

### Cleaned Data Snapshots:
![Clean Data 1](clean_fileds%201%20.png)
![Clean Data 2](clean_fileds%202.png)
![Clean Data 3](clean_fileds%203.png)
![Clean Data 4](clean_fileds%204.png)

### 🔍 Data Quality Audit

| Column Name | Missing Values Handled |
| :--- | :---: |
| **Director** | `2,634` |
| **Cast** | `825` |
| **Country** | `831` |
| **Date Added** | `10` |
| **Rating** | `4` |
| **Duration** | `3` |

| Summary Metric | Result |
| :--- | :---: |
| **Total Records** | `8,807` |
| **Duplicate IDs** | `0` |
| **Available Directors** | `6,173` |
| **Available Countries** | `7,976` |

| Missing Values Breakdown | Data Quality Summary |
| :---: | :---: |
| ![Data Quality](data_quality.png) | ![Data Quality Summary](data%20quality%20summary.png) |

---

## 📊 Key Performance Indicators (KPIs)

| KPI Metric | Value |
| :--- | :---: |
| **Total Titles** | **8,807** |
| **Total Movies** | **6,131** |
| **Total TV Shows** | **2,676** |
| **Earliest Release Year** | **1925** |
| **Latest Release Year** | **2021** |
| **Average Release Year** | **2014.18** |

![Content Analysis KPIs](content%20analysis.png)

---

## 📈 Exploratory Data Analysis (EDA)

### 🎞️ Content Type Analysis
- **Movies** dominate Netflix's library, making up **69.62%** (`6,131` titles).
- **TV Shows** account for **30.38%** (`2,676` titles).

![Type Analysis](type%20analysis%20.png)

---

### 📅 Release Year Trends
- Content spans nearly a century (**1925 to 2021**), with an average release year of **2014.18**.
- A massive surge in content releases began after **2015**, peaking in recent years as Netflix expanded original productions.

![Year Analysis](year%20analysis%20.png)

---

### 🌍 Country-Wise Distribution
- **United States** leads by a wide margin with **3,690 titles** (Rank #1).
- **India** ranks high with **1,046 titles** (Rank #3), followed by the **United Kingdom** with **806 titles**.
- **831 titles** had missing country information (labeled as `Not Available`).

![Country Analysis](country%20analysis.png)

---

### 🎭 Top Genres Analysis
- **Dramas** (`3,190` titles) and **International Movies** (`2,624` titles) are the most popular genres in the catalog.

![Genre Analysis](genre%20analysis.png)

---

## 🖥️ Interactive Dashboard

The final **Netflix Content Analytics Dashboard** consolidates all KPIs, trend lines, genre bars, country rankings, and type distributions into a single executive view. It features **4 interactive Slicers** for dynamic filtering:
- `Type` (Movie / TV Show)
- `Release_Year`
- `Country`
- `Rating`

![Netflix Analytics Dashboard](dashboard.png)

---

## 💡 Key Business Insights
1. **Movie-Heavy Catalog:** Nearly **70%** of Netflix's content consists of movies, though TV shows provide steady multi-season engagement.
2. **Global Expansion:** While the **US** remains the primary content hub, **India** and the **UK** represent major international production markets.
3. **Recent Content Focus:** With an average release year of **2014.18**, Netflix heavily prioritizes modern content over classic archives.
4. **Genre Dominance:** **Dramas** and **International Movies** form the backbone of Netflix's viewer appeal.

---

## 🛠️ Excel Skills & Features Used
- **Data Cleaning:** Handling blanks/missing values, standardization, duplicate checking (`Remove Duplicates` / `COUNTIF`).
- **Formulas & Functions:** `COUNT`, `COUNTA`, `COUNTIF`, `AVERAGE`, `MIN`, `MAX`, `RANK`, percentage calculations.
- **Data Analysis:** Pivot Tables & structured summary tables.
- **Data Visualization:** Donut Charts, Line Charts, Horizontal Bar Charts, Stacked Bar Charts.
- **Interactivity:** Dashboard Slicers linked for dynamic exploration.

---

## 🚀 How to Use This Project
1. Download or clone this repository.
2. Open **`Netflix.xlsx.xlsx`** in Microsoft Excel (2016 or later recommended for best Slicer compatibility).
3. Navigate directly to the **Dashboard** sheet to interact with the KPIs, charts, and Slicers.
4. Explore the individual analysis sheets (`Raw Data`, `Clean Data`, `Data Quality`, `KPI Analysis`, `Type`, `Year`, `Country`, `Genre`) to inspect the underlying formulas and logic.

---

## ✍️ Author

**Armin Khareghat**  

📊 Data Analytics Portfolio Project | Microsoft Excel 

* Built with a focus on data cleaning, quality assurance, KPI tracking, and interactive dashboard design.

