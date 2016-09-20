## Canvas

The ```canvas``` is the area onto which your chart will be drawn. It can contain a title, a legend and a plot area.

```
"canvas": {
   "height": 300,
   "width": 600,
   "padding": 50
}
```

<a name="canvas.height" href="#canvas.height">#</a> canvas.<b>height</b>

Specifies the ```height``` of your ```canvas```. By default, the ```height``` is defined and taken from your css, otherwise this value will be taken instead.

<a name="canvas.padding" href="#canvas.padding">#</a> canvas.<b>padding</b>

The ```padding``` property is used to generate space around your chart. At this moment in time, the value provided to the ```padding``` property will be applied for each side of the plot area (left, right, top, and bottom).

If no value is provided, a default value of ```50```px will be used.

<a name="canvas.width" href="#canvas.width">#</a> canvas.<b>width</b>

Specifies the ```width``` of your ```canvas```. By default, the ```width``` is defined and taken from your css, otherwise this value will be taken instead.

## Categories

```
"categories": {
   "format": "%Y",
   "data": ["1940", "1941", "1942", "1943", "1944"]
}
``` 
<a name="categories.format" href="#categories.format">#</a> categories.<b>format</b>

Specifies the format of the values specified in the ```data``` property:
* ```"%s"``` - for strings
* ```"%n"``` - for numbers
* [d3.time.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Time-Formatting.md) - for time

<a name="categories.data" href="#categories.data">#</a> categories.<b>data</b>

An array of values that will be bound to the <b>categorized</b> axis.

## xAxis

```json
"xAxis": {
   "format": "%",
   "gridlines": "none",
   "labels": {
      "rotate": 0
   },
   "orient": "top",
   "tickmarks": true,
   "title": {
      "align": "center",
      "text": "Year"
   }
}
```
<a name="xAxis.format" href="#xAxis.format">#</a> xAxis.<b>format</b>

<a name="xAxis.gridlines" href="#xAxis.gridlines">#</a> xAxis.<b>gridlines</b>

Specifies if gridlines need to be drawn:
* ```"none"``` - no gridlines are drawn
* ```"minor"``` - not implemented yet
* ```"major"``` - a gridline is drawn on every tickmark

<a name="xAxis.labels" href="#xAxis.labels">#</a> xAxis.<b>labels</b>

<a name="xAxis.orient" href="#xAxis.orient">#</a> xAxis.<b>orient</b>

Specifies the position of the Axis. The following orientations for an x-axis are supported:
* ```"top"``` - horizontal axis with ticks above the domain path
* ```"bottom"``` - horizontal axis with ticks below the domain path

If no value is specified for the ```orient``` property, the orientation defaults to ```"bottom"```.

<a name="xAxis.tickmarks" href="#xAxis.tickmarks">#</a> xAxis.<b>tickmarks</b>

<a name="xAxis.title.align" href="#xAxis.title.align">#</a> xAxis.<b>title.align</b>

Aligns the title of the axis. By default, the title will be centered.

Allowed values are:
* ```"left"```
* ```"center"```
* ```"right"```

<a name="xAxis.title.text" href="#xAxis.title.text">#</a> xAxis.<b>title.text</b>

## yAxis

```json
"yAxis": {
   "format": "%",
   "gridlines": "none",
   "labels": {
      "rotate": 0
   },
   "orient": "left",
   "tickmarks": false
   "title": {
      "text": "Population",
      "valign": "top"
   }
}
```
<a name="yAxis.format" href="#yAxis.format">#</a> yAxis.<b>format</b>

<a name="yAxis.gridlines" href="#yAxis.gridlines">#</a> yAxis.<b>gridlines</b>

<a name="yAxis.labels" href="#yAxis.labels">#</a> yAxis.<b>labels</b>

<a name="yAxis.orient" href="#yAxis.orient">#</a> yAxis.<b>orient</b>

If orientation is specified, if sets the position of the Axis.

The following orientations are supported:
* ```"left"``` - vertical axis with ticks to the left of the domain path
* ```"right"``` - vertical axis with ticks to the right of the domain path

