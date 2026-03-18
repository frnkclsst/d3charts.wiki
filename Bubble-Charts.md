Bubble charts are a variant of `ScatterChart`. Add a `size` array to Y series to scale each marker independently.

```js
import { ScatterChart } from "@frnkclsst/d3charts";

var data = {
   categories: { format: "%s", data: ["A", "B", "C", "D"] },
   series: [
      { name: "X",       data: [10, 20, 30, 40] },
      { name: "Group 1", data: [5, 15, 25, 35], size: [2, 4, 6, 8] },
      { name: "Group 2", data: [8, 12, 22, 30], size: [3, 3, 5, 7] }
   ]
};

var chart = new ScatterChart("#chart", data);
chart.draw();
```

Each `size` value is multiplied by 10 to produce the d3 symbol area. If `size` is omitted, all bubbles render at the default marker size set by `plotOptions.markers.size`.
