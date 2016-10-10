### Basic

![Line Chart - Basic](http://www.frankclosset.be/d3/line-basic.png)

### Stacked line charts

![Line Chart - Stacked](http://www.frankclosset.be/d3/line-stacked2.png)

![Line Chart - 100% Stacked](http://www.frankclosset.be/d3/line-stacked-percent3.png)

### Dual-X line charts

![Line Chart - Dual Axes](http://www.frankclosset.be/d3/line-dual-axes.png)

### Settings

```
"linechart": {
   "area": {
      "visible": false,
      "opacity": 0.2
   }
   "interpolation": "linear",
   "markers": {
      "visible": true,
      "size": 6,
      "type": "mixed"
}
```
<a name="linechart.area.visible" href="#linechart.area.visible">#</a> linechart.<b>area.visible</b>

Boolean that specifies whether the area underneath the chart needs to be filled or not. By default, the area will not be filled. If the ```visible``` property is set to ```true```, you will get an [area chart](https://github.com/frnkclsst/d3charts/wiki/area-charts).

<a name="linechart.area.opacity" href="#linechart.area.opacity">#</a> linechart.<b>area.opacity</b>

The opacity of the colored area under an area chart series. This is a value between ```0```, which is is fully transparent, and ```1```, which is fully opaque. The default is set to ```0.3```.

<a name="linechart.interpolation" href="#linechart.interpolation">#</a> linechart.<b>interpolation</b>

The ```interpolation``` property defines how lines in your chart will be rendered. The following options are available 
* ```"linear"``` - piece-wise linear segments, as in a polyline.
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

<a name="linechart.markers.visible" href="#linechart.markers.visible">#</a> linechart.<b>markers.visible</b>

If the ```visible``` property is set to ```true```, a marker will be shown for each data point on the line. 

<a name="linechart.markers.size" href="#linechart.markers.size">#</a> linechart.<b>markers.size</b>

The size of the marker in pixels.

<a name="linechart.markers.type" href="#linechart.markers.type">#</a> linechart.<b>markers.type</b>

If the ```marker``` property is specified, it sets the symbol that is used on line charts. The default symbol is ```mixed```. The following marker types are supported:
* ```"circle"``` - a circle.
* ```"cross"``` - a Greek cross or plus sign.
* ```"diamond"``` - a rhombus.
* ```"mixed"``` - the application will decided which marker to use - this is the default if no marker type is specified
* ```"square"``` - an axis-aligned square.
* ```"triangle-down"``` - a downward-pointing equilateral triangle.
* ```"triangle-up"``` - an upward-pointing equilateral triangle.

If you want, you can also override this behavior by specifying a marker type on the serie itself. See [series.items.marker](https://github.com/frnkclsst/d3charts/wiki/Series#series.items.marker)