An x-axis and an y-axis are shown by default in all chart types, but the pie chart. 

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

Gridlines are collections of horizontal and/or vertical lines that divide a chart into a grid. This makes it easier for users to read values on the chart. 

The ```gridline``` can take the following values:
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
   "tickmarks": false,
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
