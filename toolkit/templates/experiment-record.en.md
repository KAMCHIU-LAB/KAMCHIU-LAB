# Experiment Record Template

**English** · [简体中文](experiment-record.md)

Copy this template into a separate file. Record the design before freezing it. After the run, append what actually happened and the resulting decision.

~~~markdown
# [Experiment name]

Status: [proposed / frozen / running / decided / aborted]
Configuration, code commit, and data version: [fill in]

## Before the Run

- Question and current evidence:
- Falsifiable hypothesis, candidates, and strong baselines:
- Training, development, and confirmation scope:
- Visible data, label timing, independent units, and pairing keys:
- Conditions for a fair comparison and resource budget:
- Primary metric, threshold, interval estimation method, and guardrail metrics:
- Maximum number of attempts, stopping rule, and frozen version:

## After the Run

- Actual runs, omissions, deviations, and recovery:
- Sample size, effect and interval, guardrail metrics, and resource use:
- Worst-case scenarios, costs, and conclusions this experiment cannot support:
- Decision and rationale:
- Where to find results for public verification:
~~~

[Worked example of a confirmation decision](../workflows/experiment-confirmation.en.md#fictional-example)
