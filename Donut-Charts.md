`DonutChart` is a `PieChart` with `innerRadius` preset to `0.6`.

```js
import { DonutChart } from "@frnkclsst/d3charts";

var chart = new DonutChart("#chart", data);
chart.draw();
```

You can also configure `innerRadius` manually on a `PieChart`:

```js
import { PieChart } from "@frnkclsst/d3charts";

var chart = new PieChart("#chart", data, {
   plotOptions: { pie: { innerRadius: 0.4 } }
});
chart.draw();
```

> `innerRadius: 0` = full pie (default). Any value between `0` and `1` creates a donut hole proportional to the outer radius.
