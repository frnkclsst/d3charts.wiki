A line is drawn per series, optionally with an area fill beneath it.

### `LineChart`

Standard line chart. Multiple series are drawn as separate lines.

```js
import { LineChart, GridLineType } from "@frnkclsst/d3charts";

var chart = new LineChart("#chart", data, {
   yAxis: { gridlines: GridLineType.Major },
   plotOptions: {
      area: { visible: false },
      line: { interpolation: "linear" },
      markers: { visible: true, size: 6, type: "circle" }
   }
});
chart.draw();
```

### `StackedLineChart`

Series values are accumulated so each line sits on top of the previous one.

```js
import { StackedLineChart } from "@frnkclsst/d3charts";

var chart = new StackedLineChart("#chart", data);
chart.draw();
```

### `StackedPercentLineChart`

Like `StackedLineChart` but normalised to 100%. The Y axis shows percentages.

```js
import { StackedPercentLineChart } from "@frnkclsst/d3charts";

var chart = new StackedPercentLineChart("#chart", data);
chart.draw();
```

### Line interpolation options

Set via `plotOptions.line.interpolation`:

| Value | Description |
|-------|-------------|
| `"linear"` (default) | Straight segments between points |
| `"basis"` | B-spline |
| `"cardinal"` | Cardinal spline |
| `"catmull-rom"` | Catmull-Rom spline |
| `"natural"` | Natural cubic spline |
| `"monotone"` / `"monotone-x"` | Monotone cubic (preserves monotonicity) |
| `"step"` | Step function at midpoint |
| `"step-before"` | Step before each point |
| `"step-after"` | Step after each point |
