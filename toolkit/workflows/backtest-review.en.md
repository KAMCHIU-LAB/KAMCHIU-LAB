# Historical Backtesting and Robustness Review

**English** · [简体中文](backtest-review.md)

Use this workflow to check whether a historical strategy's results hold up when independently recalculated. Reuse the [experiment record template](../templates/experiment-record.en.md) and add assumptions about when trades can be executed and how costs are calculated.

1. Record the data release date, when the data became available, when signals were generated, and the execution assumptions. Distinguish later data revisions from the data actually available at the time.
2. Fix the benchmark, sample start and end dates, treatment of dividends and cash, transaction costs, and rebalancing method. Apply the same timing and valuation rules to the benchmark and candidate.
3. Record every threshold and window tested. Treat windows with a shared end date or overlapping windows drawn from the same market data as diagnostics across multiple windows.
4. Check turnover and cost sensitivity. Break down returns by sample period, then recalculate to see whether the advantage persists after removing the single largest contributing event. When reporting stability, explain the sampling unit and how multiple comparisons were handled.
5. Report reproducible historical findings, data quality limitations, failure conditions, and a record of changes. Evaluate forward performance separately on held-out data after freezing the strategy.

## Backtest Supplement

Add these fields to the experiment record. Save benchmark outputs for the same points in time so the results can be recalculated.

~~~text
Data version and when it was available at the time:
Timeline from signal generation to order placement to execution:
Sample window, buy-and-hold benchmark, and treatment of dividends and cash:
One-way transaction costs, turnover, and parameters tested:
Largest contributing event and result after substituting the benchmark for that event:
Results from overlapping windows and results from held-out data:
~~~

## Simulated Example

For a monthly alert strategy, the benchmark is buy-and-hold over the same period with dividends included. The candidate can trigger only after the monthly data is released, with trades executed on the next eligible trading day. Apply the agreed cost rules to both strategies. In this example, most of the full-period advantage comes from reducing exposure during a single crisis. Under the diagnostic procedure recorded in advance, substituting the benchmark position for that period reduces the advantage to zero. The report retains both results and describes the finding as a historical crisis case.
