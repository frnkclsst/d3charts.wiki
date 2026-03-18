The title area of your chart. Optionally, you can also add a subtitle which will be shown beneath it.

```js
titleArea: {
   align: "left",
   border: {
      bottom: false,
      left: false,
      right: false,
      top: false
   },
   height: 50,
   margin: 15,
   position: "top",
   subtitle: "Source: wikipedia.org",
   text: "Population Growth per Region"
}
```

<a name="titleareaalign" href="#titleareaalign">#</a> titleArea.<b>align</b>

Aligns the title inside the title area:
* `"left"` (default)
* `"center"`
* `"right"`

<a name="titleareaheight" href="#titleareaheight">#</a> titleArea.<b>height</b>

Height of the title area in pixels. Set to a value like `50` to show the title. The title area is hidden when `height` is `0`.

<a name="titleareamargin" href="#titleareamargin">#</a> titleArea.<b>margin</b>

Additional left/right margin offset before alignment is applied. Default: `15`.

<a name="titleareaposition" href="#titleareaposition">#</a> titleArea.<b>position</b>

* `"top"` — title displayed above the chart (default)
* `"bottom"` — title displayed below the chart

<a name="titleareasubtitle" href="#titleareasubtitle">#</a> titleArea.<b>subtitle</b>

Secondary text shown beneath the main title.

<a name="titleareatext" href="#titleareatext">#</a> titleArea.<b>text</b>

Main title text.
