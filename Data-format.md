# Data format
> This document applies to version 0.0.1

Proteic.js uses the same data format for every visualisation. This format is an array of data points with a set of keys that might change for each type of visualisation or chart. The following is a list of examples for the current visualisations:

## Bar chart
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
## Gauge
## Swimlane
## Streamgraph
## Sunburst
