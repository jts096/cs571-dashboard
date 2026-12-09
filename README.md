# Video Game Sales Dashboard (CS571 Final Project)

An interactive D3 dashboard for exploring video game sales: a line chart of sales trends over time, linked to a bar chart that ranks the top genre–platform combinations in any year you click.

**Live demo:** https://jts096.github.io/cs571-dashboard/

## How to run locally
No build step. The page loads `vg.csv`, so it must be served over http: double-clicking `index.html` (a `file://` page) will not work. Start a local server in this folder using any one of these:

- **Python (macOS/Linux):** `python3 -m http.server 5500`
- **Python (Windows):** `python -m http.server 5500`
- **Node:** `npx serve .` (use the URL it prints)
- **VS Code:** right-click `index.html` > *Open with Live Server* (needs the Live Server extension)

Then open http://localhost:5500. An internet connection is needed to load D3 v7 from the jsDelivr CDN.

## Data
- **Source:** Kaggle "Video Game Sales" (https://www.kaggle.com/datasets/anandshaw2001/video-game-sales/data), public.
- **Contents:** 16,598 games, one row per game, ranked by global sales. Attributes: Name, Platform, Year, Genre, Publisher, and sales in millions of copies for NA, EU, JP, Other, and Global (Global = sum of the four regions).
- **Cleaning:** 271 rows have no Year and 58 have no Publisher (stored as the string "N/A"); these are dropped where the missing field is needed. Only 4 games are dated after 2016, so 2016 is treated as the last year and is a partial year.
- **Limitations:** sales are copies sold, not revenue or price, so nothing here measures market value. Games with very low sales in a region are recorded as 0, so niche and indie titles are under-represented. The data ends in 2016 and cannot speak to recent years.

## Users and problem
- **Video game producer:** wants to know which genre and platform combinations sell best so they can choose what to build next and defend a proposal to publishers.
- **Economist:** wants to see how the market evolved over time and how regions and genres differ, to find trends before writing a report.

Visualization fits because both users are looking for patterns (trends over time, rankings among many categories) that are hard to see in a 16,000-row table.

## Design
| View | Purpose | Encoding |
|---|---|---|
| Line chart (main view) | Trends in global sales over release year | x = year, y = sales (millions of copies), color = region / genre / platform |
| Bar chart | Top 10 genre–platform combinations for the selected year | length = total global sales that year, color = genre, sorted descending |

**Interactions**
- Toggle the line chart grouping between **Region**, **Genre** (top 10) and **Platform** (top 10).
- Drag the brush under the line chart to **zoom** the time range (Reset zoom to undo).
- Hover a line for **details on demand** and to highlight a series via the legend.
- **Click a year** to link the bar chart to it; click it again (or the chip) to deselect.
- Hover a bar for the genre · platform, total sales, and that combination's top-selling game.

Genre colors are fixed by overall sales rank, so a genre keeps the same color in both views.

