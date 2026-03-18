An x-axis and a y-axis are shown by default in all chart types except pie and donut charts.

You can have up to 2 axes per axis type by passing an array. If you use dual axes with different scales, set a `name` on each axis and match it on the series via `series.axis`. Axes are positioned dynamically based on their size.

```js
import { GridLineType } from "@frnkclsst/d3charts";

var options = {
   xAxis: {
      gridlines: GridLineType.None,
      labels: {
         format: "",
         rotate: 0
      },
      name: "Year",
      orient: "bottom",
      tickmarks: false,
      title: {
         align: "center",
         text: "Year"
      }
   }
};
```

### Multiple axes

Pass an array to `xAxis` or `yAxis` to create dual axes:

```js
var options = {
   yAxis: [
      { name: "Rainfall",    orient: "left",  gridlines: GridLineType.Major },
      { name: "Temperature", orient: "right" }
   ]
};
```

<a name="xaxis--yaxisgridlines" href="#xaxis--yaxisgridlines">#</a> [xAxis | yAxis].<b>gridlines</b>

Gridlines are collections of horizontal and/or vertical lines that divide a chart into a grid, making it easier to read values.

Import `GridLineType` from `@frnkclsst/d3charts`. The `gridlines` property accepts:
* `GridLineType.None` — no gridlines are drawn (default)
* `GridLineType.Major` — a gridline is drawn on every major tick

<a name="xaxis--yaxislabelsformat" href="#xaxis--yaxislabelsformat">#</a> [xAxis | yAxis].<b>labels.format</b>

A [d3-format](https://d3js.org/d3-format) or [d3-time-format](https://d3js.org/d3-time-format) string for tick labels.

<a name="xaxis--yaxislabelsrotate" href="#xaxis--yaxislabelsrotate">#</a> [xAxis | yAxis].<b>labels.rotate</b>

The angle in degrees at which the labels are rotated.

<a name="xaxis--yaxisname" href="#xaxis--yaxisname">#</a> [xAxis | yAxis].<b>name</b>

Axis identifier. Used to bind series via `series.axis` in multi-axis charts.

<a name="xaxis--yaxisorient" href="#xaxis--yaxisorient">#</a> [xAxis | yAxis].<b>orient</b>

Specifies the position of the axis.

For an x-axis:
* `"bottom"` — ticks below the domain path (default)
* `"top"` — ticks above the domain path

For a y-axis:
* `"left"` — ticks to the left of the domain path (default)
* `"right"` — ticks to the right of the domain path

<a name="xaxis--yaxistickmarks" href="#xaxis--yaxistickmarks">#</a> [xAxis | yAxis].<b>tickmarks</b>

Boolean. Draw tick marks at each label. Defaults to `false`.

<a name="xaxis--yaxistitlealign" href="#xaxis--yaxistitlealign">#</a> [xAxis | yAxis].<b>title.align</b>

Horizontal alignment of the axis title:
* `"left"`
* `"center"` (default)
* `"right"`

<a name="xaxis--yaxistitletext" href="#xaxis--yaxistitletext">#</a> [xAxis | yAxis].<b>title.text</b>

Axis title label text.

<a name="yaxistitlevalign" href="#yaxistitlevalign">#</a> yAxis.<b>title.valign</b>

Vertical alignment for Y axis titles:
* `"top"`
* `"middle"` (default)
* `"bottom"`
