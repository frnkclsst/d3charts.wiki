Range charts display a band between minimum and maximum values rather than a single line or bar growing from zero.

Supply `min` and `max` arrays on the series instead of `data`. Both arrays must have the same length as `categories.data`.

Range series work in `ColumnChart`, `BarChart`, and `LineChart` (with `plotOptions.area.visible: true`).

### Range line (area) chart

```js
import { LineChart } from "@frnkclsst/d3charts";

var data = {
   categories: { format: "%s", data: ["Jan", "Feb", "Mar", "Apr"] },
   series: [
      { name: "Temperature range", min: [2, 4, 8, 15], max: [9, 14, 22, 28] }
   ]
};

var chart = new LineChart("#chart", data, {
   plotOptions: { area: { visible: true } }
});
chart.draw();
```

### Range column chart

```js
import { ColumnChart } from "@frnkclsst/d3charts";

var data = {
   categories: { format: "%s", data: ["Q1", "Q2", "Q3", "Q4"] },
   series: [
      { name: "Range", min: [2, 5, 8, 12], max: [10, 15, 20, 25] }
   ]
};

var chart = new ColumnChart("#chart", data);
chart.draw();
```

### Range bar chart

```js
import { BarChart } from "@frnkclsst/d3charts";

var chart = new BarChart("#chart", data);
chart.draw();
```
