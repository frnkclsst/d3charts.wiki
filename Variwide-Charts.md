A variwide chart is a column chart in which each column's **width** encodes a second data dimension (the `weight` field on the series), while the column's **height** encodes the primary value. Columns are packed edge-to-edge with no gaps, and each column receives a unique colour from the palette.

A common use case is comparing labour cost per hour (height) across countries while also showing each country's economic size via GDP (width).

### `VariwideColumnChart`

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

### Data requirements

| Field | Required | Description |
|-------|----------|-------------|
| `categories.data` | ✓ | One label per column |
| `series[0].data` | ✓ | Primary values — determine column **height** |
| `series[0].weight` | ✓ | Weight values — determine column **width** (proportional to total) |

> **Note:** `VariwideColumnChart` is designed for a single series. The `weight` array must have the same length as `categories.data`.

### How widths are calculated

Each column's pixel width is:

```
width_i = (weight_i / sum(all weights)) × plotAreaWidth
```

Columns are positioned consecutively starting from the left edge of the plot area, with no inner padding.

### X-axis labels

Tick marks are placed at the **midpoint** of each column rather than at evenly-spaced intervals, so each label aligns with its column. Because column widths vary, the label spacing is non-uniform. Use `xAxis.labels.rotate` to avoid overlap when there are many categories:

```js
xAxis: [{ labels: { rotate: 45 } }]
```

### Legend

With a single series each column has a different colour, making a per-series legend meaningless. Hide it by setting `legendArea.width` to `0`:

```js
legendArea: { width: 0 }
```
