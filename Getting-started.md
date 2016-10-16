# Getting started with Proteic.js

## Get Proteic.js
You can [download the latest release](https://github.com/proteus-h2020/proteic/releases) and include the `proteic.min.js` script found in the `build/` directory into your HTML. You also need to include the latest release of [D3](https://d3js.org/) v4:

```html
<script type="text/javascript" src="proteic.min.js"></script>
<script type="text/javascript" src="https://d3js.org/d3.v4.min.js"></script>
```
 Alternatively, you can get the latest Master version of Proteic.js from [RawGit](http://rawgit.com/):
```html
<script type="text/javascript" src="https://cdn.rawgit.com/proteus-h2020/proteic/master/build/proteic.min.js"></script>
<script type="text/javascript" src="https://d3js.org/d3.v4.min.js"></script>
```

## Creating a chart
Proteic.js can be used with both or streaming data. The data format is the same for both cases and for every chart, although each chart might need a different set of keywords. You can find more information about this topic in the [[Data format]] wiki page and in the individual chart pages.

### With static data
As an example, we will create a simple bar chart. You can refer to the [[Bar chart]] documentation for more information or to the other charts pages for the rest of the charts.

To create a bar chart in Proteic.js we need to call the `proteic.Barchart()` object with *some data* and an *optional configuration* object.

First, we create the data in the Proteic.js [[Data format]]:

```js
var data = [
  {x: 'SP', key: '- 18', y: 30},
  {x: 'SP', key: '+ 18 - 35', y: 25},
  {x: 'SP', key: '+ 35', y: 45},
  {x: 'FR', key: '- 18', y: 10},
  {x: 'FR', key: '+ 18 - 35', y: 50},
  {x: 'FR', key: '+ 35', y: 40},
];
```

For this example, we will label the X and Y axes using a configuration object:
```js
var config = {
  xAxisLabel: 'Countries',
  yAxisLabel: 'People (%)'
};
```

We then create a new bar chart with our data and configuration:
```js
var barchart = new proteic.Barchart(data, config);
```

Finally, we draw the bar chart:
```js
barchart.draw();
```

### With straming data




