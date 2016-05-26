# Line chart
## Creating a line chart
```js
var linechart = new Linechart(data);
linechart.draw();
```
## Configuring your line chart
At the moment of its creation, you can pass some custom configuration to your line chart to override the default one:
```js
var linechart = new Linechart(data, {height: 200, width: 300});
linechart.draw();
```