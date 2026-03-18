Tooltips appear when hovering over a data point. By default, the tooltip shows the category, the series name, and the formatted value.

```js
tooltip: {
   title: "Rainfall vs Temperature",
   valueSuffix: " mm",
   valuePointFormat: ".2f"
}
```

<a name="tooltiptitle" href="#tooltiptitle">#</a> tooltip.<b>title</b>

Fixed heading shown at the top of every tooltip. Default: `""`.

<a name="tooltipvaluesuffix" href="#tooltipvaluesuffix">#</a> tooltip.<b>valueSuffix</b>

Unit text appended to every value in the tooltip, e.g. `" mm"` or `" °C"`. Falls back to each series' own `suffix` property. Default: `""`.

<a name="tooltipvaluepointformat" href="#tooltipvaluepointformat">#</a> tooltip.<b>valuePointFormat</b>

A [d3-format](https://d3js.org/d3-format) string applied to tooltip values. Falls back to each series' own `format` property. Default: `""`.
