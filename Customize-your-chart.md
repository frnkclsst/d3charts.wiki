Specify custom options for your chart by defining a JavaScript object. 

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