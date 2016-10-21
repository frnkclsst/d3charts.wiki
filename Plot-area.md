The ```plotArea``` is the area onto which your actual chart will be drawn.

```
plotArea: {
   innerPadding: 0.1,
   outerPadding: 0,
   padding: 20,
   area: {
      visible: true,
      opacity: 0.3
   },
   line: {
      interpolation: "linear"
   },
   markers: {
      visible: true,
      size: 6,
      type: "circle"
   }
}
```

<a name="plotArea.padding" href="#plotArea.padding">#</a> plotArea.<b>padding</b>

The ```padding``` property is used to generate space around your chart. At this moment in time, the value provided to the ```padding``` property will be applied for each side of the plot area (left, right, top, and bottom).

If no value is provided, no padding will be applied.

<a name="plotArea.innerPadding" href="#plotArea.innerPadding">#</a> plotArea.<b>innerPadding</b>

<a name="plotArea.outerPadding" href="#plotArea.outerPadding">#</a> plotArea.<b>outerPadding</b>