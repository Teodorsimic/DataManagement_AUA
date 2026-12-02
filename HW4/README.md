# Homework 4 — Data Visualization (Aviation, `travel.sqlite`)

**Teodor Simic · Group 11 · MSMA329 Data Management · AUA, Fall 2026**

This homework builds on the SQL exploratory analysis of the HW3. The insights found with
SQLite queries are turned into 15 visualizations for the client, each one followed by a
written comment (*Finding* + *Business implication*).

## Content

|File|Description|
|-|-|
|`HW4\_Teodor\_Simic.ipynb`|Notebook with all queries, the 15 visualizations and their comments (executed, outputs visible)|
|`README.md`|This file|

### The 15 visualizations

|#|Library|Chart|Question answered|
|-|-|-|-|
|1|Matplotlib|Horizontal bar chart|Which aircraft types are cancelled most often?|
|2|Matplotlib|Horizontal bar chart|Which routes generate the most revenue?|
|3|Matplotlib|Bars + line (two y-axes)|Are expensive bookings groups?|
|4|Matplotlib|Grouped bar chart|Cabin classes: share of passengers vs. share of revenue|
|5|Matplotlib|Donut chart|How much revenue is earned vs. not yet flown?|
|6|Seaborn|Heatmap|Revenue by aircraft type and cabin class|
|7|Seaborn|Violin plot|Fare distribution by cabin class|
|8|Seaborn|Pair plot|Links between flight duration, passengers and fares|
|9|Seaborn|Grouped bar plot|Load factor by aircraft type and cabin class|
|10|Seaborn|Histogram (log scale)|How are departure delays distributed?|
|11|Plotly|Bubble map|Revenue by departure airport (network map)|
|12|Plotly|Time series with range slider|Daily bookings over time|
|13|Plotly|Sunburst|Revenue breakdown: aircraft size → model → cabin|
|14|Plotly|Bubble scatter|All routes: passengers vs. average fare|
|15|Plotly|Stacked bar chart|Data coverage: flights with and without tickets|

## How to run

1. Put `travel.sqlite` in the same folder as the notebook. The database is not included
in this repository: it was sent by email to each group member.
2. Open the notebook in Jupyter and run `Kernel → Restart \& Run All`.

The database is opened in **read-only** mode, so the client's file is never modified.

**Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly` (all included in Anaconda).

**Note on Plotly:** Graphs 11–15 are interactive (hover, zoom, legend filters, range slider).
GitHub's notebook preview may not display them; open the notebook in Jupyter to use them.

## Data caveats

* The data is a snapshot taken in mid-August 2017 (bookings from 21 June to 15 August,
flights from 16 July to 14 September): seasonality cannot be studied.
* About one flight in three has no ticket in the database (Graph 15), so the database is
probably a sample of bookings. Shares, averages and rankings are reliable; absolute totals
(revenue, passengers, load factors) are probably underestimated.

## Use of AI

\## Use of AI



This homework was developed with \*\*Claude (Anthropic)\*\* as a coding assistant, as allowed by

the assignment. The analysis questions and insights come from my HW3 (SQL exploration of

`travel.sqlite`); all queries and charts were run on the real database and checked by me.



\*\*Working method.\*\* The work started with a three-step method for each graph:

1\. \*\*Base version\*\* — I wrote or completed the query and the basic chart (data, title, axis labels), and Claude reviewed it and pointed out the errors to fix;

2\. \*\*Design layer\*\* — Claude added the visual design (colours, labels, reference lines, layout) according to what I wanted to see and explained each added line;

3\. \*\*Comment\*\* — the \*Finding\* and \*Business implication\* were written from the outputs of the chart and reviewed.



\*\*Claude's role:\*\* explanation of the Matplotlib, Seaborn and Plotly syntax, chart design,

code for graphs, first drafts of the comments, debugging and final review.

\*\*My role:\*\* \*\*My role:\*\* choice of the insights (from my HW3); for graphs 1–4, writing or completing the base query and chart; execution and verification of every query and chart on the real data; validation of each graph before moving to the next one.

