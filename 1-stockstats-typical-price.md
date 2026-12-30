Title: fix: typical price was zero on a bar with a missing price
Repository: jealous/stockstats, into master
Branch: fix/tp-missing-price

---

#254 fixed a typical price of zero on a bar without trades. The same happens on a bar with missing prices: `_tp` fills the missing value with zero, and the indicators that use it read that as a price.

I used 60 bars that rise slowly from 100 to 106 and removed the prices of bar 30. The value on the bar after it is:

| | no gap | gap, before | gap, after this change |
|---|---|---|---|
| `vwma` | 102.5 | 95.1 | 102.4 |
| `cr` | 122.2 | 604.2 | 122.2 |
| `cci` | 123.8 | 39.3 | 139.3 |
| `wt1` | 74.6 | 37.3 | 76.0 |

On the missing bar itself, `cci` was -466.7.

Changes:

- `tp` and `middle` stay `NaN` on that bar.
- `vwma` leaves out the volume of a bar without a price, because that volume would pull the average down.
- `mad`, which `cci` uses, skips missing values, as `sma` already does. Before, one missing value made it `NaN` for the whole window.
- `cci` is `NaN` on the missing bar.

Data without missing prices gives the same results as before.

The new tests are in `tests/test_typical_price_gap.py`. All tests pass except the four in `YFinanceCompatibilityTest`, which I left out because they download data from Yahoo Finance.

Assisted by Claude Code
