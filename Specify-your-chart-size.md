You can specify the chart size in two places: 
- on the container ```<div>``` element, or 
- in the settings of your chart. 

If you specify the size in both locations, the chart will generally defer to the size specified in the HTML / CSS.

Size specified in your css
```css
#chart {
    height: 300px;
    min-width: 300px;
    min-height: 300px;
    position: fixed;
    width: 700px;
}
```

Size specified in your chart options
```js
var options = {
   canvas: {
      height: 300,
      width: 600
   }
}

var chart = new Sdl.D3charts.LineChart.LineChart("#chart", data, options);
chart.draw();
```

