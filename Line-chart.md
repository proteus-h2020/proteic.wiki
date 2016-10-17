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

## Configuration options
The default configuration can be found [here](https://github.com/proteus-h2020/proteic/blob/0.0.1/src/utils/defaults/linechart.js).

### Common configuration
Linechart uses [[Common parameters]], [[XYAxes configuration]].

### Linechart configuration
| Option                | Syntax examples                                 | Description                                                                                                                                                                                                                                              | Values                                                                                                                                                                     |
|-----------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `areaOpacity`         | `0`<br>`0.4`<br>`1`                             | Opacity of the areas                                                                                                                                                                                                                                     | Float number between 0 and 1. 0 means deactivated areas.                                                                                                                   |
| `maxNumberOfElements` | `0` (Unlimited)<br>`150`                        | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives.                                                                                                            | Integer number. 0 means unlimited.                                                                                                                                         |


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

