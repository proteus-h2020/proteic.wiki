| Version history                     |
|-------------------------------------|
| [0.0.30 (current)](https://github.com/proteus-h2020/proteic/wiki/Statistics) |

## Examples
![Confidence band example](https://raw.githubusercontent.com/proteus-h2020/proteic/development/images/confidende-band-rain.png)

## Confidence band
```js
chart.statistics([
    { type: 'confidenceBand', variable: 'flow', confidence: 'flowError',
      modifier: (confidence) => 0.1 * confidence }
])
```

## Configuration

| Option                  | Syntax examples | Description                            | Values |
|-------------------------|-----------------|----------------------------------------|--------|
| `confidenceBandOpacity` | `0.3`           | Set the opacity of the confidence band | Number |