# Experiment Design and Independent Confirmation

**English** · [简体中文](experiment-confirmation.md)

Use this workflow for algorithmic strategies, offline evaluation, and experiment retrospectives. Use the [experiment record template](../templates/experiment-record.en.md) to record the protocol first, then append results and decisions.

1. **Write a falsifiable hypothesis.** Define the primary comparison and specify the candidate, a strong simple baseline, the independent sampling unit, target scenarios, the primary threshold, and guardrail metrics.
2. **Fix the comparison protocol.** Record the scope of training, development, and confirmation. Specify what information each approach can access, the pairing keys, whether resource budgets are identical or differ, how missing runs are handled, and how intervals are calculated.
3. **Select the candidate on the development set.** Keep a record of the screening process and unsuccessful approaches. Freeze the candidate, configuration, code version, thresholds, and stopping conditions before starting confirmation runs.
4. **Confirm on held-out samples.** Compare using the frozen protocol. Pair results by scenario when approaches share scenarios. Record how the runs were completed separately from whether the results support the hypothesis.
5. **Append the decision.** Record what was actually run, the effect and interval, the costs, the worst-case scenarios, and the next step. If results on the confirmation set lead to a new selection, define a fresh held-out confirmation scope for the new decision.

## Fictional Example

In a simulated market, predicted conversion rates are too high. Screen smoothing strategies during development, then freeze one candidate and a feedback baseline that receives the same inputs. During confirmation, replay both strategies on the same set of 24 new markets, using each market as the pairing unit. The preset requirements are at least 3% relative improvement in the score, a paired difference interval with a lower bound above 0, and a decline in total conversions of at most 1%.

The candidate improves the score by 2.1% relative to the baseline, with an interval of 0.4% to 3.8%. Conversions decline by 0.2%. The interval lower bound and guardrail pass. The point estimate falls below the practical threshold. Record the decision as “Do not advance this round,” archive the failure scenarios, and retain the full protocol for later review.
