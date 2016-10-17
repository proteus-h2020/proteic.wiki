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
The default configuration can be found [here](https://github.com/proteus-h2020/proteic/blob/0.0.1/src/utils/defaults/linechart.js).

## General
| Option                | Syntax examples                                 | Description                                                                                                                                                                                                                                              | Values                                                                                                                                                                     |
|-----------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `selector`            | `div`<br>`.chart_container`<br>`#awesome_chart` | Selector for the HTML elements where the chart will be generated.                                                                                                                                                                                        | Tag, class or id [selectors](https://github.com/d3/d3/wiki/Selections) supported by D3                                                                                     |
| `colorScale`          | `Colors.category7()`<br>`d3.scale.category10()` | Color scale to be applied to the chart. Proteus-charts provides [a set of color scales :art:](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) in adition to D3 color scales. You can also define your own scales if you wish. | [Proteus](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) or [D3](https://github.com/d3/d3/wiki/Ordinal-Scales#categorical-colors) color scales |
| `areaOpacity`         | `0`<br>`0.4`<br>`1`                             | Opacity of the areas                                                                                                                                                                                                                                     | Float number between 0 and 1. 0 means deactivated areas.                                                                                                                   |
| `maxNumberOfElements` | `0` (Unlimited)<br>`150`                        | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives.                                                                                                            | Integer number. 0 means unlimited.                                                                                                                                         |

## Chart size
| Option   | Syntax examples            | Description         | Values                                                                                               |
|----------|----------------------------|---------------------|------------------------------------------------------------------------------------------------------|
| `width`  | `100px`<br>`80%`<br>`auto` | Width of the chart  | Any of the possible [CSS height values](https://developer.mozilla.org/en/docs/Web/CSS/height#Values) |
| `height` | `100`                      | Height of the chart | Integer number                                                                                       |

## Margins 
| Option         | Syntax examples            | Description                | Values                                                                                                             |
|----------------|----------------------------|----------------------------|--------------------------------------------------------------------------------------------------------------------|
| `marginTop`    | `100px`<br>`80%`<br>`auto` | Top margin of the chart    | Any of the possible [CSS margin-top values](https://developer.mozilla.org/es/docs/Web/CSS/margin-top#Values)       |
| `marginRight`  | `100px`<br>`80%`<br>`auto` | Right margin of the chart  | Any of the possible [CSS margin-right values](https://developer.mozilla.org/es/docs/Web/CSS/margin-right#Values)   |
| `marginBottom` | `100px`<br>`80%`<br>`auto` | Bottom margin of the chart | Any of the possible [CSS margin-bottom values](https://developer.mozilla.org/es/docs/Web/CSS/margin-bottom#Values) |
| `marginLeft`   | `100px`<br>`80%`<br>`auto` | Left margin of the chart   | Any of the possible [CSS margin-left values](https://developer.mozilla.org/es/docs/Web/CSS/margin-left#Values)     |

## Axes 
| Option        | Syntax examples    | Description                                                                | Values                                                 |
|---------------|--------------------|----------------------------------------------------------------------------|--------------------------------------------------------|
| `xAxisType`   | `linear`<br>`time` | Type of the X axis. It can oly be linear or temporal                       | `linear` or `time`                                     |
| `xAxisFormat` | `%m/%d/%y`         | Format of the temporal X axis. It's only used if the axis type is temporal | [D3 date format](https://github.com/d3/d3-time-format) |
| `xAxisLabel`  | `Speed (m/s)`      | Label for the X axis                                                       | String                                                 |
| `yAxisType`   | `linear`<br>`time` | Type of the Y axis. It can oly be linear or temporal                       | `linear` or `time`                                     |
| `yAxisFormat` | `%d`               | Format of the temporal Y axis. It's only used if the axis type is temporal | [D3 date format](https://github.com/d3/d3-time-format) |
| `yAxisLabel`  | `Speed (m/s)`      | Label for the Y axis                                                       | String                                                 |

## Style 
Not applicable as of 0.0.1 release.

## Markers
| Option               | Syntax examples | Description                            | Values                    |
|----------------------|-----------------|----------------------------------------|---------------------------|
| `markerShape`        | `circle`        | Shape of the markers                   | Only `circle` as of 0.0.1 |
| `markerSize`         | `5`             | Size of the markers in pixels          | Numeric                   |
| `markerOutlineWidth` | `2`             | Width of the markers outline in pixesl | Numeric                   |

## Tooltips
Not applicable as of 0.0.1 release.

## Events

