All charts accept an optional third argument — a configuration object. If you don't provide options, sensible defaults are applied. See the individual Chart Options pages for all available properties.

```html
<script type="module">
  import { LineChart, GridLineTypes, MarkerTypes } from "@frnkclsst/d3charts";

  var data = { ... };

  var options = {
     titleArea: { text: "Monthly Temperature", height: 50 },
     legendArea: { title: "City", width: 120 },
     yAxis: { gridlines: GridLineTypes.Major, title: { text: "°C" } },
     plotOptions: {
        markers: { visible: true, type: MarkerTypes.Circle }
     }
  };

  var chart = new LineChart("#chart", data, options);
  chart.draw();
</script>
```
