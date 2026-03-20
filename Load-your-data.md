All charts require an `IChartData` object with two required properties: `categories` and `series`.

```javascript
var data = {
   categories: {
      format: "%s",
      data: ["Jan", "Feb", "Mar", "Apr", "May", "Jun",
             "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
   },
   series: [{
      name: "Rainfall",
      data: [49.9, 71.5, 106.4, 129.2, 144.0, 176.0,
             135.6, 148.5, 216.4, 194.1, 95.6, 54.4],
      format: ".2f",
      marker: "square",
      axis: "Rainfall",
      suffix: " mm"
   }, {
      name: "Temperature",
      data: [7.0, 6.9, 9.5, 14.5, 18.2, 21.5, 25.2, 26.5, 23.3, 18.3, 13.9, 9.6],
      format: ".1f",
      axis: "Temperature",
      suffix: " °C"
   }]
};
```

<a name="categories.format" href="#categories.format">#</a> categories.<b>format</b>

Specifies how category labels are interpreted:
* `"%s"` — plain strings / ordinal labels (band scale)
* A [d3-time-format](https://d3js.org/d3-time-format) string, e.g. `"%Y-%m-%d"` — date strings (time scale)

> **Note:** Numeric categories are not supported. Use `"%s"` with numbers as strings (`"1"`, `"2"`, …) for a categorical axis.

<a name="categories.data" href="#categories.data">#</a> categories.<b>data</b>

An array of string labels — one per data point. All series must have the same number of values as there are labels.

<a name="series.axis" href="#series.axis">#</a> series.<b>axis</b>

Binds this series to a named axis. Used in dual-axis charts where `xAxis` or `yAxis` is an array with named entries. See [axis.name](https://github.com/frnkclsst/d3charts/wiki/Axes#xaxis--yaxisname).

<a name="series.data" href="#series.data">#</a> series.<b>data</b>

Array of numeric values — one per category. May contain `null` or `NaN` for missing values.

<a name="series.format" href="#series.format">#</a> series.<b>format</b>

A [d3-format](https://d3js.org/d3-format) string applied to this series' values in data labels and the tooltip. Examples:
* `".1f"` → `3.5`
* `".0%"` → `35%`
* `",.0f"` → `1,234`
* `"$.2f"` → `$1.23`

<a name="series.marker" href="#series.marker">#</a> series.<b>marker</b>

Per-series marker shape override for line and scatter charts. Overrides `plotOptions.markers.type` for this series only. Accepted values:
* `"circle"` — a circle (default)
* `"cross"` — a Greek cross or plus sign
* `"diamond"` — a rhombus
* `"square"` — an axis-aligned square
* `"triangle-down"` — a downward-pointing equilateral triangle
* `"triangle-up"` — an upward-pointing equilateral triangle
* `"mixed"` — cycles through all shapes (useful for distinguishing series without relying on colour alone)

<a name="series.max" href="#series.max">#</a> series.<b>max</b>

Array of maximum values for a range series. Both `min` and `max` must have the same length as `categories.data`. Used in range charts — omit `data` when using `min`/`max`.

<a name="series.min" href="#series.min">#</a> series.<b>min</b>

Array of minimum values for a range series.

<a name="series.name" href="#series.name">#</a> series.<b>name</b>

Display name shown in the legend and tooltip.

<a name="series.size" href="#series.size">#</a> series.<b>size</b>

Array of bubble-size values for `ScatterChart`. Each value is multiplied by 10 to produce the d3 symbol area. If omitted, all bubbles render at the default marker size.

<a name="series.suffix" href="#series.suffix">#</a> series.<b>suffix</b>

Text appended after the formatted value in the tooltip, e.g. `" mm"` or `" °C"`.

<a name="series.type" href="#series.type">#</a> series.<b>type</b>

Controls how this series is rendered in a `ComboChart`. Must be `"column"` or `"line"`. Series without a `type` are skipped.

<a name="series.weight" href="#series.weight">#</a> series.<b>weight</b>

Array of column-width weights for `VariwideColumnChart` — one value per category. Each column's width is proportional to its weight relative to the total weight of all columns. A typical use case is encoding a second quantitative dimension such as population or GDP alongside the primary value on the Y axis.

```javascript
series: [{
   name: "Labour cost",
   data:   [52, 48, 37],   // column height (€/hr)
   weight: [594, 627, 4444] // column width (GDP, billion USD)
}]
```

Ignored by all chart types other than `VariwideColumnChart`.
