
```
series: {
   animate: false,
   labels: { 
      format: ".4f"
      rotate: true,
      visible: true
   }
}
```
<a name="series.animate" href="#series.animate">#</a> series.<b>animate</b>

Specifies whether the chart will be animated of not. By default, your chart will be animated.

<a name="series.labels.format" href="#series.labels.format">#</a> series.<b>labels.format<b>

Formats the value that is displayed. Allowed values are:
* strings: ```"%s"```
* numbers: see [d3.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Formatting.md#d3_format)
* time: see [d3.time.format](https://github.com/d3/d3-3.x-api-reference/blob/master/Time-Formatting#format)

This can be overridden when [loading your data](https://github.com/frnkclsst/d3charts/wiki/Loading-your-data#series.items.format).

<a name="series.labels.rotate" href="#series.labels.rotate">#</a> series.<b>labels.rotate<b>

Rotates the labels. Only implemented for column charts

<a name="series.labels.visible" href="#series.labels.visible">#</a> series.<b>labels.visible<b>

Shows labels with the value on the chart.

