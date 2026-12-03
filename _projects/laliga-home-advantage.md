---
name: La Liga Home Field Advantage Article
tools: [Python, HTML, Altair]
image: assets/pngs/camp-nou-fc-5120x2880-19436.png
description: An article examining trends in LaLiga home field advantage submitted as a final project
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---


# How the COVID-19 Lockdown affected LaLiga Homefield Advantage
By: Aidan Wright (Solo Group)

As someone who has played and watched soccer since I was little, I have always been aware of the idea of 'home field advantage'. I always assumed that it was better for a team to play in front of their home fans and on their home grounds. I have even felt the effect personally. During my Sophomore year of high school, we had to play home games and practice on this really bumpy and muddy field. Since we had grown used to the field, we played more confidently than the away teams who had to cope with the uneven terrain. The COVID-19 lockdown shut down the soccer world completely. After a brief shutdown, soccer games generally restarted at the beginning of the 2020-2021 season(August). The caveat was that fans were not allowed to attend the games. Because of this, the entirety of the 2020-2021 season was essentially held behind closed doors.

This incredibly unique situation allows us to look into how the loss of fans affected LaLiga teams and see if the age old belief in home-field advantage is really true. In this article, I will walk through a few charts to help us better locate the potential effects of the lockdown.

## Average Points Across Seasons
<vegachart schema-url="{{ site.baseurl }}/assets/json/Avg_Pts.json" style="width: 100%"></vegachart>












<vegachart schema-url="{{ site.baseurl }}/assets/json/home_win_rate.json" style="width: 100%"></vegachart>


Example comes from this [great blog post right here](https://blog.4dcu.be/programming/2021/05/03/Interactive-Visualizations.html) that was also used in [our test import script](https://github.com/UIUC-iSchool-DataViz/is445_bcubcg_fall2022/blob/main/week01/test_imports_week01.ipynb).

We can use a vegachart HTML tag like so:

```
<vegachart schema-url="{{ site.baseurl }}/assets/json/cars.json" style="width: 100%"></vegachart>
```

<vegachart schema-url="{{ site.baseurl }}/assets/json/cars.json" style="width: 100%"></vegachart>

In theory, you can also use [Jekyll hooks](https://jekyllrb.com/docs/plugins/hooks/) to do it, but I haven't figured out a way that looks nice yet.


## Search The Data & Methods

Below is where we can put some links to both the data and the analysis code as buttons:

```
<div class="left">
{% include elements/button.html link="https://github.com/vega/vega/blob/main/docs/data/cars.json" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://blog.4dcu.be/programming/2021/05/03/Interactive-Visualizations.html" text="The Analysis" %}
</div>
```

<!-- these are written in a combo of html and liquid --> 

<div class="left">
{% include elements/button.html link="https://github.com/vega/vega/blob/main/docs/data/cars.json" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/jnaiman/online_cv_public/blob/main/python_notebooks/test_generate_plots.ipynb" text="The Analysis" %}
</div>
