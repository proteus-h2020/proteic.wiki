| Version history                     |
|-------------------------------------|
| [0.0.30 (current)](https://github.com/proteus-h2020/proteic/wiki/XYAxes) |
| [0.0.1](https://github.com/proteus-h2020/proteic/wiki/XYAxes-(0.0.1)) |

The following configuration parameters can be applied to any visualisation that uses the XYAxis component.

| Option               | Syntax examples           | Description                                                                                     | Values                                                 |
|----------------------|---------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| `xAxisType`          | `linear`<br>`time`        | Type of the X axis. It can oly be linear or temporal                                            | `linear` or `time`                                     |
| `xAxisFormat`        | `%m/%d/%y`                | Format of the temporal X axis. It's only used if the axis type is temporal                      | [D3 date format](https://github.com/d3/d3-time-format) |
| `xAxisLabel`         | `Speed (m/s)`             | Label for the X axis                                                                            | String                                                 |
| `xAxisGrid`          | `false`                   | Show or hide horizontal grid lines in the background                                            | Boolean                                                |
| `xAxisMax`           | `auto` <br> `154`         | Set the maximum value of the X axis or set it as `auto` so it changes dynamically based on data | Number or `auto`                                       |
| `xAxisMin`           | `auto` <br> `154`         | Set the minimum value of the X axis or set it as `auto` so it changes dynamically based on data | Number or `auto`                                       |
| `xTicksTextRotation` | `0` <br> `-90` <br> `-65` | Sets the rotation of the X axis ticks labels.                                                   | Number                                                 |
| `yAxisType`          | `linear`<br>`time`        | Type of the Y axis. It can oly be linear or temporal                                            | `linear` or `time`                                     |
| `yAxisFormat`        | `%d`                      | Format of the temporal Y axis. It's only used if the axis type is temporal                      | [D3 date format](https://github.com/d3/d3-time-format) |
| `yAxisLabel`         | `Speed (m/s)`             | Label for the Y axis                                                                            | String                                                 |
| `yAxisGrid`          | `false`                   | Show or hide vertical grid lines in the background                                              | Boolean                                                |
| `yAxisMax`           | `auto` <br> `154`         | Set the maximum value of the Y axis or set it as `auto` so it changes dynamically based on data | Number or `auto`                                       |
| `yAxisMin`           | `auto` <br> `154`         | Set the minimum value of the Y axis or set it as `auto` so it changes dynamically based on data | Number or `auto`                                       |
| `xTicksTextRotation` | `0`,`-90`,`-65`           | Sets the rotation of the X axis ticks labels.                                                   | Number                                                 |
| `yAxisShow`          | `true`                    | Show or hide the Y axis.                                                                        | Boolean                                                |