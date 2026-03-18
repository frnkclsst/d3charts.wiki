A bar chart displays data as horizontal bars. It is the transposed equivalent of a column chart — the X axis carries data values and the Y axis carries category labels.

### `BarChart`

```js
import { BarChart, GridLineType } from "@frnkclsst/d3charts";

var chart = new BarChart("#chart", data, {
   xAxis: { gridlines: GridLineType.Major }
});
chart.draw();
```

### `StackedBarChart`

Bars are stacked horizontally to show absolute totals.

```js
import { StackedBarChart } from "@frnkclsst/d3charts";

var chart = new StackedBarChart("#chart", data);
chart.draw();
```

### `StackedPercentBarChart`

Bars are stacked horizontally and normalised to 100%.

```js
import { StackedPercentBarChart } from "@frnkclsst/d3charts";

var chart = new StackedPercentBarChart("#chart", data);
chart.draw();
```

### Range bar charts

Supply `min` and `max` instead of `data` in a series. Each bar spans the min–max range.

```js
series: [{ name: "Range", min: [2, 5, 8], max: [10, 15, 20] }]
```
