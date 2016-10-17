<table>
  <tr>
    <th colspan="2">Status of this document</th>
  </tr>
  <tr>
    <td>Release</td>
    <td>0.0.1</td>
  </tr>
</table>

## Creating a bar chart
```js
var chart = new proteic.Barchart(data);
chart.draw();
```
[Example JSFiddle :bar_chart:](https://jsfiddle.net/jorgeyp/pdefe99m/)

## Configuration options
The default configuration can be found [here](https://github.com/proteus-h2020/proteic/blob/0.0.1/src/utils/defaults/barchart.js).

### Common configuration
Barchart uses [[Common parameters]], [[XYAxes configuration]].

### Barchart configuration
| Option                | Syntax examples | Description                         | Values  |
|-----------------------|-----------------|-------------------------------------|---------|
| `stacked`             | `true`          | Toggle stacked or grouped bar chart | Boolean |
