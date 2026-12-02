# 🎮 Video Game Sales Analytics

**A Data Analytics Capstone Project | Python • Power BI • SQL Concepts**

This project analyses historical video game sales to understand which games, genres, platforms, publishers, regions, and release years account for the highest recorded sales. Python is used for data preparation and exploratory analysis, while Power BI is the intended tool for the interactive business dashboard. SQL concepts support structured data analysis.

---

## 📌 Project Overview

The goal is to turn a large, messy video-game sales dataset into clear findings that are easy to explain and useful for understanding the gaming market.

The analysis focuses on:
- Overall recorded sales and the number of games analysed.
- Sales performance by genre, console/platform, publisher, and game title.
- Regional sales distribution.
- Changes in recorded sales over release years.
- The relationship between critic scores and recorded sales, where score data is available.

> **Measurement note:** Sales values are in millions of copies, not currency or revenue.

## 🎯 Project Objectives

1. Inspect the raw dataset and understand its columns and data quality.
2. Clean and prepare the data for reliable analysis.
3. Explore sales patterns using Python and visualisations.
4. Create business-focused measures and visuals for Power BI.
5. Summarise the main findings and explain important data limitations.

## 🧰 Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, analysis, and exploratory data analysis |
| Jupyter Notebook | Step-by-step, reproducible analysis |
| Pandas / NumPy | Data handling and calculations |
| Matplotlib / Seaborn | Exploratory charts and visual analysis |
| Power BI | Interactive dashboard and KPI reporting |
| DAX | Measures and calculations in the Power BI model |
| SQL concepts | Structured querying and analytical thinking |
| GitHub | Project version control and portfolio documentation |

## 🔄 Project Workflow

1. **Load data** – import the source CSV and inspect the dataset.
2. **Understand data** – review columns, data types, missing values, and duplicates.
3. **Clean data** – prepare usable records and retain the fields needed for analysis.
4. **Explore data** – compare sales by year, region, genre, platform, publisher, and title.
5. **Create measures** – define reusable calculations for Power BI.
6. **Build dashboard** – present KPIs, rankings, comparisons, and trends in Power BI.
7. **Communicate insights** – explain what the results show and where the data has limitations.

## 📊 Dataset and Analysis Scope

The project dashboard was prepared from a VGChartz 2024 video-game sales dataset.

The saved analysis outputs report:
- **64,016** rows in the original dataset.
- **17,570** rows retained for analysis after filtering to records with positive recorded total sales.
- **12,039** unique game titles.
- **39** platforms represented.

These figures describe the analysed subset and should not be interpreted as a complete census of every game released.

## 🔎 Key Findings

The saved analysis reports the following results for the retained records:

| Area | Finding |
|---|---:|
| Total recorded sales | 6,605.91 million copies |
| Leading genre | Sports — 1,187.51 million |
| Leading platform | PS2 — 1,027.76 million |
| Leading publisher | Electronic Arts — 1,157.30 million |
| Top-selling game | Grand Theft Auto V — 64.29 million combined |
| Peak year among years treated as complete | 2008 — about 538 million copies |

### Regional distribution

- North America: **50.7%**
- PAL: **29.0%**
- Japan: **10.4%**

The percentages are based on recorded regional sales in the analysed data.

### Critic scores and sales

Critic scores were available for **3,978** of the **17,570** analysed rows (about **22.6%**). The reported Pearson correlation was **0.29**, indicating a weak positive association. This does not establish that critic scores cause higher sales.

## ⚠️ Important Data Limitations

- The results describe records with positive recorded total sales, not every game in the original dataset.
- The analysis treats **2018** as the last complete year because coverage for 2019–2020 is very small. The later decline should not be described as proof of an industry-wide collapse.
- Sales are units sold in millions, not revenue, profit, or money.
- Critic-score coverage is limited, so score-related findings apply only to the rows with available scores.
- Correlation describes association; it does not prove cause and effect.

## 📁 Suggested Repository Organisation

For a clean and easy-to-navigate GitHub portfolio, organise the project files like this (keep the actual filenames you uploaded):

```text
Video-Game-Sales-Analytics/
│
├── README.md
│
├── data/
│   └── VideoGames_Cleaned.csv
│
├── notebooks/
│   └── Video_Game_Sales_Capstone_Notebook_FIXED(2).ipynb
│
├── powerbi/
│   ├── Build_Guide.txt
│   ├── Measures.dax
│   └── Video_Game_Dark_Blue_Theme.json
│
└── images/
    └── dashboard-screenshot.png
```

This is the recommended layout. If your uploaded filenames differ, retain your real filenames and update the paths in this section to match.

## 🚀 How to Explore the Project

1. Start with the notebook in the `notebooks/` folder to understand the data preparation and analysis.
2. Review the cleaned CSV in the `data/` folder.
3. Open the Power BI build guide and DAX measures in the `powerbi/` folder.
4. Apply the supplied theme in Power BI if you want to use the project's dark-blue styling.
5. Open the Power BI report in Power BI Desktop once the report file has been added to the repository.

**Note:** A Power BI `.pbix` report is a separate deliverable. The notebook, CSV, DAX measures, and theme file do not themselves contain a ready-to-open PBIX report.

## 👨‍💻 Project Author

**Ganesh Singh**

Video Game Sales Analytics — Capstone Project

---

*This README documents the analysis outputs and project materials. Update the repository structure and dashboard screenshot paths if your final uploaded filenames or folders are different.*
