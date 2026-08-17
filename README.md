# CRISP-DM Phase 4: Visualizing Netflix Weekly Data. Part 1: Line Charts

In the previous phase, we cleaned and standardized the Netflix Weekly Data. We will now create visualizations to identify audience trends, popular titles, content longevity, and differences between categories.


## Learning objectives

By the end of this tutorial, you will be able to:

- create and customize interactive line charts with Plotly Express;
- group and filter data for temporal analysis;
- interpret visual patterns to generate business insights.

## Business question

Our merchandising company needs to identify when audience interest increases and which Netflix categories and titles show strong or sustained popularity. By analyzing audience trends over time, the company can select promising titles and determine the best moment to develop and promote merchandise.

---

## 1. Load the libraries

We will use Pandas to handle the data and Plotly Express to create interactive visualizations.

```python
import pandas as pd
import plotly.express as px
```

---

## 2. Load the cleaned dataset

Upload `netflix_weekly_clean.csv` to Google Colab and load it into a pandas DataFrame.

```python
df = pd.read_csv("netflix_weekly_clean.csv")
df.info()
```

---

## 3. Line chart: Weekly audience over time

A line chart shows how a numerical variable changes over time.

We will calculate the total `weekly_views` for each `week` to examine how Netflix's Top 10 audience changes over time.

- **X-axis:** `week`
- **Y-axis:** Total `weekly_views`
- **Business question:** During which weeks did Netflix content attract the largest audiences?

First, convert the `week` column into a Date value.
```python
df["week"] = pd.to_datetime(df["week"])
```
Next, we group all rows by `week` and sum the values in the column `weekly_views`. 

```python
weekly_audience = (df.groupby("week", as_index=False)["weekly_views"].sum())
print(weekly_audience)
```

For example, if the original DataFrame contains the following records:

```text
         week  category  weekly_rank  show_title  weekly_views
0  2026-08-02         1            1     Movie A            10
1  2026-08-02         1            2     Movie B             8
2  2026-08-02         2            1     Movie C             6
3  2026-08-09         1            1     Movie D            12
4  2026-08-09         2            1     Movie E             9
```

After executing the code, we will obtain:

```text
         week  weekly_views
0  2026-08-02            24
1  2026-08-09            21
```

The `as_index=False` argument indicates that `week` remains a column instead of becoming the DataFrame index:


Now, we create the line graph:
```python
fig_line_1 = px.line(
    weekly_audience,
    x="week",
    y="weekly_views",
    title="Netflix Weekly Audience Over Time",
    labels={"week": "Week", "weekly_views": "Weekly Views"},
)
fig_line_1.show()
```
The parameters used in `px.line()` are:

`weekly_audience` is the DataFrame containing the summarized data.

`x="week"` selects the variable displayed on the horizontal axis.

`y="weekly_views"` selects the numerical variable displayed on the vertical axis.

`title` defines the title displayed above the chart.

`labels` replaces the original column names with clearer labels.


### Tuning the graph

The line function accepts the following optional arguments:

`markers=True` displays a marker for every weekly observation.

`template="plotly_dark"` applies a visual theme. Check the following options:  'ggplot2', 'seaborn', 'simple_white', 'plotly', 'plotly_white', 'plotly_dark', 'presentation', 'xgridoff', 'ygridoff', 'gridon', 'none'

Add the following code for centering the chart title:

```python
fig_line_1.update_layout(title_x=0.5)
```

---

## 4. Multiple-line chart: Weekly audience by category

We will calculate the total `weekly_views` for each `week` and `category` to compare how the audience of each Netflix category changes over time.

- **X-axis:** `week`
- **Y-axis:** Total `weekly_views`
- **Lines:** `category`
- **Business question:** How does the weekly audience differ among Netflix content categories?


First, group all rows by `week` and `category`, and sum the values in the `weekly_views` column.

```python
weekly_category_audience = df.groupby(["week", "category"], as_index=False)["weekly_views"].sum()
print(weekly_category_audience)
```

For example, if the original DataFrame contains the following records:

```text
         week  category  weekly_rank  show_title  weekly_views
0  2026-08-02         1            1     Movie A            10
1  2026-08-02         2            1     Movie D             6
2  2026-08-02         1            2     Movie B             8
3  2026-08-02         2            2     Movie E             4
4  2026-08-02         1            3     Movie C             7
5  2026-08-09         1            1     Movie F            12
```

