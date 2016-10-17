<table>
  <tr>
    <th colspan="2">Status of this document</th>
  </tr>
  <tr>
    <td>Release</td>
    <td>0.0.1</td>
  </tr>
</table>

# XYAxis
The following configuration parameters can be applied to any visualisation that uses the XYAxis component.

| Option        | Syntax examples    | Description                                                                | Values                                                 |
|---------------|--------------------|----------------------------------------------------------------------------|--------------------------------------------------------|
| `xAxisType`   | `linear`<br>`time` | Type of the X axis. It can oly be linear or temporal                       | `linear` or `time`                                     |
| `xAxisFormat` | `%m/%d/%y`         | Format of the temporal X axis. It's only used if the axis type is temporal | [D3 date format](https://github.com/d3/d3-time-format) |
| `xAxisLabel`  | `Speed (m/s)`      | Label for the X axis                                                       | String                                                 |
| `yAxisType`   | `linear`<br>`time` | Type of the Y axis. It can oly be linear or temporal                       | `linear` or `time`                                     |
| `yAxisFormat` | `%d`               | Format of the temporal Y axis. It's only used if the axis type is temporal | [D3 date format](https://github.com/d3/d3-time-format) |
| `yAxisLabel`  | `Speed (m/s)`      | Label for the Y axis                                                       | String                                                 |
