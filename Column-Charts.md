A column chart displays data as vertical bars. Multiple series are grouped side-by-side within each category band.

### `ColumnChart`

```js
import { ColumnChart, GridLineType } from "@frnkclsst/d3charts";

var chart = new ColumnChart("#chart", data, {
   yAxis: { gridlines: GridLineType.Major }
});
chart.draw();
```

### `StackedColumnChart`

Series are stacked vertically to show absolute totals.

```js
import { StackedColumnChart } from "@frnkclsst/d3charts";

var chart = new StackedColumnChart("#chart", data);
chart.draw();
```

### `StackedPercentColumnChart`

Columns are stacked and normalised to 100%.

```js
import { StackedPercentColumnChart } from "@frnkclsst/d3charts";

var chart = new StackedPercentColumnChart("#chart", data);
chart.draw();
```

### Range column charts

Supply `min` and `max` instead of `data` in a series. Each column spans the min–max range rather than growing from zero.

```js
series: [{ name: "Range", min: [2, 5, 8], max: [10, 15, 20] }]
```
