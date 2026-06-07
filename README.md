# Road-Accident-Analysis-Dashboard
This project analyzes road accident data to identify patterns, high-risk conditions, and trends across factors like road type, weather, vehicle type, time of day, and accident severity. The goal is to transform raw accident records into clear, actionable insights through an interactive Power BI dashboard. 
 🚗 Road Accident Analysis

> An end-to-end data analytics project uncovering patterns, risk factors, and trends in road accidents using Power BI, DAX, and Excel.


## 📌 Project Overview

This project is a **Business Intelligence and Data Analytics engagement** focused on road accident data. The goal was to analyze accident patterns, identify high-risk conditions, and surface actionable insights around factors like road type, weather, time of day, vehicle type, and accident severity.

The project spans the full analytics pipeline: from **data cleaning** to **interactive dashboard delivery**, making it a comprehensive portfolio piece demonstrating skills in data modeling, Excel, DAX, and Power BI storytelling.


## 🎯 Problem Statement

Road accidents are a leading cause of preventable deaths globally. This project answers:
- **When** do accidents peak — by hour, day, or season?
- **Where** are accidents most concentrated — urban vs. rural, road type?
- **What conditions** (weather, lighting, road surface) correlate with higher severity?
- **Which vehicle types** are most frequently involved?
- **How has** accident frequency and severity **trended over time**?


## 🗂️ Dataset

| Attribute | Details |
| **Format** | `.csv` / `.xlsx` |
| **Key Columns** | Date/Time, Location, Road Type, Weather, Light Condition, Vehicle Type, Accident Severity, Casualties |

**Analysis Dimensions:**
1. 🕐 Temporal Patterns (hour, day, month, year)
2. 🛣️ Road & Location Type
3. 🌧️ Weather & Light Conditions
4. 🚗 Vehicle Type Involvement
5. ⚠️ Accident Severity & Casualties


## 🛠️ Tools & Technologies

| Tool | Purpose |
| **Microsoft Excel** | Data cleaning, validation, multi-sheet workbook with formulas & conditional formatting |
| **Power BI Desktop** | Dashboard design, DAX measures, KPI cards, interactive visuals |
| **DAX** | Custom measures for casualty rates, severity %, trend calculations, and category aggregations |


## 📊 Power BI Dashboard Highlights

- **KPI Cards** — Total Accidents, Total Casualties, Severity Rate, Fatal Accident Count
- **Bar/Column Charts** — Accidents by road type, vehicle type, and weather condition
- **Line Charts** — Monthly and yearly accident trends
- **Donut/Pie Charts** — Severity breakdown (Fatal, Serious, Slight)
- **Slicers** — Filter by year, severity, road type, weather, and vehicle type
- **Heatmaps / Matrix Visuals** — Accident frequency by day and hour


## 📁 Project Structure

road-accident-analysis/
│
├── data/
│   ├── raw_accidents.csv              # Raw dataset
│   └── cleaned_accidents.xlsx         # Cleaned, multi-sheet Excel workbook
│
├── powerbi/
│   └── final_power_bi_project.pbix    # Power BI dashboard file
│
├── assets/
│   └── dashboard_preview.png          # Screenshot of the dashboard
│
└── README.md

## 💡 Key Insights (Sample)

- Accidents peak during **rush hours (8–9 AM and 5–7 PM)** on weekdays
- **Wet or icy road surfaces** are strongly associated with higher severity accidents
- **Single carriageways** account for the majority of fatal accidents
- **Cars** are the most frequently involved vehicle type
- Accident rates show a seasonal uptick in **winter months**

*(Update these with your actual findings from the dashboard.)*


## 🚀 How to Use

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/road-accident-analysis.git
   ```

2. **Open the dataset**
   Navigate to `/data/` and open `cleaned_accidents.xlsx` to explore the structured data.

3. **Open the Power BI file**
   Open `final_power_bi_project.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/) (free download).

4. **Explore the dashboard**
   Use slicers to filter by severity, road type, weather condition, or time period.


## 👩‍💻 About the Author

**Muskan** — B.Sc. Zoology student at Anugrah Narayan College, Patna, with self-built skills in data analytics, Excel, and Power BI. This project is part of an actively growing data analytics portfolio.

- 📧 [Your Email]
- 💼 [Your LinkedIn]
- 🐙 [Your GitHub]


## 📄 License

This project is for educational and portfolio purposes.


