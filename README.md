# 🎮 Video Game Sales Analytics

**Capstone Project | Python • Jupyter Notebook • Power BI • DAX**

An end-to-end data analytics project that explores video game sales across genres, consoles, publishers, regions, and release years. The project uses Python for data preparation and exploratory analysis, then Power BI for interactive reporting.

> **Important:** Sales values represent estimated copies sold in **millions of units**. They are not revenue or profit.

## Project at a glance

| Item | Details |
|---|---|
| Raw source file | VGChartz 2024 video game sales dataset |
| Raw dataset size | 64,016 rows × 14 columns |
| Sales records used | 17,570 rows × 13 columns |
| Main analysis tools | Python, Pandas, NumPy, Matplotlib |
| Dashboard tool | Microsoft Power BI Desktop |
| Dashboard calculations | DAX |
| Main notebook | `notebooks/Video_Game_Sales_Capstone_MERGED.ipynb` |

The notebook keeps the full catalogue available for data-quality checks and creates a sales analysis table from records with reported positive total sales. The cleaned CSV is the dashboard handoff file.

## Project objectives

1. Understand the structure and quality of the VGChartz dataset.
2. Check missing values, duplicate records, data types, and inconsistent publisher names.
3. Prepare a consistent dataset for sales analysis.
4. Compare sales by genre, console, publisher, game title, region, and release year.
5. Build an interactive Power BI report with KPI cards, charts, and slicers.
6. Explain the findings and the limitations of the source data clearly.

## Repository structure

```text
Video-Game-Sales-Analytics/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── cleaned_video_game_sales.csv
│   └── raw/
│       └── vgchartz-2024.csv
│
├── notebooks/
│   └── Video_Game_Sales_Capstone_MERGED.ipynb
│
├── powerbi/
│   ├── Video Game Sales Analysis - By Ganesh Singh.pbix
│   ├── Build_Guide.md
│   ├── Measures.dax
│   └── VideoGame_Dark_Blue_Theme.json
│
└── docs/
    └── DATA_DICTIONARY.md
```

## Quick links

- [Main analysis notebook](notebooks/Video_Game_Sales_Capstone_MERGED.ipynb)
- [Cleaned dashboard dataset](data/cleaned_video_game_sales.csv)
- [Original raw dataset](data/raw/vgchartz-2024.csv)
- [Power BI report](powerbi/Video%20Game%20Sales%20Analysis%20-%20By%20Ganesh%20Singh.pbix)
- [Power BI build guide](powerbi/Build_Guide.md)
- [DAX measures](powerbi/Measures.dax)
- [Dark-blue Power BI theme](powerbi/VideoGame_Dark_Blue_Theme.json)
- [Dataset data dictionary](docs/DATA_DICTIONARY.md)

## Tools and technologies

- **Python:** analysis and data preparation.
- **Pandas:** reading, cleaning, grouping, and summarising tabular data.
- **NumPy:** numerical operations.
- **Matplotlib:** charts in the notebook.
- **Jupyter Notebook:** step-by-step project workflow, including WHY, CODE MEANING, and a simple explanation to present.
- **Power BI Desktop:** dashboard pages, KPI cards, charts, and slicers.
- **DAX:** reusable measures for sales and regional comparisons.
- **GitHub:** project storage, version history, and documentation.

## Analysis workflow

1. Load the raw CSV and inspect its dimensions, columns, and data types.
2. Review missing values and exact duplicate rows.
3. Standardise publisher names and validate the required fields.
4. Keep records with reported total sales and exclude zero-sales records from the sales analysis table.
5. Save the cleaned analysis dataset as `data/cleaned_video_game_sales.csv`.
6. Explore genre, console, publisher, title, release-year, regional, and critic-score patterns.
7. Load the cleaned CSV into Power BI and create the dashboard measures and visuals.

## Key findings from the notebook

The saved notebook outputs report the following results for the sales analysis table:

| Metric | Result |
|---|---:|
| Total recorded sales | 6,605.91 million copies |
| Game-platform records analysed | 17,570 |
| Unique game titles | 12,039 |
| Publishers | 640 |
| Top genre | Sports — 1,187.5 million copies |
| Top console | PS2 — 1,027.8 million copies |
| Top publisher | Electronic Arts — 1,157.3 million copies |
| Top-selling title (combined across platforms) | Grand Theft Auto V — 64.3 million copies |
| Highest sales year through 2018 | 2008 — 538.1 million copies |

Critic scores were available for 3,978 sales records. The notebook reports a Pearson correlation of **0.29**, which is a positive association but does not prove that critic scores cause higher sales.

## Power BI dashboard

The Power BI build guide and DAX measures are in the `powerbi/` folder.

Suggested report content:

- KPI cards for total sales, game entries, unique titles, and publishers.
- Sales by genre.
- Top 10 consoles.
- Top 10 publishers.
- Sales by release year, with the trend limited to 2018.
- Regional sales comparison (North America, Japan, PAL, and Other).
- Top-selling game titles.
- Slicers for genre, console, and release year.

The supplied PBIX is included as a project file. Please open it in Power BI Desktop and refresh/check the visuals on your computer before treating it as a verified final report; this repository update does not certify that the PBIX has been tested in Desktop.

## Run the Python notebook

1. Install Python 3 and Jupyter Notebook or use VS Code with the Jupyter extension.
2. Install the packages listed in `requirements.txt`.
3. Keep the raw CSV in `data/raw/` and the notebook in `notebooks/`.
4. Open the notebook and follow its sections from top to bottom.
5. The notebook's original saved output refers to a local Windows path. If you run it on another computer, update the input/output folder setting near the beginning of the notebook to your local project folders.
6. Use `data/cleaned_video_game_sales.csv` as the Power BI data source.

## Data limitations

- VGChartz figures are estimates and should not be described as audited official sales.
- Many games in the raw catalogue have no reported total sales. The sales analysis therefore covers only records with positive reported total sales.
- Missing critic scores and regional values should remain blank when unknown; blank does not mean zero.
- Later release years have incomplete sales coverage. The notebook limits the yearly peak comparison to 2018.
- Correlation is not causation.
- Sales are copies sold in millions, not money, revenue, or profit.

## Dataset source

The project proposal identifies the Kaggle dataset as the VGChartz 2024 Video Game Sales dataset:

[Kaggle — Video Game Sales 2024](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024)

## Author

**Ganesh Singh**  
Video Game Sales Analytics — Capstone Project
