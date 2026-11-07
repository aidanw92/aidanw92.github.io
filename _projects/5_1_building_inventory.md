---
name: Building Inventory Data Visualization
tools: [Python, HTML, vega-lite]
image: assets/pngs/cars.png
description: An interactive exploration of Illinois building inventory data using Altair and Python.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

Exploring the Illinois Building Inventory

This project uses the Illinois Building Inventory dataset to explore patterns in public building ownership and construction across Illinois. By using Python and Altair, I created two visualizations examining the distribution of government agencies across counties and the historical construction patterns of buildings managed by different agencies.

Visualization 1: Number of Agencies by County

This bar chart displays the number of unique government agencies represented in each Illinois county. The horizontal axis represents County as an ordinal variable, while the vertical axis represents Number of Agencies as a quantitative variable. Each bar represents a county

The chart includes interactive selection and highlighting. Clicking a bar selects that county. When one county is selected, the opacity of unselected bars decreases, making it easier to focus on individual counties and compare their agency counts.

I thought that Cook County would far and away have the most agencies, but I completely forgot about Sangamon County, which is where Springfield is. Otherwise, the distribution is pretty normal, but still cool to look at.
 
<vegachart schema-url="{{ site.baseurl }}/assets/json/agency_chart.json" style="width: 100%"></vegachart>

Visualization 2: Building Construction by Agency Over Time

This line chart examines the number of buildings constructed by different government agencies between 1920 and 2005. The horizontal axis represents Year Constructed as a quantitative variable, and the vertical axis represents Number of Buildings as a quantitative variable. Color represents Agency Name as a nominal variable, allowing viewers to distinguish construction patterns across agencies.

Before creating the visualization, I cleaned the construction-year data by removing commas and converting the values to numeric format. I also filtered the dataset to include buildings constructed between 1920 and 2005 and excluded agencies with fewer than 250 building records. Finally, I grouped the data by agency and construction year to calculate the number of buildings constructed in each year. The resulting lines allow viewers to compare changes in construction activity across agencies over time.

Since there were so many different agencies, I ended up filtering out a lot of the agencies that only had a few buildings since they were clogging up the bottom of the graph and making it hard to analyze. I thought it was really cool to see UIUC represented on there. I am also in interested in why the department of natural resources has these intense spikes in building construction. I wonder if it is when there is a bill passed or something which allowed them to build a bunch of buildings.

<vegachart schema-url="{{ site.baseurl }}/assets/json/building_chart.json" style="width: 100%"></vegachart>

Data and Analysis

The original dataset and Python notebook used to create these visualizations are available below.

<div class="left">
{% include elements/button.html link="https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/main/building_inventory.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/aidanw92/aidanw92.github.io/blob/main/python_notebooks/HW5_1_Building_Visualizations.ipynb" text="The Analysis" %}
</div>`


