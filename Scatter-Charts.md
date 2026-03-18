`ScatterChart` plots points on a two-dimensional linear scale. `series[0]` provides the X values; `series[1..n]` provide Y values.

```js
import { ScatterChart } from "@frnkclsst/d3charts";

var data = {
   categories: { format: "%s", data: ["A", "B", "C", "D"] },
   series: [
      { name: "X",       data: [10, 20, 30, 40] },
      { name: "Group 1", data: [5, 15, 25, 35] },
      { name: "Group 2", data: [8, 12, 22, 30] }
   ]
};

var chart = new ScatterChart("#chart", data);
chart.draw();
```

Add a `size` array to Y series to scale markers individually (bubble chart variant). See [Bubble charts](https://github.com/frnkclsst/d3charts/wiki/Bubble-Charts).
