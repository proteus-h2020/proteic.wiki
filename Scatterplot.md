<table>
  <tr>
    <th colspan="2">Status of this document</th>
  </tr>
  <tr>
    <td>Release</td>
    <td>0.0.3</td>
  </tr>
</table>

## Creating a scatterplot
```js
var chart= new proteic.Scatterplot(data);
chart.draw();
```
[Example JSFiddle](https://pending.example)

## Configuration options
The default configuration can be found [here](https://github.com/proteus-h2020/proteic/blob/0.0.3/src/utils/defaults/scatterplot.js).

### Common configuration
Scatterplot uses [[Common parameters]], [[XYAxes]], [[Markers]].

### Scatterplot configuration
| Option                | Syntax examples                                 | Description                                                                                                                                                                                                                                              | Values                                                                                                                                                                     |
|-----------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `maxNumberOfElements` | `0` (Unlimited)<br>`150`                        | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives.                                                                                                            | Integer number. 0 means unlimited.                                                                                                                                         |


