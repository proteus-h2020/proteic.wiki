## Examples
![Confidence band example](https://raw.githubusercontent.com/proteus-h2020/proteic/development/images/confidende-band-rain.png)

## Confidence band
```js
chart.statistics([
    { type: 'confidenceBand', variable: 'flow', confidence: 'flowError',
      modifier: (confidence) => 0.1 * confidence }
])
```