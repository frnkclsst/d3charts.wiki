### Providing options

```javascript
</script>
   var data = {
      ...
   };
   var options = {
      plotArea: {
         padding: 20
      }
   };

   var chart = new frnk.UI.Charts.LineChart("#chart", data, options);
   chart.draw();
</script>
```

### Specifying your chart size

You can specify the chart size in two places: on the container ```<div>``` element, or in the settings of your chart. If you specify the size in both locations, the chart will generally defer to the size specified in the HTML / CSS.

```javascript
</script>
   var data = {
      ...
   };
   var chart = new frnk.UI.Charts.LineChart("#chart", data);
   chart.draw();
</script>
```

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

Size specified in your settings
```json
"canvas": {
    "height": 300,
    "width": 600,
    "padding": 20
}
```

Your chart also has certain areas that an be controlled in the settings of your chart. 

![Chart Areas](http://www.frankclosset.be/d3/chart-areas.png)

### Concepts
- [Axes](https://github.com/frnkclsst/d3charts/wiki/Axes)
- [Canvas](https://github.com/frnkclsst/d3charts/wiki/Canvas)
- [Categories](https://github.com/frnkclsst/d3charts/wiki/Categories)
- [Series](https://github.com/frnkclsst/d3charts/wiki/Series)
- [Title](https://github.com/frnkclsst/d3charts/wiki/Title)
- [Tooltip](https://github.com/frnkclsst/d3charts/wiki/Tooltip)