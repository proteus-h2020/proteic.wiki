<table>
  <tr>
    <th colspan="2">Status of this document</th>
  </tr>
  <tr>
    <td>Release</td>
    <td>0.0.1</td>
  </tr>
</table>

The following configuration parameters can be applied to any visualisation.

| Option       | Syntax examples                                 | Description                                                                                                                                                                                                                                              | Values                                                                                                                                                                     |
|--------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `selector`   | `div`<br>`.chart_container`<br>`#awesome_chart` | Selector for the HTML elements where the chart will be generated.                                                                                                                                                                                        | Tag, class or id [selectors](https://github.com/d3/d3/wiki/Selections) supported by D3                                                                                     |
| `colorScale` | `Colors.category7()`<br>`d3.scale.category10()` | Color scale to be applied to the chart. Proteus-charts provides [a set of color scales :art:](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) in adition to D3 color scales. You can also define your own scales if you wish. | [Proteus](https://github.com/proteus-h2020/proteus-charts/wiki/Proteus-color-scales) or [D3](https://github.com/d3/d3/wiki/Ordinal-Scales#categorical-colors) color scales |