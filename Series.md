Options applied uniformly to data labels across all series.

```js
series: {
   labels: {
      format: ".1f",
      rotate: false,
      visible: false
   }
}
```

<a name="serieslabelsformat" href="#serieslabelsformat">#</a> series.<b>labels.format</b>

A [d3-format](https://d3js.org/d3-format) string overriding each series' own `format` for labels. Default: `""` (uses the series' own format).

<a name="serieslabelsrotate" href="#serieslabelsrotate">#</a> series.<b>labels.rotate</b>

Boolean. Rotate labels 90°. Useful for narrow column and bar charts. Default: `false`.

<a name="serieslabelsvisible" href="#serieslabelsvisible">#</a> series.<b>labels.visible</b>

Boolean. Render value labels at each data point. Default: `false`.
