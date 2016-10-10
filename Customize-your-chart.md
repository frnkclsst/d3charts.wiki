Even though not needed, you can specify custom options for your chart by defining a JavaScript object. All custom options can be found under the "Chart Options" section. If you don't provide options, a default theme will be used.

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

   // the option parameter is optional
   var chart = new frnk.UI.Charts.LineChart("#chart", data, options);
   chart.draw();
</script>
```