| Version history                     |
|-------------------------------------|
| [0.0.30 (current)](https://github.com/proteus-h2020/proteic/wiki/Line-chart) |
| [0.0.1](https://github.com/proteus-h2020/proteic/wiki/Line-chart-(0.0.1)) |

## Creating a linechart
```js
var linechart = new proteic.Linechart(data);
linechart.draw();
```
[Example JSFiddle](https://jsfiddle.net/jorgeyp/5fnkk4tt/) :chart_with_upwards_trend:

## Configuration options
The default configuration can be found [here](https://github.com/proteus-h2020/proteic/blob/0.0.1/src/utils/defaults/linechart.js).

### Common configuration
Linechart uses [[Common parameters]], [[XYAxes]], [[Markers]], [[Legend]], [[Annotations]], [[Statistics]].

### Linechart configuration
| Option                | Syntax examples                                 | Description                                                                                                                                                                                                                                              | Values                                                                                                                                                                     |
|-----------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `areaOpacity`         | `0`<br>`0.4`<br>`1`                             | Opacity of the areas                                                                                                                                                                                                                                     | Float number between 0 and 1. 0 means deactivated areas.                                                                                                                   |
| `maxNumberOfElements` | `0` (Unlimited)<br>`150`                        | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives.                                                                                                            | Integer number. 0 means unlimited.                                                                                                                                         |

## Style 
Not applicable as of 0.0.1 release.

## Tooltips
Not applicable as of 0.0.1 release.

