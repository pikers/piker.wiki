This page contains notes and links to resources on various technical indicators, patterns and charting resources.
Every heading is a link to a major resource (normally wikipedia) but further references are encouraged in each topic's *resources* subsection.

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
## Non-regular Charting:
### Renko
 - [trading view support](https://www.tradingview.com/blog/en/renko-charts-based-on-ohlc-17013/)
 - [what are renko bars](https://renkotraders.com/renko-trading-basics/what-are-renko-bars/)

## Charting Platforms:
### [webull](https://app.webull.com/)
A new US broker offering a full trading platform and free real-time data.
- an extensive [charting app](https://app.webull.com/stocks) with free real-time data for US and CSE securities, a few currency pairs and many indices
- a reverse engineering project for their API is [currently underway on Github](https://github.com/tedchou12/webull/)
 
### [tradingview](http://tradingview.com/)
The next-gen web charting platform.
- realtime data for US securities 
- they have a decent [wiki](https://www.tradingview.com/wiki/Main_Page)
- a pine script (their declarative scripting language) [user manual](https://www.tradingview.com/pine-script-docs/en/v4/index.html)
- up to 3 free studies per chart

### [chartiq](https://www.chartiq.com/html5-charting-library/)
- a paid for HTML5 library for embedding in web services
- they have a [github](https://github.com/ChartIQ)


