
```
"series": {
   "animate": false,
   "data": [{
      "name": "Rainfall",
      "data": [49.94, 71.53, 106.40],
      "tooltipSuffix": " mm",
      "tooltipPointFormat": ".2f"
   },
   {
      "name": "Temperature",
      "data": [7.0, 6.9, 9.5],
      "tooltipSuffix": " °C",
      "tooltipPointFormat": ".1f"
   }],
   "labels": { 
      "enabled": true,
      "rotate": true
   }
}
```
<a name="series.animate" href="#series.animate">#</a> series.<b>animate</b>

Specifies whether the chart will be animated of not. By default, your chart will be animated.

<a name="series.data" href="#series.data">#</a> series.<b>data</b>

Array of data points that need to be be visualized

<a name="series.tooltipSuffix" href="#series.tooltipSuffix">#</a> series.<b>tooltipSuffix</b>

Suffix that will be added to the data point when displayed in the tooltip.

<a name="series.tooltipPointFormat" href="#series.tooltipPointFormat">#</a> series.<b>tooltipPointFormat</b>

Formats the value that is displayed in the tooltip. Allowed values are:
* strings: ``"`%s"```
* numbers: see [d3.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Formatting.md#d3_format)
* time: see [d3.time.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Time-Formatting#format)

<a name="series.labels.enabled" href="#series.labels.enabled">#</a> series.<b>labels.enabled<b>

Shows labels with the value on the chart. Currently only implemented for Column charts

<a name="series.labels.rotate" href="#series.labels.rotate">#</a> series.<b>labels.rotate<b>

Rotates the labels. Only implemented for column charts