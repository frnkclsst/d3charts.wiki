An area within a chart that lists the label and visual appearance of each data series.

```js
legendArea: {
   border: {
      bottom: false,
      left: false,
      right: false,
      top: false
   },
   height: 0,
   position: "right",
   title: "Rainfall vs Temperature",
   width: 150
}
```

> **Note:** The option key is `legendArea` (not `legend`).

<a name="legendareaheight" href="#legendareaheight">#</a> legendArea.<b>height</b>

Height of the legend area in pixels. Relevant when `position` is `"top"` or `"bottom"`.

<a name="legendareaposition" href="#legendareaposition">#</a> legendArea.<b>position</b>

Where the legend sits relative to the chart:
* `"right"` (default)
* `"left"`
* `"top"`
* `"bottom"`

<a name="legendareatitle" href="#legendareatitle">#</a> legendArea.<b>title</b>

Optional heading displayed above the legend items.

<a name="legendareawidth" href="#legendareawidth">#</a> legendArea.<b>width</b>

Width of the legend area in pixels. Set to a value like `150` to show the legend. A width of `0` hides the legend.
