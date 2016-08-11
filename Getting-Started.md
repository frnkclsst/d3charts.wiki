## Installation

1. Install dependencies

 ```
 npm install gulp-cli -g
 npm install
 ```

2. Build and start server

 ```
 gulp serve
 ```

The following page will open `http://localhost:9005/index.html

## Creating charts

Add an element to which your chart will be bound

```html
<div id="chart" />
```

Define the settings of your chart

```js
<script>
var settings = {
	"canvas": {
		"height": 300,
		"width": 600,
		"padding": 50
	},
	"xAxis": {
		"gridlines": "none",
		"position": "top",
		"labels": {
			"rotate": "0"
		},
		"tickmark": "no",
		"title": {
			"text": "Month"
		}
	},
	"yAxis": {
		"gridlines": "none",
		"position": "left",
		"tickmark": "yes",
		"tickmark": "no",
		"title": {
			"text": "Temperature"
		}
	},
	"categories": {
		"format": "%s",
		"data": ["Jan", "Feb", "Mar", "Apr", "May", "Jun",
			 "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
	},
	"series": {
		"data": [{
				"name": "Tokyo",
				"data": [7, 6.9, 9.5, 14.5, 18, 21.5, 25.2, 26.5, 23.3, 18.3, 13.9, 9.6]
			}, {
				"name": "New York",
				"data": [-0.2, 0.8, 5.7, 11.3, 17, 22, 24.8, 24.1, 20.1, 14.1, 8.6, 2.5]
			}, {
				"name": "Berlin",
				"data": [-0.9, 0.6, 3.5, 8.4, 13.5, 17, 18.6, 17.9, 14.3, 9, 3.9, 1.0]
			}, {
				"name": "London",
				"data": [3.9, 4.2, 5.7, 8.5, 11.9, 15.2, 17, 16.6, 14.2, 10.3, 6.6, 4.8]
			}]
	}
};
</script>
```

Draw your chart

```js
</script>
	var chart = new frnk.UI.Charts.LineChart(settings, "#chart");
	chart.draw();
</script>
```

## Chart settings

See [Chart Settings](Chart Settings)