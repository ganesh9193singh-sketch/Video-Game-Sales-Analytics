# 🎮 Video Game Sales Analytics

**Capstone Project | Python • Jupyter Notebook • Power BI • DAX**

An end-to-end analysis of video game sales across genres, consoles, publishers, regions, and release years. Python is used for data preparation and exploratory analysis; Power BI is the planned interactive reporting tool.

> **Units:** Sales values represent estimated copies sold in **millions of units**. They are not revenue or profit.

## Project at a glance

| Item | Details |
|---|---|
| Raw source | VGChartz 2024 video game sales dataset |
| Raw dataset | 64,016 rows × 14 columns |
| Sales analysis dataset | 17,570 rows × 13 columns |
| Main notebook | `notebooks/Video_Game_Sales_Capstone_MERGED.ipynb` |
| Dashboard source | `data/cleaned_video_game_sales.csv` |
| Tools | Python, Pandas, NumPy, Matplotlib, Jupyter, Power BI, DAX |

## Repository structure

```text
Video-Game-Sales-Analytics/
├── .gitignore
├── README.md
├── requirements.txt
├── data/
│   ├── cleaned_video_game_sales.csv
│   └── raw/
│       └── vgchartz-2024.csv
├── notebooks/
│   └── Video_Game_Sales_Capstone_MERGED.ipynb
├── powerbi/
│   ├── Build_Guide.md
│   └── Measures.dax
└── docs/
    └── DATA_DICTIONARY.md
```

## Quick links

- [Analysis notebook](notebooks/Video_Game_Sales_Capstone_MERGED.ipynb)
- [Cleaned dashboard dataset](data/cleaned_video_game_sales.csv)
- [Raw source dataset](data/raw/vgchartz-2024.csv)
- [Power BI build guide](powerbi/Build_Guide.md)
- [DAX measures](powerbi/Measures.dax)
- [Data dictionary](docs/DATA_DICTIONARY.md)

## Project objectives

1. Inspect the source dataset and its data quality.
2. Review missing values, exact duplicate rows, data types, and publisher-name variations.
3. Prepare a sales analysis table without treating missing sales as zero.
4. Compare sales by genre, console, publisher, title, region, and release year.
5. Build an interactive Power BI report and validate its results against the notebook.
6. Explain findings and source-data limitations accurately.

## Analysis workflow

1. Load the raw CSV and inspect its dimensions, columns, and data types.
2. Review missing values and exact duplicate rows.
3. Standardise text and selected publisher names.
4. Keep records with reported positive total sales for the sales analysis table.
5. Save the cleaned data to `data/cleaned_video_game_sales.csv`.
6. Explore genre, console, publisher, title, yearly, regional, and critic-score patterns.
7. Load the cleaned CSV into Power BI and create the measures and visuals described in the build guide.

## Key findings

The committed notebook's saved analysis results report:

| Metric | Result |
|---|---:|
| Total recorded sales | 6,605.91 million copies |
| Game-platform records analysed | 17,570 |
| Unique game titles | 12,039 |
| Publishers | 640 |
| Leading genre | Sports — 1,187.5 million copies |
| Leading console | PS2 — 1,027.8 million copies |
| Leading publisher | Electronic Arts — 1,157.3 million copies |
| Top title (sales combined across platforms) | Grand Theft Auto V — 64.3 million copies |
| Highest recorded sales year through 2018 | 2008 — 538.1 million copies |

Critic scores were available for 3,978 sales records. The notebook reports a Pearson correlation of **0.29** between critic score and total sales. This is an association, not evidence that critic scores cause sales.

## Power BI dashboard status

The repository currently contains the cleaned dataset, DAX measures, and a build guide. **A completed and Power BI Desktop-validated PBIX report is not yet included.** Follow [the build guide](powerbi/Build_Guide.md), validate the visuals and slicers in Power BI Desktop, then add the final PBIX to `powerbi/`.

The planned report includes:
- KPI cards for total sales, game entries, unique titles, and publishers.
- Sales by genre, console, publisher, and game title.
- Yearly sales through 2018.
- Regional sales comparisons.
- Slicers for genre, console, publisher, and release year.

## Run the notebook

Use Python 3.10 or newer.

1. Download or clone this repository.
2. Keep the raw CSV at `data/raw/vgchartz-2024.csv`.
3. Open a terminal in the repository root.
4. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Start Jupyter:

   ```bash
   jupyter notebook
   ```

6. Open `notebooks/Video_Game_Sales_Capstone_MERGED.ipynb` and run the cells from top to bottom.

The notebook searches the current folder and its parent folders for the repository's `data/raw/` directory. It saves the cleaned CSV to `data/cleaned_video_game_sales.csv`. If the raw CSV is missing, the notebook displays an error explaining where to place it.

## Data limitations

- VGChartz sales figures are estimates, not audited official company numbers.
- Many catalogue records have no reported total sales. The sales analysis covers only records with positive reported total sales.
- Missing critic scores and regional values are kept blank; blank does not mean zero.
- Regional totals can be lower than total sales because regional values are missing for some records.
- Later release-year coverage is incomplete. The yearly comparison is limited to 2018 and cannot establish the size of today's market.
- Publisher-name standardisation uses a documented manual mapping.
- Correlation does not prove causation.
- Sales are copies sold in millions, not money, revenue, or profit.

## Dataset source

[Kaggle — Video Game Sales 2024](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024)

## Author

**Ganesh Singh**  
Video Game Sales Analytics — Capstone Project