If <i>orientation</i> is not specified, the orientation defaults to ```"left"```.

<a name="yAxis.tickmarks" href="#yAxis.tickmarks">#</a> yAxis.<b>tickmarks</b>

<a name="yAxis.title.text" href="#yAxis.title.text">#</a> yAxis.<b>title.text</b>

<a name="yAxis.title.valign" href="#yAxis.title.valign">#</a> yAxis.<b>title.valign</b>

## Line Chart

```
"linechart": {
   "fillArea": true,
   "interpolation": "linear",
   "showMarkers": true
}
```
<a name="linechart.fillArea" href="#linechart.fillArea">#</a> linechart.<b>fillArea</b>

Boolean that specifies whether the area underneath the chart needs to be fiiled or not. By default, the area will not be filled.

<a name="linechart.interpolation" href="#linechart.interpolation">#</a> linechart.<b>interpolation</b>

* ```"linear"``` - piecewise linear segments, as in a polyline.
* ```"linear-closed"``` - close the linear segments to form a polygon.
* ```"step-before"``` - alternate between vertical and horizontal segments, as in a step function.
* ```"step-after"``` - alternate between horizontal and vertical segments, as in a step function.
* ```"basis"``` - a B-spline, with control point duplication on the ends.
* ```"basis-open"``` - an open B-spline; may not intersect the start or end.
* ```"basis-closed"``` - a closed B-spline, as in a loop.
* ```"bundle"``` - equivalent to basis, except the tension parameter is used to straighten the spline.
* ```"cardinal"``` - a Cardinal spline, with control point duplication on the ends.
* ```"cardinal-open"``` - an open Cardinal spline; may not intersect the start or end, but will intersect other control points.
* ```"cardinal-closed"``` - a closed Cardinal spline, as in a loop.
* ```"monotone"``` - cubic interpolation that preserves monotonicity in y.

<a name="linechart.showMarkers" href="#linechart.showMarkers">#</a> linechart.<b>showMarkers</b>

## Series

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
   "showLabels": true
}
```
<a name="series.animate" href="#series.animate">#</a> series.<b>animate</b>

Boolean that specifies if the chart is animated of not. By default, your chart will be animated.

<a name="series.data" href="#series.data">#</a> series.<b>data</b>

<a name="series.tooltipSuffix" href="#series.tooltipSuffix">#</a> series.<b>tooltipSuffix</b>

<a name="series.tooltipPointFormat" href="#series.tooltipPointFormat">#</a> series.<b>tooltipPointFormat</b>

Formats the value that is displayed in the tooltip. Allowed values are:
* strings: ``"`%s"```
* numbers: see [d3.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Formatting.md#d3_format)
* time: see [d3.time.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Time-Formatting#format)

<a name="series.showLabels" href="#series.showLabels">#</a> series.<b>showLabels</b>

Shows labels with the value on the chart. Currently only implemented for Column charts

## Title

The title is displayed at the top of the chart. Optionally, you can add a subtitle always shown beneath it.

```json
"title": {
   "align": "center",
   "height": 50,
   "margin": 15,
   "subtitle": "Source: wikipedia.org",
   "text": "Population Growth per Region"
}
```

<a name="title.align" href="#title.align">#</a> title.<b>align</b>

Aligns to title inside the title area. Possible values for the ```align``` attribute are ```left```, ```center``` and ```right```, and defaults to ```center``` if no value is provided.

<a name="title.height" href="#title.height">#</a> title.<b>height</b>

<a name="title.margin" href="#title.margin">#</a> title.<b>margin</b>

<a name="title.subtitle" href="#title.subtitle">#</a> title.<b>subtitle</b>

<a name="title.text" href="#title.text">#</a> title.<b>text</b>

## Tooltip

The tooltip appears when hovering over a point in a series. By default, the tooltip shows a title, the name of the serie and the value of the point.

![tooltip](http://www.frankclosset.be/d3/tooltip-example.png)