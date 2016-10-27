The ```plotArea``` is the area onto which your actual chart will be drawn.

```js
plotArea: {
   animate: {
      duration: 2000, 
      ease: "linear"
   },
   area: {
      visible: true,
      opacity: 0.3
   },
   bands: {
      innerPadding: 0.1,
      outerPadding: 0
   },
   colors: ["red", "green", "blue"],
   line: {
      interpolation: "linear"
   },
   markers: {
      visible: true,
      size: 6,
      type: "circle"
   },
   padding: 20,
   pie: {
      innerRadius: 1
   }
}
```
<a name="plotArea.animation.duration" href="#plotArea.animation.duration">#</a> plotArea.<b>animation.duration</b>

Specifies the duration of the animation. If set to ```0```, your chart wil not be animated. By default, the duration is set to ```2000```.

<a name="plotArea.animation.ease" href="#plotArea.animation.ease">#</a> plotArea.<b>animation.ease</b>

Easing is a method of distorting time to control apparent motion in animation.
- ```"linear"```
- ```"quad"```
- ```"cubic"```
- ```"sin"``` 
- ```"exp"```
- ```"circle"```
- ```"elastic"```
- ```"back"```
- ```"bounce"```

<a name="plotArea.area.visible" href="#plotArea.area.visible">#</a> plotArea.<b>area.visible</b>

Boolean that specifies whether the area underneath the chart needs to be filled or not. By default, the area will not be filled. If the ```visible``` property is set to ```true```, you will get an [area chart](https://github.com/frnkclsst/d3charts/wiki/area-charts).

<a name="plotArea.area.opacity" href="#plotArea.area.opacity">#</a> plotArea.<b>area.opacity</b>

The opacity of the colored area under an area chart series. This is a value between ```0```, which is is fully transparent, and ```1```, which is fully opaque. The default is set to ```0.3```.

<a name="plotArea.bands.innerPadding" href="#plotArea.bands.innerPadding">#</a> plotArea.<b>bands.innerPadding</b>

TODO

<a name="plotArea.bands.outerPadding" href="#plotArea.bands.outerPadding">#</a> plotArea.<b>bands.outerPadding</b>

TODO

<a name="plotArea.colors" href="#plotArea.colors">#</a> plotArea.<b>colors</b>

An array of colors that should be used. You can use either color names or there hexadecimal equivalent. If not provided a default color palette will be used.

<a name="plotArea.line.interpolation" href="#plotArea.line.interpolation">#</a> plotArea.<b>line.interpolation</b>

The ```interpolation``` property defines how lines in your chart will be rendered. The following options are available 
* ```"linear"``` - piece-wise linear segments, as in a polyline.
* ```"linear-closed"``` - close the linear segments to form a polygon.
* ```"step-before"``` - alternate between vertical and horizontal segments, as in a step function.

  ![Area Chart - Step Before](http://www.frankclosset.be/d3/area-stepbefore.png)

* ```"step-after"``` - alternate between horizontal and vertical segments, as in a step function.
* ```"basis"``` - a B-spline, with control point duplication on the ends.
* ```"basis-open"``` - an open B-spline; may not intersect the start or end.
* ```"basis-closed"``` - a closed B-spline, as in a loop.
* ```"bundle"``` - equivalent to basis, except the tension parameter is used to straighten the spline.
* ```"cardinal"``` - a Cardinal spline, with control point duplication on the ends.

  ![Area Chart - Spline](http://www.frankclosset.be/d3/area-spline.png)

* ```"cardinal-open"``` - an open Cardinal spline; may not intersect the start or end, but will intersect other control points.
* ```"cardinal-closed"``` - a closed Cardinal spline, as in a loop.
* ```"monotone"``` - cubic interpolation that preserves monotonicity in y.

<a name="plotArea.markers.visible" href="#plotArea.markers.visible">#</a> plotArea.<b>markers.visible</b>

If the ```visible``` property is set to ```true```, a marker will be shown for each data point on the line. 

<a name="plotArea.markers.size" href="#plotArea.markers.size">#</a> plotArea.<b>markers.size</b>

The size of the marker in pixels.

<a name="plotArea.markers.type" href="#plotArea.markers.type">#</a> plotArea.<b>markers.type</b>

If the ```marker.type``` property is specified, it sets the symbol that is used on line charts. If not provided every serie will have a different symbol. The following marker types are supported:
* ```"circle"``` - a circle.
* ```"cross"``` - a Greek cross or plus sign.
* ```"diamond"``` - a rhombus.
* ```"square"``` - an axis-aligned square.
* ```"triangle-down"``` - a downward-pointing equilateral triangle.
* ```"triangle-up"``` - an upward-pointing equilateral triangle.

If you want, you can also override this behavior by specifying a marker type on the serie itself. See [series.items.marker](https://github.com/frnkclsst/d3charts/wiki/Series#series.items.marker)

<a name="plotArea.padding" href="#plotArea.padding">#</a> plotArea.<b>padding</b>

The ```padding``` property is used to generate space around your chart. At this moment in time, the value provided to the ```padding``` property will be applied for each side of the plot area (left, right, top, and bottom).

If no value is provided, no padding will be applied.

<a name="plotArea.pie.innerRadius" href="#plotArea.pie.innerRadius">#</a> plotArea.<b>pie.innerRadius</b>

if the ```innerRadius``` property is set to ```1```, you will get a [pie chart](https://github.com/frnkclsst/d3charts/wiki/pie-charts). Any value lower than ```1``` will provide a [donut chart](https://github.com/frnkclsst/d3charts/wiki/donut-charts).