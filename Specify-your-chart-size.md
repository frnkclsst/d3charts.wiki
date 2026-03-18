Charts are responsive by default. A `ResizeObserver` is attached to the container in the constructor and triggers a full redraw whenever the container dimensions change. No extra configuration is needed.

You can specify the chart size in two places:
- on the container `<div>` element via CSS, or
- in the `canvas` option of your chart.

If you specify the size in both places, the CSS / container size takes precedence. The `canvas` values are used only when the container has no intrinsic size.

### Size via CSS (recommended)

```css
#chart {
   width: 700px;
   height: 300px;
   position: relative;
}
```

### Size via chart options

```js
var options = {
   canvas: {
      height: 300,
      width: 700
   }
};

var chart = new LineChart("#chart", data, options);
chart.draw();
```

> By default, both `canvas.height` and `canvas.width` are `0`, which means the container's computed dimensions are used.
