There is no separate `AreaChart` class. Enable area fill on any line chart via `plotOptions.area.visible: true`.

### Basic area chart

```js
import { LineChart } from "@frnkclsst/d3charts";

var chart = new LineChart("#chart", data, {
   plotOptions: { area: { visible: true, opacity: 0.4 } }
});
chart.draw();
```

### Stacked area chart

```js
import { StackedLineChart } from "@frnkclsst/d3charts";

var chart = new StackedLineChart("#chart", data, {
   plotOptions: { area: { visible: true } }
});
chart.draw();
```

### 100% stacked area chart

```js
import { StackedPercentLineChart } from "@frnkclsst/d3charts";

var chart = new StackedPercentLineChart("#chart", data, {
   plotOptions: { area: { visible: true } }
});
chart.draw();
```

### Range area chart

Add `min` and `max` arrays to a series (omit `data`). Enable area fill.

```js
var data = {
   categories: { format: "%s", data: ["Jan", "Feb", "Mar"] },
   series: [
      { name: "Temp range", min: [2, 4, 8], max: [9, 14, 22] }
   ]
};

var chart = new LineChart("#chart", data, {
   plotOptions: { area: { visible: true } }
});
chart.draw();
```
