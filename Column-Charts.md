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

### `VariwideColumnChart`

A variwide column chart encodes a second data dimension in the **width** of each column (via the `weight` field on the series), while the column **height** encodes the primary value. Columns are packed edge-to-edge with no gaps, and each column receives a unique colour from the palette.

A common use case is comparing labour cost per hour (height) across countries while also showing each country's economic size via GDP (width).

```js
import { VariwideColumnChart, GridLineType } from "@frnkclsst/d3charts";

var data = {
   categories: {
      format: "%s",
      data: ["Norway", "Belgium", "Netherlands", "France", "Germany",
             "Austria", "Ireland", "Sweden", "Italy", "Spain"]
   },
   series: [{
      name: "Labour cost",
      format: ",.0f",
      suffix: " €/hr",
      data:   [52, 48, 47, 43, 42, 41, 41, 40, 39, 37],
      weight: [594, 627, 1118, 2925, 4444, 510, 529, 624, 2170, 1582]
   }]
};

var chart = new VariwideColumnChart("#chart", data, {
   titleArea: { text: "Labour Costs in Europe, 2023", height: 50 },
   legendArea: { width: 0 },
   yAxis: [{ gridlines: GridLineType.Major, title: { text: "€ per hour worked" } }],
   xAxis: [{ labels: { rotate: 45 } }],
   series: { labels: { visible: true } }
});
chart.draw();
```

**Data requirements**

| Field | Required | Description |
|-------|----------|-------------|
| `categories.data` | ✓ | One label per column |
| `series[0].data` | ✓ | Primary values — determine column **height** |
| `series[0].weight` | ✓ | Weight values — determine column **width** (proportional to total) |

> **Note:** `VariwideColumnChart` is designed for a single series. The `weight` array must have the same length as `categories.data`.

Each column's pixel width is `weight_i / sum(all weights) × plotAreaWidth`. Tick marks on the x-axis are placed at the midpoint of each column, so label spacing is non-uniform. Use `xAxis.labels.rotate` to avoid overlap when there are many categories. Hide the legend with `legendArea: { width: 0 }` — with per-column colours a series legend is not meaningful.
