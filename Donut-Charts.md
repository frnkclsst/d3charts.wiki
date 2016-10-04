![Donut Chart - Basic](http://www.frankclosset.be/d3/donut-basic.png)

A donut chart is a pie chart with a hole in the center. 

### Settings

```json
"piechart": {
   "innerRadius": 0.7
}
```

<a name="piechart.innerRadius" href="#piechart.innerRadius">#</a> piechart.<b>innerRadius</b>

The ```innerRadius``` property should be set to a number between 0 and 1, corresponding to the ratio of radii between the hole and the chart. A value of 1 will result in a pie chart. Numbers between 0.4 and 0.6 will look best on most charts.