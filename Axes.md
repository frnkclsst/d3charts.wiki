An x-axis and an y-axis are shown by default in all chart types, but the pie chart. 

You can have maximum 2 axes per axis type. If you have dual axes with a different scale defined, it's important that its ```name``` matches the name defined on a serie. Axes will be positioned dynamically based on its size.

```json
"xAxis": {
   "gridlines": "none",
   "labels": {
      "format": "%",
      "rotate": 0
   },
   "name": "Year",
   "orient": "top",
   "tickmarks": true,
   "title": {
      "align": "center",
      "text": "Year"
   }
}
```

<a name="[xAxis | yAxis].gridlines" href="#[xAxis | yAxis.gridlines">#</a> [xAxis | yAxis].<b>gridlines</b>

Gridlines are collections of horizontal and/or vertical lines that divide a chart into a grid. This makes it easier for users to read values on the chart. 

The ```gridline``` can take the following values:
* ```"none"``` - no gridlines are drawn
* ```"minor"``` - not implemented yet
* ```"major"``` - a gridline is drawn on every tickmark

<a name="[xAxis | yAxis].labels.format" href="#[xAxis | yAxis].labels.format">#</a> [xAxis | yAxis].<b>labels.format</b>

<a name="[xAxis | yAxis].labels.rotate" href="#[xAxis | yAxis].labels.rotate">#</a> [xAxis | yAxis].<b>labels.rotate</b>

The angle in which the labels should be rotated

<a name="[xAxis | yAxis].name" href="#[xAxis | yAxis].name">#</a> [xAxis | yAxis].<b>name</b>

<a name="[xAxis | yAxis].orient" href="#[xAxis | yAxis].orient">#</a> [xAxis | yAxis].<b>orient</b>

Specifies the position of the axis. 

The following orientations are supported for an x-axis :
* ```"top"``` - horizontal axis with ticks above the domain path
* ```"bottom"``` - horizontal axis with ticks below the domain path - default

The following orientations are supported for an y-axis:
* ```"left"``` - vertical axis with ticks to the left of the domain path - default
* ```"right"``` - vertical axis with ticks to the right of the domain path


If no value is specified for the ```orient``` property, the orientation defaults to ```"bottom"```.

<a name="[xAxis | yAxis].tickmarks" href="#[xAxis | yAxis].tickmarks">#</a> [xAxis | yAxis].<b>tickmarks</b>

<a name="xAxis.title.align" href="#xAxis.title.align">#</a> xAxis.<b>title.align</b>

Aligns the title of the axis. By default, the title will be centered.

Allowed values are:
* ```"left"```
* ```"center"```
* ```"right"```

<a name="[xAxis | yAxis].title.text" href="#[xAxis | yAxis].title.text">#</a> [xAxis | yAxis].<b>title.text</b>

<a name="yAxis.title.valign" href="#yAxis.title.valign">#</a> yAxis.<b>title.valign</b>
