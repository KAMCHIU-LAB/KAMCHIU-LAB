# Ads bidding

**English** · [简体中文](README.md) · [Profile](../../README.md)

How should a bidding system choose a bid adjustment when predicted conversion rates drift or feedback has yet to arrive? The experiments evaluate these decisions under budget and CPA constraints.

## Featured project · TrajectoryLab

[Project overview](https://github.com/KAMCHIU-LAB/trajectory-lab) · [Findings and limitations](https://github.com/KAMCHIU-LAB/trajectory-lab#evidence-so-far) · [CPU replay guide](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/reproduce.md)

An independent simulation study uses public AuctionNet data and a fixed set of opponents. With conversion probability overestimated by 50%, three frozen response models were evaluated across 24 new simulated markets. Against a frozen feedback baseline, conversions increased 8.4%, CPA violation frequency fell 24.8 percentage points, and the CPA-penalized score improved 17.6%. These figures describe that specific stress test.

## Explore the experiments

| Question | Evidence |
| --- | --- |
| How can bidding rules be compared using the same response model? | [Experiment protocol](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-protocol.md) · [System architecture](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/architecture.md) |
| Does sampling conversion responses with flow matching improve decisions? | The [generative bidding study](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-generative-findings.md) describes the sampler, the second training seed, and why additional decision value remains unconfirmed. |
| Can estimating pending conversions improve decisions? | The [delayed feedback study](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-findings.md) found a 1.21% score gain in independent confirmation, below the prespecified 3% threshold. [Follow-up experiments](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-strategy-findings.md) record which configurations were stopped and why. |
| How did a question become an experiment and a decision? | [Research journal (Chinese)](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-research-journal.md) · [Experiment design workflow](../../toolkit/workflows/experiment-confirmation.en.md) |

Find papers and engineering practice in [Industry research](../industry-insights/README.en.md). Discuss methods or reproduction in [TrajectoryLab Issues](https://github.com/KAMCHIU-LAB/trajectory-lab/issues).
