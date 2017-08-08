The title of your chart. Optionally, you can also add a subtitle which will be shown beneath it.

```js
titleArea: {
   align: "center",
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

<a name="title.align" href="#title.align">#</a> title.<b>align</b>

Aligns to title inside the title area. 
- ```"left"```, 
- ```"center"``` - defaults to ```"center"``` if no value is provided. 
- ```"right"``` 

<a name="title.height" href="#title.height">#</a> title.<b>height</b>

Specifies the height of the title area in pixels.

<a name="title.margin" href="#title.margin">#</a> title.<b>margin</b>

Additional margin that will be added in front of the title when the ```align``` equals ```left```, or to the right when the ```align``` property equals ```right```. 

<a name="title.position" href="#title.position">#</a> title.<b>position</b>

- ```"top"```: title displayed at the top of the chart
- ```"bottom"```: title displayed at the bottom of the chart

<a name="title.subtitle" href="#title.subtitle">#</a> title.<b>subtitle</b>

Subtitle which will be shown beneath the main title.

<a name="title.text" href="#title.text">#</a> title.<b>text</b>

Title text.