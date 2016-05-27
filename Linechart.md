# Line chart
## Creating a line chart
```js
var linechart = new Linechart(data);
linechart.draw();
```
## Configuring your line chart
At the moment of its creation, you can pass a JSON object with some custom configuration to your line chart. This will override the default one:
```js
var linechart = new Linechart(data, {height: 200, width: 300});
linechart.draw();
```
The available options for the configuration object are described in the [configuration options](#configuration options) section.
## Configuration options