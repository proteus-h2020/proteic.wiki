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

## Configuration
The default configuration can be found [here](https://github.com/proteus-h2020/proteic/blob/0.0.30/src/utils/defaults/linechart.js).

### Common configuration
Linechart uses the following modules:
* [[Common parameters]]
* [[XYAxes]]
* [[Legend]]
* [[Spinner]]
* [[Pause]]
* [[Brush]]
* [[Markers]]
* [[Annotations]]
* [[Statistics]]

### Linechart configuration
| Option                | Syntax examples                                       | Description                                                                                                                                   | Values                                                                                                                     |
|-----------------------|-------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| `areaOpacity`         | `0`<br>`0.4`<br>`1`                                   | Opacity of the areas                                                                                                                          | Float number between 0 and 1. 0 means deactivated areas.                                                                   |
| `curve`               | `Interpolation.CURVE_MONOTONE_X`                      | Interpolation used between points                                                                                                             | Any of the attributes of [Interpolation.ts](https://github.com/proteus-h2020/proteic/blob/0.0.30/src/svg/Interpolation.ts) |
| `maxNumberOfElements` | `0` (Unlimited)<br>`150`                              | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives. | Integer number. 0 means unlimited.                                                                                         |
| `nullValues`          | `['NULL', 'NUL', '\\N', NaN, null, 'NaN', undefined]` | Any value  contained in the array that is found in the data will be ignored by the chart.                                                     | Array of Objects                                                                                                           |

