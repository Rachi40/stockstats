Title: fix: true range was zero after a missing close
Repository: jealous/stockstats, into master
Branch: fix/tr-after-missing-close

---

The true range is the largest of three values, and two of them need the previous close. When that close is missing, `np.maximum` returns `NaN`, which then becomes zero. So the first bar after a gap gets a true range of 0, although its high and low are known.

This lowers everything that is based on it: `atr`, `pdi`, `ndi`, `chop`, `pgo` and `supertrend`. With bars that all have a range of 2, one missing close lowered `atr_5` from 2.0 to 1.6, and it needed several bars to recover.

`np.fmax` ignores the missing values, so the bar's own range, high minus low, is used. The first bar of the data already works like this. A bar without a high or low still gets 0, as before.

The new tests are in `tests/test_true_range_gap.py`. All tests pass except the four in `YFinanceCompatibilityTest`, which I left out because they download data from Yahoo Finance.

Assisted by Claude Code
