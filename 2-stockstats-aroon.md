Title: fix: aroon took a missing price for the highest and the lowest one
Repository: jealous/stockstats, into master
Branch: fix/aroon-missing-price

---

After a bar with a missing price, `aroon` is wrong for as long as that bar is in the window, which is 25 bars by default.

`_rolling_arg_index` keeps a queue of candidates for the highest and the lowest price. A comparison with `NaN` is always false, so later prices never remove a missing one from the queue. Once the older candidates have left the window, the missing bar counts as both the highest and the lowest.

With prices that rise by 1 on every bar, Aroon should stay at 100. With one missing bar it fell by 4 points per bar until it reached 0, and went back to 100 when the missing bar left the window. It now stays at 100, except for two bars at 96: the missing bar itself, and the bar where the oldest bar of the window is the missing one.

Missing prices are now left out of the queue. If a window has no price at all, the result is `NaN`.

The tests in `tests/test_aroon_gap.py` compare `aroon` with its definition, calculated window by window. All tests pass except the four in `YFinanceCompatibilityTest`, which I left out because they download data from Yahoo Finance.

Assisted by Claude Code
