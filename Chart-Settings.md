## Canvas

<a name="canvas.height" href="#canvas.height">#</a> canvas.<b>height</b>

The height of your chart if no value is provided in your css. By default, the height is taken from your css.

<a name="canvas.padding" href="#canvas.padding">#</a> canvas.<b>padding</b>

<a name="canvas.width" href="#canvas.width">#</a> canvas.<b>width</b>

## Categories

<a name="categories.format" href="#categories.format">#</a> categories.<b>format</b>

<a name="categories.data" href="#categories.data">#</a> categories.<b>data</b>

## xAxis

```json
"xAxis": {
   "gridlines": "none",
   "labels": {
      "rotate": "0"
   },
   "orient": "top",
   "tickmarks": "no",
   "title": {
      "text": "Year"
   }
}
```
<a name="xAxis.gridlines" href="#xAxis.gridlines">#</a> xAxis.<b>gridlines</b>

<a name="xAxis.labels" href="#xAxis.labels">#</a> xAxis.<b>labels</b>

<a name="xAxis.orient" href="#xAxis.orient">#</a> xAxis.<b>orient</b>

If orientation is specified, if sets the position of the Axis.

The following orientations are supported:
* ```"top"``` - horizontal axis with ticks above the domain path
* ```"bottom"``` - horizontal axis with ticks below the domain path

If <i>orientation</i> is not specified, the orientation defaults to ```"bottom"```.

<a name="xAxis.ticks" href="#xAxis.ticks">#</a> xAxis.<b>ticks</b>

<a name="xAxis.tickmarks" href="#xAxis.tickmarks">#</a> xAxis.<b>tickmarks</b>

<a name="xAxis.title" href="#xAxis.title">#</a> xAxis.<b>title</b>

## yAxis

```json
"yAxis": {
   "gridlines": "none",
   "labels": {
      "rotate": "0"
   },
   "orient": "left",
   "tickmarks": "no",
   "title": {
      "text": "Population"
   }
}
```
<a name="yAxis.gridlines" href="#yAxis.gridlines">#</a> yAxis.<b>gridlines</b>

<a name="yAxis.labels" href="#yAxis.labels">#</a> yAxis.<b>labels</b>

<a name="yAxis.orient" href="#yAxis.orient">#</a> yAxis.<b>orient</b>

If orientation is specified, if sets the position of the Axis.

The following orientations are supported:
* ```"left"``` - vertical axis with ticks to the left of the domain path
* ```"right"``` - vertical axis with ticks to the right of the domain path

If <i>orientation</i> is not specified, the orientation defaults to ```"left"```.

<a name="yAxis.ticks" href="#yAxis.ticks">#</a> yAxis.<b>ticks</b>

<a name="yAxis.tickmarks" href="#yAxis.tickmarks">#</a> yAxis.<b>tickmarks</b>

<a name="yAxis.title" href="#yAxis.title">#</a> yAxis.<b>title</b>

## Series

## Title

The title is displayed at the top of the chart. Optionally, you can add a subtitle always shown beneath it.

```json
"title": {
   "align": "center",
   "height": 50,
   "margin": 15,
   "subtitle": "Source: wikipedia.org",
   "text": "Population Growth per Region"
}
```

<a name="title.align" href="#title.align">#</a> title.<b>align</b>

Aligns to title inside the title area. Possible values for the ```align``` attribute are ```left```, ```center``` and ```right```, and defaults to ```center``` if no value is provided.

<a name="title.height" href="#title.height">#</a> title.<b>height</b>

<a name="title.margin" href="#title.margin">#</a> title.<b>margin</b>

<a name="title.subtitle" href="#title.subtitle">#</a> title.<b>subtitle</b>

<a name="title.text" href="#title.text">#</a> title.<b>text</b>

## Tooltip

![tooltip](http://www.frankclosset.be/d3/tooltip-example.png)