`ComboChart` renders each series as either a column or a line, based on `series.type`. Columns are drawn first (behind lines).

```js
import { ComboChart, GridLineType } from "@frnkclsst/d3charts";

var data = {
   categories: { format: "%s", data: ["Jan", "Feb", "Mar", "Apr"] },
   series: [
      { name: "Rainfall",    type: "column", data: [50, 70, 40, 90], axis: "R", suffix: " mm" },
      { name: "Temperature", type: "line",   data: [7, 12, 9, 16],  axis: "T", suffix: " °C" }
   ]
};

var chart = new ComboChart("#chart", data, {
   yAxis: [
      { name: "R", orient: "left",  gridlines: GridLineType.Major, title: { text: "Rainfall (mm)" } },
      { name: "T", orient: "right", title: { text: "Temperature (°C)" } }
   ]
});
chart.draw();
```

Series without a `type` property are skipped. Valid values for `type` are `"column"` and `"line"`.
