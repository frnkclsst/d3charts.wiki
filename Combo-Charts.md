A combo chart lets you render each series differently. Currently supported are lines combined with columns.

![Combo Chart](http://www.frankclosset.be/d3/combo-dual-axes2.png)

When providing your data, the ```type``` property will specify whether the series needs to be drawn as a ```line``` or a ```column```.

```javascript
var data = {
   categories: {
      format: "%s",
      data: ["Jan", "Feb", "Mar", "Apr", "May", "Jun", 
             "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
   },
   series: [{
      name: "Rainfall US",
      axis: "Rainfall",
      data: [49.9, 71.5, 106.4, 129.2, 144.0, 176.0, 
             135.6, 148.5, 216.4, 194.1, 95.6, 54.4],
      type: "column",
      suffix: " mm"
    }, {
      name: "Rainfall Europe",
      axis: "Rainfall",
      data: [129.94, 31.53, 16.40, 149.21, 174.05, 189.07, 
             235.68, 48.58, 16.49, 94.11, 55.64, 44.43],
      suffix: " mm",
      type: "column"
   }, {
      name: "Temperature",
      axis: "Temperature",
      data: [7.0, 6.9, 9.5, 14.5, 18.2, 21.5, 
             25.2, 26.5, 23.3, 18.3, 13.9, 9.6],
      type: "line",
      suffix: " °C"
   }]
};
```