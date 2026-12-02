# Data Dictionary

The cleaned dashboard CSV contains 13 columns.

| Column | Meaning | Suggested Power BI type |
|---|---|---|
| title | Video game title | Text |
| console | Console or platform | Text |
| genre | Game genre | Text |
| publisher | Publishing company | Text |
| developer | Game developer | Text |
| critic_score | Critic rating (out of 10), when available | Decimal number |
| total_sales | Total recorded copies sold, in millions | Decimal number |
| na_sales | North America sales, in millions | Decimal number |
| jp_sales | Japan sales, in millions | Decimal number |
| pal_sales | PAL-region sales, in millions | Decimal number |
| other_sales | Other-region sales, in millions | Decimal number |
| release_date | Game release date | Date |
| release_year | Year of release | Whole number |

## Interpretation

- Sales fields are in millions of copies, not currency.
- Blank critic scores or regional sales mean the value is not available in the source; they are not automatically zero.
- A row represents a game/platform release record. The same title can appear on multiple consoles.
