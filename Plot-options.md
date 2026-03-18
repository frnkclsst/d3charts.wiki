```js
plotOptions: {
   animation: {
      duration: 1000,
      ease: "linear"
   },
   area: {
      visible: false,
      opacity: 0.4
   },
   bands: {
      innerPadding: 0.5,
      outerPadding: 0.5
   },
   colors: ["red", "green", "blue"],
   line: {
      interpolation: "linear"
   },
   markers: {
      visible: true,
      size: 6,
      type: "circle"
   },
   pie: {
      innerRadius: 0
   }
}
```

<a name="plotoptionsanimationduration" href="#plotoptionsanimationduration">#</a> plotOptions.<b>animation.duration</b>

Duration of the enter animation in milliseconds. Set to `0` to disable animation. Default: `1000`.

<a name="plotoptionsanimationease" href="#plotoptionsanimationease">#</a> plotOptions.<b>animation.ease</b>

Easing function applied to the enter animation:
* `"linear"` (default)
* `"quad"`
* `"cubic"`
* `"sin"`
* `"exp"`
* `"circle"`
* `"elastic"`
* `"back"`
* `"bounce"`

<a name="plotoptionsareavisible" href="#plotoptionsareavisible">#</a> plotOptions.<b>area.visible</b>

Boolean. When `true`, the area beneath each line is filled. Default: `false`. See [Area charts](https://github.com/frnkclsst/d3charts/wiki/Area-Charts).

<a name="plotoptionsareaopacity" href="#plotoptionsareaopacity">#</a> plotOptions.<b>area.opacity</b>

Opacity of the filled area. `0` is fully transparent, `1` is fully opaque. Default: `0.4`.

<a name="plotoptionsbandsinnerpadding" href="#plotoptionsbandsinnerpadding">#</a> plotOptions.<b>bands.innerPadding</b>

Fraction of the band width reserved as gap between bands (0–1). Default: `0.5`.

<a name="plotoptionsbandsouterpadding" href="#plotoptionsbandsouterpadding">#</a> plotOptions.<b>bands.outerPadding</b>

Fraction of the band width reserved as gap at the outer edges (0–1). Default: `0.5`.

<a name="plotoptionscolors" href="#plotoptionscolors">#</a> plotOptions.<b>colors</b>

Ordered list of CSS color strings assigned to series in order. Cycles automatically when there are more series than colors. If not provided, a built-in 20-color palette is used.

<a name="plotoptionslineinterpolation" href="#plotoptionslineinterpolation">#</a> plotOptions.<b>line.interpolation</b>

Controls the curve used to draw line and area shapes:
* `"linear"` (default) — straight segments between points
* `"basis"` — B-spline
* `"cardinal"` — Cardinal spline
* `"catmull-rom"` — Catmull-Rom spline
* `"natural"` — natural cubic spline
* `"monotone"` / `"monotone-x"` — monotone cubic (preserves monotonicity)
* `"step"` — step function at midpoint
* `"step-before"` — step before each point
* `"step-after"` — step after each point

<a name="plotoptionsmarkersvisible" href="#plotoptionsmarkersvisible">#</a> plotOptions.<b>markers.visible</b>

Boolean. When `true`, a marker is shown at each data point on line and scatter charts. Default: `true`.

<a name="plotoptionsmarkerssize" href="#plotoptionsmarkerssize">#</a> plotOptions.<b>markers.size</b>

Marker size. The value is multiplied by 10 to produce the d3 symbol area. Default: `6`.

<a name="plotoptionsmarkerstype" href="#plotoptionsmarkerstype">#</a> plotOptions.<b>markers.type</b>

Marker shape applied to all series:
* `"circle"` (default)
* `"cross"` — Greek cross or plus sign
* `"diamond"` — rhombus
* `"square"` — axis-aligned square
* `"triangle-down"` — downward-pointing equilateral triangle
* `"triangle-up"` — upward-pointing equilateral triangle
* `"mixed"` — cycles through all shapes; useful for distinguishing series without relying on colour alone

Per-series override: set `marker` on the individual serie. See [series.marker](https://github.com/frnkclsst/d3charts/wiki/Load-your-data#seriesmarker).

<a name="plotoptionspieinnerradius" href="#plotoptionspieinnerradius">#</a> plotOptions.<b>pie.innerRadius</b>

Fraction of the outer radius cut out as the donut hole (0–1). Default: `0` (full pie). Any value between `0` and `1` creates a donut hole proportional to the outer radius.

Use the `DonutChart` class as a convenient alternative to setting `innerRadius` manually — it presets `innerRadius` to `0.6`.
