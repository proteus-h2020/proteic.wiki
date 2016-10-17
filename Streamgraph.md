<table>
  <tr>
    <th colspan="2">Status of this document</th>
  </tr>
  <tr>
    <td>Release</td>
    <td>0.0.1</td>
  </tr>
</table>

## Creating a streamgraph
```js
var chart = new proteic.Streamgraph(data);
chart.draw();
```
[Example JSFiddle](https://jsfiddle.net/jorgeyp/aaq9g5fr/)

## Configuration options
The default configuration can be found [here](https://github.com/proteus-h2020/proteic/blob/0.0.1/src/utils/defaults/streamgraph.js).

### Common configuration
Streamgraph uses [[Common parameters]], [[XYAxes]].

### Streamgraph configuration
| Option                | Syntax examples                                 | Description                                                                                                                                                                                                                                              | Values                                                                                                                                                                     |
|-----------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `maxNumberOfElements` | `0` (Unlimited)<br>`150`                        | Maximum number of elements displayed in the chart when using real-time data. Old elements will be removed from the chart as new data arrives.                                                                                                            | Integer number. 0 means unlimited.                                                                                                                                         |

