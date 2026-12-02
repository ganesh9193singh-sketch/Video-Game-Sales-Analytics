VIDEO GAME SALES ANALYTICS — POWER BI BUILD GUIDE
==================================================

PROJECT DATA
------------
Raw source: data/raw/vgchartz-2024.csv
Dashboard source: data/cleaned_video_game_sales.csv
Raw catalogue: 64,016 rows and 14 columns.
Sales analysis table: 17,570 rows and 13 columns.
Sales units: millions of copies sold (not revenue).

The Python notebook prepares the dashboard dataset. Use the cleaned CSV for the report. Keep blank critic scores and regional sales blank; do not replace unknown values with zero.

1. IMPORT THE CLEANED DATA
--------------------------
1. Open Power BI Desktop.
2. Select Home > Get data > Text/CSV.
3. Select data/cleaned_video_game_sales.csv.
4. Choose Transform Data to inspect the preview.
5. Check data types:
   - title, console, genre, publisher, developer: Text
   - critic_score, total_sales, na_sales, jp_sales, pal_sales, other_sales: Decimal Number
   - release_date: Date
   - release_year: Whole Number
6. Select Close & Apply.
7. In the Fields pane, rename the table to VideoGames if it has another name.

2. ADD DAX MEASURES
-------------------
Select Modeling > New measure. Add each measure from Measures.dax separately.
Format sales measures as decimal numbers with 2 decimal places.
Format regional share measures as percentages.
Format Average Critic Score with 1 decimal place.

3. PAGE 1 — SALES OVERVIEW
--------------------------
Page format: 16:9 widescreen.
Choose a consistent report background, card background, accent colour, and readable text colour in the Power BI Format pane.

Header:
  Title: VIDEO GAME SALES ANALYTICS
  Subtitle: Global Sales | Genre | Console | Release Trends

KPI cards:
  - Total Sales (M)
  - Game Entries
  - Unique Game Titles
  - Publisher Count

Visuals:
  A. Bar chart — Total Sales by Genre
     Axis: genre
     Values: Total Sales (M)
     Sort: descending

  B. Bar chart — Top 10 Consoles
     Axis: console
     Values: Total Sales (M)
     Visual filter: Top N = 10 by Total Sales (M)

  C. Line chart — Global Sales by Release Year
     X-axis: release_year
     Y-axis: Sales Through 2018 (M)
     Filter out blank years and sort ascending.
     This measure excludes release years after 2018 because later coverage is incomplete.

  D. Regional sales comparison
     Compare North America Sales (M), Japan Sales (M), PAL Sales (M), and Other Region Sales (M).
     Use a clustered column chart or a simple four-row region table. Do not use four separate measures as a donut legend without a Region category column.
     Regional values are incomplete, so their combined total may be lower than Total Sales (M).

Slicers:
  - genre
  - console
  - release_year

4. PAGE 2 — GAME & PUBLISHER DETAIL
----------------------------------
KPI cards:
  - North America Sales (M)
  - Japan Sales (M)
  - PAL Sales (M)
  - Other Region Sales (M)

Visuals:
  A. Bar chart — Top 10 Publishers
     Axis: publisher
     Values: Total Sales (M)
     Visual filter: Top N = 10 by Total Sales (M)

  B. Bar chart — Top 10 Game Titles
     Axis: title
     Values: Total Sales (M)
     Visual filter: Top N = 10 by Total Sales (M)
     This sums title sales across console releases.

  C. Scatter chart — Critic Score vs Total Sales
     X-axis: critic_score (Average)
     Y-axis: total_sales (Sum)
     Details: title
     Filter out blank critic_score.
     Explain this as an association, not proof of cause and effect.

Slicers:
  - genre
  - console
  - publisher

5. VALIDATE THE REPORT
----------------------
Before submitting, clear all slicers and check:
- Total Sales (M) is approximately 6,605.91.
- Game Entries is 17,570.
- Unique Game Titles is 12,039.
- Publisher Count is 640.
- Sports is the leading genre (about 1,187.5M).
- PS2 is the leading console (about 1,027.8M).
- Electronic Arts is the leading publisher (about 1,157.3M).
- The yearly chart stops at 2018.
- Every slicer filters the intended visuals.
- Labels, units, sorting, blank handling, and tooltips are correct.
- Regional totals are not presented as complete global sales.

Save the report as a PBIX file in this folder only after validating it in Power BI Desktop. The repository does not yet contain a completed, validated PBIX report.

IMPORTANT
---------
The notebook, cleaned CSV, and DAX measures are the report source materials. A PBIX file must be created and checked in Power BI Desktop; editing repository documentation cannot verify Power BI visuals or slicer behaviour.
