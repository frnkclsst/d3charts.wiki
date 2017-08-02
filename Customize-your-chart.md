Even though not needed, you can specify custom options for your chart by defining a JavaScript object and passing custom options found under the "Chart Options" section to it. If you don't provide options, a default theme will be used.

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

   var chart = new new Sdl.D3charts.LineChart("#chart", data, options);
   chart.draw();
</script>
```