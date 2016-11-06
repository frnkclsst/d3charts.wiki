A donut chart is a [pie chart](https://github.com/frnkclsst/d3charts/wiki/pie-charts) with a hole in the center. 

### Basic

![Donut Chart - Basic](http://www.frankclosset.be/d3/donut-basic.png)

### Multiple series

![Donut Chart - Multiple Series](http://www.frankclosset.be/d3/donut-multiple-series.png)

### Settings

```json
"plotOptions": {
   pie: {
      "innerRadius": 0.6
   }
}
```

<a name="piechart.innerRadius" href="#piechart.innerRadius">#</a> piechart.<b>innerRadius</b>

The ```innerRadius``` property should be set to a number between ```0``` and ```1```, corresponding to the ratio of radii between the hole and the chart. A value of ```1``` will result in a pie chart. Numbers between ```0.4``` and ```0.6``` will look best on most charts.