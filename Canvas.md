The `canvas` is the area onto which your chart will be drawn. It contains the title area, legend area, and plot area.

```js
canvas: {
   border: {
      bottom: false,
      left: false,
      right: false,
      top: false
   },
   height: 0,
   width: 0
}
```

<a name="canvasheight" href="#canvasheight">#</a> canvas.<b>height</b>

Specifies the height of the canvas in pixels. The default is `0`, which means the container's computed height is used. Set this only when the container has no intrinsic height.

<a name="canvaswidth" href="#canvaswidth">#</a> canvas.<b>width</b>

Specifies the width of the canvas in pixels. The default is `0`, which means the container's computed width is used.

> Sizing the container via CSS is recommended. `canvas.height` / `canvas.width` are fallbacks only.
