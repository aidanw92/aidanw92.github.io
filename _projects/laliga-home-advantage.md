---
name: La Liga Home Field Advantage Article
tools: [Python, HTML, Altair]
image: assets/pngs/camp-nou-fc-5120x2880-19436.png
description: An article examining trends in LaLiga home-field advantage submitted as a final project
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---


# How the COVID-19 Lockdown affected LaLiga Home Field Advantage
By: Aidan Wright (Solo Group)

As someone who has played and watched soccer since I was little, I have always been aware of the idea of 'home field advantage'. I always assumed that it was better for a team to play in front of their home fans and on their home grounds. I have even felt the effect personally. During my Sophomore year of high school, we had to play home games and practice on this really bumpy and muddy field. Since we had grown used to the field, we played more confidently than the away teams who had to cope with the uneven terrain. The COVID-19 lockdown shut down the soccer world completely. After a brief shutdown, soccer games generally restarted at the beginning of the 2020-2021 season(August). The caveat was that fans were not allowed to attend the games. Because of this, the entirety of the 2020-2021 season was essentially held behind closed doors.

This incredibly unique situation allows us to look into how the loss of fans affected LaLiga teams and see if the age old belief in home-field advantage is really true. In this article, I will walk through a few charts to help us better locate the potential effects of the lockdown.

## Average Points By Team Across Seasons
<vegachart schema-url="{{ site.baseurl }}/assets/json/Avg_Pts.json" style="width: 100%"></vegachart>

In professional soccer, points are how standings are calculated. A win is three points, a loss is zero, and a tie is one. We generally would assume that a team would have a higher average points per game at home than away. Filtering through the teams on this chart, we can see that this is generally true. Looking at the 2020 season, we can see that there seems to be a slight neutralization of this trend for many of the teams. Based on this, it would seem that the loss of fans did affect the result of at least some of the LaLiga games from the 2020-2021 season. To further inquire about this, we can take a look at league-wide data rather than looking at individual teams.

## League-Wide Seasonal Win Percentage
<vegachart schema-url="{{ site.baseurl }}/assets/json/home_win_rate.json" style="width: 100%"></vegachart>

Looking at the highlighted bar, the COVID season does seem to be an outlier. It is not incredibly different from the rest of the percentages, but it is noticeable. It is certainly the furthest point from the mean of 47%. If we turn to the next year, we can see that it is the second-lowest percentage. This is likely because there was only limited attendance allowed in LaLiga for the 2021-2022 season. Fans were allowed back at full capacity starting in March of 2022 for the last month of the season. The 2022-2023 season, the first since before COVID that stadiums were filled for the whole season, saw a massive uptick in home winning percentage, demonstrating the importance of having fans back. Taken together, the two abnormal seasons make COVID's effect on LaLiga obvious. Although it might not have completely neutralized the benefit of the home crowd, it did dull it.

## A Look at Shots and Goals
<vegachart schema-url="{{ site.baseurl }}/assets/json/shot_goals_rate-2.json" style="width: 100%"></vegachart>

Looking at the shots and goals averages per season. We can see a modest change in goal rates during the 2020 season, as the home and away goals got closer together. The real impact was in the shots. The average home shots went down dramatically during the 2020 season. The away shots did as well. This might indicate a slower pace in the game. This could be due to lower fitness or a loss in fan support. Either way, it shows that COVID-19 affected the game of soccer in many ways.

## Contextual studies

This article provides only a brief intro to the effects of COVID on soccer. Other studies, including this one, took a look at home field advantage across [European leagues](https://pmc.ncbi.nlm.nih.gov/articles/PMC8313421/#Sec20). 

Regardless of the true effects that the pandemic had on the game, players and fans alike felt the loss in community that stadiums bring us. By now we have returned to normality and attending games feels natural, but it is important to remember what it is like when that privilege is lost.

## Search The Data & Methods

The original dataset and Python notebook used to create these visualizations are available below.

<div class="left">
{% include elements/button.html link="[https://github.com/vega/vega/blob/main/docs/data/cars.json](https://github.com/aidanw92/aidanw92.github.io/blob/main/assets/data/laliga_matches_clean.csv)" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="[https://github.com/jnaiman/online_cv_public/blob/main/python_notebooks/test_generate_plots.ipynb](https://github.com/aidanw92/aidanw92.github.io/blob/main/python_notebooks/Workbook-2.ipynb)" text="The Analysis" %}
</div>