The first combination of `week` and `category` contains three records, the second contains two records, and the third contains one record.

After executing the code, we will obtain:

```text
         week  category  weekly_views
0  2026-08-02         1            25
1  2026-08-02         2            10
2  2026-08-09         1            12
```

The `as_index=False` argument indicates that `week` and `category` remain columns instead of becoming part of the DataFrame index.


Now, create the line graph:

```python
fig_line_2 = px.line(
    weekly_category_audience,
    x="week",
    y="weekly_views",
    title="Weekly Netflix Audience by Category",
    labels={
        "week": "Week",
        "weekly_views": "Weekly Views",
        "category": "Category"
    },
    markers = True,
    template="plotly_dark"
)
fig_line_2.update_layout(title_x=0.5)
fig_line_2.show()
```

### Tuning the graph

The `px.line()` function accepts the following optional arguments:

`color="category"` creates a separate line and assigns a different color to each category.

`color_discrete_sequence=px.colors.qualitative.Pastel` changes the color palette used for the category lines. Other options include `Plotly`, `D3`, `Bold`, `Set1`, `Set2`, `Set3`, `Dark24`, `Light24`, `Safe`, and `Vivid`.

`animation_frame="category"` creates one animation frame for each category. The categories will be displayed one at a time instead of simultaneously.

---

## 5. Multiple-line chart: Monthly audience by year

We will calculate the total `weekly_views` for each month and year to compare Netflix's monthly audience across different years.

- **X-axis:** `month`
- **Y-axis:** Total `weekly_views`
- **Lines:** `year`
- **Business question:** How does Netflix's monthly audience change from one year to another?

Since `week` is already a date, we can extract its year, month, and day. The following instructions extract them from the `week` column and add them to `df` as three new columns. The original `week` column is preserved.

```python
df["year"] = df["week"].dt.year
df["month"] = df["week"].dt.month
df["day"] = df["week"].dt.day
```

Next, group all rows by `year` and `month`, and sum the values in the `weekly_views` column:

```python
monthly_audience = df.groupby(["year", "month"], as_index=False)["weekly_views"].sum()
print(monthly_audience)
```

For example, if the original DataFrame contains the following records:

```text
         week  category  weekly_rank  show_title  weekly_views
0  2025-08-03         1            1     Movie A            10
1  2025-08-10         1            1     Movie B             8
2  2025-08-17         2            1     Movie C             7
3  2026-08-02         1            1     Movie D             6
4  2026-08-09         2            1     Movie E             4
5  2026-09-06         1            1     Movie F            12
```

After executing the code, we will obtain:

```text
   year  month  weekly_views
0  2025      8            25
1  2026      8            10
2  2026      9            12
```

The `as_index=False` argument indicates that `year` and `month` remain columns instead of becoming part of the DataFrame index.

Although `year` contains numbers, its values identify different groups. Convert the summarized column to text so Plotly creates a separate line for each year:

```python
monthly_audience["year"] = monthly_audience["year"].astype(str)
```

Now, create the line graph:

```python
fig_line_3 = px.line(
    monthly_audience,
    x="month",
    y="weekly_views",
    title="Monthly Netflix Audience by Year",
    labels={
        "month": "Month",
        "weekly_views": "Monthly Views",
        "year": "Year"
    },
    markers=True,
    template="plotly_dark",
    color="year"
)
fig_line_3.update_layout(title_x=0.5)
fig_line_3.show()
```

The parameters used in `px.line()` are:

`monthly_audience` is the DataFrame containing the summarized data.

`x="month"` selects the month displayed on the horizontal axis.

`y="weekly_views"` selects the total monthly views displayed on the vertical axis.

`color="year"` creates a separate line and assigns a different color to each year.

`title` defines the title displayed above the chart.

`labels` replaces the original column names with clearer labels.

### Tuning the graph

The `line` function accepts the following optional arguments:

`markers=True` displays a marker for each monthly observation.

`template="plotly_dark"` applies a visual theme. Available options include `'ggplot2'`, `'seaborn'`, `'simple_white'`, `'plotly'`, `'plotly_white'`, `'plotly_dark'`, `'presentation'`, `'xgridoff'`, `'ygridoff'`, `'gridon'`, and `'none'`.

`color_discrete_sequence=px.colors.qualitative.Pastel` changes the color palette used for the year lines. Other options include `Plotly`, `D3`, `Bold`, `Set1`, `Set2`, `Set3`, `Dark24`, `Light24`, `Safe`, and `Vivid`.

