# Data format
> This document applies to version 0.0.1

Proteic.js uses the same data format for every visualisation. This format is an array of data points with a set of keys that might change for each type of visualisation or chart. The following is a list of examples for the current visualisations:

## Bar chart
Properties:

| Property | value                  | Type    |
|----------|------------------------|---------|
| x        | Category in the X axis | String  |
| y        | Value in the Y axis    | Numeric |
| key      | data series            | String  |

Example:
```js
var data = [
  {x: 'SP', key: '- 18', y: 30},
  {x: 'SP', key: '+ 18 - 35', y: 25},
  {x: 'SP', key: '+ 35', y: 45},
  {x: 'FR', key: '- 18', y: 10},
  {x: 'FR', key: '+ 18 - 35', y: 50},
  {x: 'FR', key: '+ 35', y: 40},
  {x: 'BR', key: '- 18', y: 20},
  {x: 'BR', key: '+ 18 - 35', y: 40},
  {x: 'BR', key: '+ 35', y: 40}
];
```
## Line chart
```js
        var dataArea = [
            {key:'serie1', x:1, y:5},
            {key:'serie1', x:2, y:15},
            {key:'serie1', x:3, y:35},
            {key:'serie1', x:4, y:25},
            {key:'serie1', x:5, y:12},
            {key:'serie1', x:6, y:0},
            {key:'serie1', x:7, y:21},
            {key:'serie1', x:8, y:0},
            {key:'serie2', x:1, y:4},
            {key:'serie2', x:2, y:4},
            {key:'serie2', x:3, y:20},
            {key:'serie2', x:7, y:12},
            {key:'serie2', x:5, y:14},
            {key:'serie2', x:6, y:9},
            {key:'serie2', x:4, y:12},
            {key:'serie2', x:8, y:13}
    ];
```

With temporal data:

```js
        var temporalData = [
                    {key:'serie1', x: '01/01/16', y: 3},
                    {key:'serie1', x: '01/02/16', y: 5},
                    {key:'serie1', x: '01/03/16', y: 3},
                    {key:'serie1', x: '01/04/16', y: 8},
                    {key:'serie1', x: '01/04/16', y: 3},
                    {key:'serie1', x: '01/05/16', y: 5},
                    {key:'serie1', x: '01/06/16', y: 3},
                    {key:'serie1', x: '01/07/16', y: 8},
                    {key:'serie1', x: '01/08/16', y: 3},
                    {key:'serie1', x: '01/09/16', y: 5},
                    {key:'serie1', x: '01/10/16', y: 3},
                    {key:'serie1', x: '01/11/16', y: 8},
                    {key:'serie1', x: '01/12/16', y: 3},
                    {key:'serie1', x: '01/13/16', y: 5},
                    {key:'serie1', x: '01/14/16', y: 3},
                    {key:'serie1', x: '01/15/16', y: 8},
                    {key:'serie1', x: '01/19/16', y: 5}, //unsorted!!!! 
                    {key:'serie1', x: '01/16/16', y: 3},
                    {key:'serie1', x: '01/17/16', y: 8},
                    {key:'serie1', x: '01/18/16', y: 3},
                    {key:'serie1', x: '01/20/16', y: 3},
                    {key:'serie2', x: '01/10/16', y: 8},
                    {key:'serie2', x: '01/14/16', y: 5}
        ];
```
## Gauge
## Swimlane
## Streamgraph
## Sunburst
