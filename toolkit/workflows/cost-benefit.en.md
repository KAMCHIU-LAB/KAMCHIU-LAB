# Project Cost-Benefit Analysis

**English** · [简体中文](cost-benefit.md)

When deciding whether to start a project, expand its use, or retire a tool, compare the candidate and the current approach at the same workload, quality requirements, and time horizon. Start with the [cost-benefit table](../templates/project-value.en.md#cost-benefit-table) to distinguish measured figures from assumptions used for extrapolation.

1. **Set the baseline and unit of measurement.** Describe the current approach, the candidate, and the decision to be made. Calculate per draft, per request, or per month, and record the workload, sampling scope, and quality requirements.
2. **List incremental costs.** One-time costs include development, integration, training, and migration. Recurring costs include tool fees, operating costs, maintenance, manual review, and rework. Use the same accounting rules before and after the change. If processing time per item already includes manual review, count review time once. Record sunk costs separately for the retrospective.
3. **Calculate incremental benefits.** Start with hours saved, actual expenses avoided, or additional contribution profit. Keep engineering quality, response time, and traceability in their original units. When assigning a monetary value to hours, state the hourly rate and how the freed time can be used. Track cash flow separately using actual payments and receipts.
4. **Calculate net benefit, ROI, and payback period.** Apply the formulas over the same time horizon and on the same accounting basis. If the workload varies, accumulate net benefit period by period and identify when it first turns positive.
5. **Recalculate after changing a key assumption.** Vary at least one assumption with a large effect, such as workload, rework rate after failures, or maintenance hours. List the quality thresholds, break-even conditions, and data to verify before continuing the pilot.

## Calculation Rules

| Metric | Calculation |
| --- | --- |
| Hours freed per period | Items per period × minutes saved per item ÷ 60 |
| Net benefit per period | Incremental benefits per period − incremental costs per period |
| Net benefit over the window | Total incremental benefits over the window − total recurring costs − one-time costs |
| ROI over the window | Net benefit over the window ÷ total incremental costs over the window × 100%. Total costs must be greater than 0. |
| Simple payback period | One-time investment ÷ stable net benefit per period. Use when net benefit is positive and roughly stable across periods. |

If saved hours are already reflected in an actual reduction in labor expenses, count them once in the total. If net benefit is zero or negative, the investment will never pay back under the stated assumptions. A payback period based on monetized capacity is an equivalent payback period. Calculate cash payback separately using actual cash flows.

Use the [editorial review case study](../examples/project-value-example.en.md) to work through the numbers, then use the [project value presentation workflow](value-presentation.en.md) to structure the report.