`animation_frame="year"` creates one animation frame for each year. The years will be displayed one at a time instead of simultaneously.

Add the following code to display integer month values from 1 to 12:

```python
fig_line_3.update_xaxes(range=[1,12], dtick=1)
```

---

## 6. Business question: Are the titles in the latest week gaining or losing audience?

Netflix publishes four independent Top 10 rankings for each week: Films (English), Films (Non-English), TV (English), and TV (Non-English). Therefore, each week contains 40 records. First, select one content category to analyze its ten ranked titles:

```python
selected_category = 1
category_data = df[df["category"] == selected_category]
print(category_data)
```

Find the most recent week in the dataset:
```python
latest_week = df["week"].max()
```

Filter the ten titles appearing in the most recent ranking for the chosen category:

```python
latest_ranking = category_data[category_data["week"] == latest_week]
print(latest_ranking)
```

Filter the original DataFrame to keep all historical records belonging to the selected titles and category:

```python
title_history = category_data[
    category_data["show_title"].isin(latest_ranking["show_title"])
].sort_values("week")
```

The `isin(latest_ranking["show_title"])` instruction keeps only records whose `show_title` appears in the latest Top 10. Since no date restriction is applied, `title_history` contains every previous appearance of those titles in the ranking.

Now, create the line chart:

```python
fig_line_4 = px.line(
    title_history,
    x="week",
    y="weekly_views",
    color="show_title",
    markers=True,
    title="Audience Trends of the Latest Top 10 Titles",
    labels={
        "week": "Week",
        "weekly_views": "Weekly Views",
        "show_title": "Title"
    },
    template="plotly_white"
)

fig_line_4.update_layout(title_x=0.5)
fig_line_4.show()
```

A rising line indicates increasing weekly audience, while a descending line indicates decreasing audience. 

---

## Checkpoint: Create your own line charts

Create a line chart for each question and use the graph to write a short business insight.

### 1. Which month accumulates the most views?

**Business question:** During which calendar month does Netflix content accumulate the largest audience across all available years?

**Hint:** Group all records by `month` and calculate the sum of `weekly_views`.


### 2. Which week of the year accumulates the most views?

**Business question:** During which week number does Netflix content attract the largest audience across all available years?

**Hint:** First, add the week number as a new column:

```python
df["week_number"] = df["week"].dt.isocalendar().week
```

Then group the records by `week_number` and calculate the sum of `weekly_views`.


### 3. Which category attracts the largest monthly audience?

**Business question:** Which Netflix category has the strongest audience during each month of the year?

**Hint:** Group the records by `month` and `category`, and calculate the sum of `weekly_views`. Use `color="category"` to create one line for each category.


### 4. How do average views change from rank 1 to rank 10?

**Business question:** How much does the typical audience decrease between the first and tenth positions in the Netflix Top 10?

**Hint:** Group the records by `weekly_rank` using the same `groupby()` procedure applied in the previous exercises, but use `mean()` instead of `sum()` to calculate the average `weekly_views` for each ranking position. Use `weekly_rank` on the X-axis.


### 5. Are the titles in the latest week gaining or losing audience?

**Business question:** Are the titles appearing in the most recent Top 10 increasing, maintaining, or losing their weekly audience?

**Hint:** Repeat the procedure of point 6 for each category.


### 6. How has the audience of the ten most-viewed titles changed over time?

**Business question:** Which ten titles accumulated the most views within the selected category and may therefore have the greatest merchandising potential?

**Hint:** Group the records by `show_title`, calculate the accumulated `weekly_views`, sort the results from highest to lowest, and select the first ten titles:

```python
top_10_titles = (
    category_data
    .groupby("show_title", as_index=False)["weekly_views"].sum()
    .sort_values("weekly_views", ascending=False)
    .head(10)
)
```

------

## Expected result
At the end of this activity, you should be able to:

- create interactive line charts using Plotly Express;
- group and summarize data before creating a visualization;
- create single and multiple-line charts;
- analyze how numerical variables change over time;
- compare trends among categories, years, and titles; and
- identify and communicate business insights supported by the visualizations.

---

## Sources

- Netflix, *Top 10*:  
  <https://www.netflix.com/tudum/top10>
- Plotly, *Plotly Express Documentation*:  
  <https://plotly.com/python/plotly-express/>
- CRISP-DM course material, Phase 4: Modeling.
