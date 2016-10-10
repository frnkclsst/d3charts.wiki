
```
"series": {
   "animate": false,
   "items": [{
      "data": [49.94, 71.53, 106.40],
      "format": ".2f",
      "marker": "circle",
      "name": "Rainfall",
      "suffix": " mm"
   },
   {
      "data": [7.0, 6.9, 9.5],
      "format": ".1f",
      "marker": "square",
      "name": "Temperature",
      "suffix": " °C"
   }],
   "labels": { 
      "visible": true,
      "rotate": true
   }
}
```
<a name="series.animate" href="#series.animate">#</a> series.<b>animate</b>

Specifies whether the chart will be animated of not. By default, your chart will be animated.

<a name="series.items.data" href="#series.data.data">#</a> series.<b>data.data</b>

Array of data points that need to be be visualized

<a name="series.items.format" href="#series.items.format">#</a> series.<b>items.format</b>

Formats the value that is displayed. Allowed values are:
* strings: ``"`%s"```
* numbers: see [d3.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Formatting.md#d3_format)
* time: see [d3.time.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Time-Formatting#format)

<a name="series.items.marker" href="#series.items.marker">#</a> series.<b>items.marker</b>

If the ```marker``` property is specified, it sets the symbol that is used on line charts. The default symbol is ```circle```. The following marker types are supported:
* circle - a circle.
* cross - a Greek cross or plus sign.
* diamond - a rhombus.
* square - an axis-aligned square.
* triangle-down - a downward-pointing equilateral triangle.
* triangle-up - an upward-pointing equilateral triangle.

<a name="series.items.name" href="#series.items.name">#</a> series.<b>items.name</b>

Unique name of the series.

<a name="series.items.suffix" href="#series.items.suffix">#</a> series.<b>items.suffix</b>

Suffix that will be added to the data point when displayed in the tooltip.

<a name="series.labels.visible" href="#series.labels.visible">#</a> series.<b>labels.visible<b>

Shows labels with the value on the chart. Currently only implemented for Column charts

<a name="series.labels.rotate" href="#series.labels.rotate">#</a> series.<b>labels.rotate<b>

Rotates the labels. Only implemented for column charts