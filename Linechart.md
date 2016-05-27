# Line chart
[Example JSFiddle :chart_with_upwards_trend:](https://jsfiddle.net/jorgeyp/wusvfru9/)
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
### General configuration
| Option | Syntax examples | Description | Values | Default value |
|---|---|---|---|---|
| `selector` | `div`<br>`.chart_container`<br>`#awesome_chart` | Selector for the HTML elements where the chart will be generated. | Tag, class or id [selectors](https://github.com/d3/d3/wiki/Selections) supported by D3 | `#chart` |
| `width` | `100px`<br>`80%`<br>`auto` | Width of the chart | Any of the possible [CSS height values](https://developer.mozilla.org/en/docs/Web/CSS/height#Values) | `100%` |
| `height` | `100` | Height of the chart | Integer number | `250` |
| `colorScale` | `Colors.category7()`<br>`d3.scale.category10()` | Color scale to be applied to the chart. Proteus-charts provides [a set of color scales :art:](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) in adition to D3 color scales. You can also define your own scales if you wish. | [Proteus](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) or [D3](https://github.com/d3/d3/wiki/Ordinal-Scales#categorical-colors) color scales | `Colors.category7()` |
| `area` | `false`<br>`true`| Show / hide translucent areas under the lines | Boolean | `false` |
| `areaOpacity` | `0`<br>`0.4`<br>`1` | Opacity of the areas | Float number between 0 and 1 | `0.4` |
| maxNumberOfElements | `0` (Unlimited)<br>`150` | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives. | Integer number. 0 means unlimited. | 10 |
| `transitionDuration` | `0`<br>`1000` | Duration of the transition animations in miliseconds. 0 disables the animations. | Integer number | `300` |
| `xaxis` | See [axes configuration](###Default configuration) | X Axis configuration. See [axes configuration](###Default configuration) | Object | See [default configuration](##Default configuration) |
| `xaxis` | See [axes configuration](###Default configuration) | Y Axis configuration. See [axes configuration](###Default configuration) | Object | See [default configuration](##Default configuration) || `` | ``<br>`` |  |  | `` |
| `` | ``<br>`` |  |  | `` |

## Default configuration
Here you can see the default configuration object for the line chart:
```js
selector: '#chart',
    xaxis: {
      label: 'X',
      ticks: 5
    },
    yaxis: {
      label: 'Y',
      ticks: 5
    },
    colorScale: Colors.category7(),
    area: false,
    areaOpacity: 0.4,
    margin: {
      top: 20,
      right: 20,
      bottom: 30,
      left: 50
    },
    width: '100%', // %, auto, or numeric 
    height: 250,
    style: {
      '.line': {
        'stroke-width': 2,
        'fill': 'none'
      },
      '.area': {
        'stroke-width': 0
      },
      '.axis': {
        'font': '10px sans-serif'
      },
      '.axis path,.axis line': {
        'fill': 'none',
        'stroke': '#000',
        'shape-rendering': 'crispEdge'
      },
      '.x.axis path': {
        'display': 'none'
      },
      '.x.axis.label, .y.axis.label': {
        'font': '12px sans-serif'
      }
    },
    markers: {
      shape: 'circle',
      size: 5,
      color: '#FFFCCA',
      outlineColor: '#537780',
      outlineWidth: 2
    },
    tooltip(data) {
      return JSON.stringify(data);
    },
    events: {
      down() {
        d3.select(this).classed('hover', false);
      },
      over() {
        d3.select(this)
          .transition()
          .duration(50)
          .attr('r', 7)
          ;
      },
      leave() {
        d3.select(this)
          .transition()
          .duration(50)
          .attr('r', 5)
          .style('stroke-width', 2);
      },
      click(d, i) {
        console.log(d, i);
      }
    },
    tickLabel: '',
    transitionDuration: 300,
    maxNumberOfElements: 10, // used by keepDrawing to reduce the number of elements in the current chart
    sortData: {
      descending: false,
      prop: 'x'
    }
```:chart_with_upwards_trend: