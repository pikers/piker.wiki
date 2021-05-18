This page contains notes and links to resources on various uncommon technical indicators, patterns and charting resources. The collection seems important since you may not get exposed to such techniques and heuristics without firsthand experience trading or inside a trading community.

## Notable Trading View Contributors
- [robbooker](https://www.tradingview.com/u/robbooker/#published-scripts)
- [HPotter](https://www.tradingview.com/u/HPotter/#published-scripts)

## Volatility:
### ATR: [Average True Range](https://en.wikipedia.org/wiki/Average_true_range)
#### Properties:
 
 - Useful for *back-adjustments* in futures as well as a volatility measure
   - Invariant to a constant price offsets (as opposed to std) and thus good for splicing together monthlies into a continuous contract. 
 - Good heuristic for stop loss settings 
   - Provides a self-adjusting risk limit dependent on the market volatility for strategies without a fixed stop-loss placement.
   - Aids with position sizing, a larger ATR would suggest smaller positioning and vice-versa. 

#### Examples:
- trading view has an [`atr()`](https://www.tradingview.com/pine-script-reference/v4/#fun_atr) which implements the so called [`rma()`](https://www.tradingview.com/pine-script-reference/v4/#fun_rma) of TR (as in the wikipedia definition).

## Averaging
### TRIMA: [Triangular Moving Average](https://www.tradingtechnologies.com/xtrader-help/x-study/technical-indicator-definitions/triangular-moving-average-trima/)
A highly smoothed average of an average. Oddly there seems to be no strict definition despite there being multiple platform implementations:
- [example with Trading View](https://www.tradingview.com/script/MRkaCrh9-Triangular-Moving-Average/)
- [example for MetaTrader](https://www.mql5.com/en/code/23163)

