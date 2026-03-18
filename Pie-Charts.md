Each series produces one concentric ring of arc slices. The first series is the innermost ring.

```js
import { PieChart } from "@frnkclsst/d3charts";

var data = {
   categories: { format: "%s", data: ["North", "East", "South", "West"] },
   series: [
      { name: "2024", data: [30, 25, 20, 25] }
   ]
};

var chart = new PieChart("#chart", data);
chart.draw();
```

### Multiple series (concentric rings)

```js
series: [
   { name: "Inner", data: [30, 25, 20, 25] },
   { name: "Outer", data: [35, 20, 25, 20] }
]
```

`categories.data` provides the slice labels displayed in the tooltip and legend.
