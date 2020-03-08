This page contains notes and links to resources on various technical indicators, patterns and charting resources.
Every heading is a link to a major resource (normally wikipedia) but further references are encouraged in each topic's *resources* subsection.

## Volatility:
### [Average True Range](https://en.wikipedia.org/wiki/Average_true_range)
#### Properties:
 
 - Useful for *back-adjustments* in futures as well as a volatility measure
   - Invariant to a constant price offsets (as opposed to std) and thus good for splicing together monthlies into a continuous contract. 
 - Good heuristic for stop loss settings 
   - Provides a self-adjusting risk limit dependent on the market volatility for strategies without a fixed stop-loss placement.
   - Aids with position sizing, a larger ATR would suggest smaller positioning and vice-versa. 

#### Examples:
- trading view has an [`atr()`](https://www.tradingview.com/pine-script-reference/v4/#fun_atr) which implements the so called [`rma()`](https://www.tradingview.com/pine-script-reference/v4/#fun_rma) of TR (as in the wikipedia definition).
## Non-regular Charting:
### Renko
 - [trading view support](https://www.tradingview.com/blog/en/renko-charts-based-on-ohlc-17013/)

## Charting:
- [webull](https://app.webull.com/)
- [tradingview](http://tradingview.com/)
- [chartiq](https://www.chartiq.com/html5-charting-library/), ([github](https://github.com/ChartIQ))


