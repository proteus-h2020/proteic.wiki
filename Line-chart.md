<table>
  <tr>
    <th colspan="2">Status of this document</th>
  </tr>
  <tr>
    <td>Release</td>
    <td>0.0.1</td>
  </tr>
</table>

[Example JSFiddle](https://jsfiddle.net/jorgeyp/grh32kwm/) :chart_with_upwards_trend:

# Creating a linechart
```js
var linechart = new proteic.Linechart(data);
linechart.draw();
```

# Configuration options
## General
| Option | Syntax examples | Description | Values |
|-----------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `selector` | `div`<br>`.chart_container`<br>`#awesome_chart` | Selector for the HTML elements where the chart will be generated. | Tag, class or id [selectors](https://github.com/d3/d3/wiki/Selections) supported by D3 |
| `width` | `100px`<br>`80%`<br>`auto` | Width of the chart | Any of the possible [CSS height values](https://developer.mozilla.org/en/docs/Web/CSS/height#Values) |
| `height` | `100` | Height of the chart | Integer number |
| `colorScale` | `Colors.category7()`<br>`d3.scale.category10()` | Color scale to be applied to the chart. Proteus-charts provides [a set of color scales :art:](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) in adition to D3 color scales. You can also define your own scales if you wish. | [Proteus](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) or [D3](https://github.com/d3/d3/wiki/Ordinal-Scales#categorical-colors) color scales |
| `area` | `false`<br>`true` | Show / hide translucent areas under the lines | Boolean |
| `areaOpacity` | `0`<br>`0.4`<br>`1` | Opacity of the areas | Float number between 0 and 1 |
| `maxNumberOfElements` | `0` (Unlimited)<br>`150` | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives. | Integer number. 0 means unlimited. |
| `transitionDuration` | `0`<br>`1000` | Duration of the transition animations in miliseconds. 0 disables the animations. | Integer number |
| `margin` | See [margin configuration](##margin) | Margins configuration. See [margin configuration](##margin) | Object |
| `axis` | See [axes configuration](##Axes) | Axes configuration. See [axes configuration](##Axes) | Object |
| `markers` | See [markers configuration](##markers) | Markers configuration. See [markers configuration](##Markers) | Object |
| `events` | See [events configuration](##events) | Events configuration. See [events configuration](##events) | Object |
| `sortData` | See [sorting configuration](##sorting) | Sorting configuration. See [sorting configuration](##sorting) | Object |

## Margins 
| Option         | Syntax examples            | Description                | Values                                                                                                             |
|----------------|----------------------------|----------------------------|--------------------------------------------------------------------------------------------------------------------|
| `marginTop`    | `100px`<br>`80%`<br>`auto` | Top margin of the chart    | Any of the possible [CSS margin-top values](https://developer.mozilla.org/es/docs/Web/CSS/margin-top#Values)       |
| `marginRight`  | `100px`<br>`80%`<br>`auto` | Right margin of the chart  | Any of the possible [CSS margin-right values](https://developer.mozilla.org/es/docs/Web/CSS/margin-right#Values)   |
| `marginBottom` | `100px`<br>`80%`<br>`auto` | Bottom margin of the chart | Any of the possible [CSS margin-bottom values](https://developer.mozilla.org/es/docs/Web/CSS/margin-bottom#Values) |
| `marginLeft`   | `100px`<br>`80%`<br>`auto` | Left margin of the chart   | Any of the possible [CSS margin-left values](https://developer.mozilla.org/es/docs/Web/CSS/margin-left#Values)     |

## Axes 
## Style 
## Markers
## Tooltips
## Events
## Sorting
# Default configuration