All charts require data. This can be done by creating a javascript variable and loading the following into it.

```javascript
var data = {
   categories: {
      format: "%s",
      data: ["Jan", "Feb", "Mar", "Apr", "May", "Jun", 
               "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
   },
   series: [{
      data: [49.94, 71.53, 106.40, 129.21, 144.05, 176.07, 
                135.68, 148.58, 216.49, 194.11, 95.64, 54.43],
      format: ".2f",
      marker: "square",
      axis: "Rainfall",
      suffix: " mm"
   }, {
      data: [7.0, 6.9, 9.5, 14.5, 18.2, 21.5, 25.2, 26.5, 23.3, 18.3, 13.9, 9.6],
      format: ".1f",
      axis: "Temperature",
      suffix: " °C"
   }]
}
```

<a name="categories.format" href="#categories.format">#</a> categories.<b>format</b>

Specifies the format of the values specified in the ```data``` property:
* ```"%s"``` - for strings
* ```"%n"``` - for numbers
* [d3.time.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Time-Formatting.md) - for time

<a name="categories.data" href="#categories.data">#</a> categories.<b>data</b>

An array of values that will be bound to the <b>categorized</b> axis.

<a name="series.axis" href="#series.axis">#</a> series.<b>axis</b>

Refers to the name of the axis that needs to be used and is only needed if you want to use a different scale per serie. See [axis.name](https://github.com/frnkclsst/d3charts/wiki/Axes#%5BxAxis%20%7C%20yAxis%5D.name).

<a name="series.data" href="#series.data">#</a> series.<b>data</b>

Array of data points that need to be be visualized

<a name="series.format" href="#series.format">#</a> series.<b>format</b> 

Formats the value that is displayed. Allowed values are:
* strings: ```"%s"```
* numbers: see [d3.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Formatting.md#d3_format)
* time: see [d3.time.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Time-Formatting#format)

<a name="series.marker" href="#series.marker">#</a> series.<b>marker</b> 

If the ```marker``` property is specified, it sets the symbol that is used on line charts. The default symbol is ```circle```. The following marker types are supported:
* circle - a circle.
* cross - a Greek cross or plus sign.
* diamond - a rhombus.
* square - an axis-aligned square.
* triangle-down - a downward-pointing equilateral triangle.
* triangle-up - an upward-pointing equilateral triangle.

<a name="series.max" href="#series.max">#</a> series.<b>max</b>

Array of maximum data points that need to be be visualized in a range chart.

<a name="series.min" href="#series.min">#</a> series.<b>min</b>

Array of minimum data points that need to be be visualized in a range chart.

<a name="series.suffix" href="#series.suffix">#</a> series.<b>suffix</b>

Suffix that will be added to the data point when displayed in the tooltip.
