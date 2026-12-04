# 出价算法工程

[English](README.en.md) · **简体中文** · [返回主页](../../README.zh-CN.md)

研究转化响应估计出现偏差、转化反馈尚未回传时，怎样在预算和 CPA 约束下选择出价动作。

## 代表项目 · TrajectoryLab

[中文总览](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/README.zh-CN.md) · [主要结果与适用边界](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-findings.md) · [CPU 回放说明](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/reproduce.md)

基于公开 AuctionNet 做独立模拟实验。在 pCVR 高估 50% 的场景，3 个冻结响应模型在 24 个新模拟市场相对冻结反馈基线，转化提升 8.4%，CPA 违约频率下降 24.8 个百分点，CPA 惩罚评分提升 17.6%。结果适用于这次固定对手模拟的高估场景。

## 按问题深读

| 想看什么 | 入口 |
| --- | --- |
| 如何在同一响应模型下比较出价规则 | [实验方案](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-protocol.md) · [架构](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/architecture.md) |
| Flow Matching 如何采样候选动作的转化响应 | [生成式分支与种子复核](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-generative-findings.md)记录实现和额外决策价值尚未确认的原因。 |
| 转化还没回传时，补回估计能改善多少决策 | [延迟反馈结果](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-findings.md)记录独立确认评分 +1.21%，低于预设 +3% 实用门槛。[后续控制策略对照](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-strategy-findings.md)记录未晋级配置与停止决定。 |
| 实验是怎么从假设一步步走到结论的 | [研究记录](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-research-journal.md) · [通用实验设计模板](../../toolkit/workflows/experiment-confirmation.md) |

想查外部论文、工业实践与新工具，可以转到[行业洞察](../industry-insights/README.md)。关于实验和复现的问题欢迎发到 [TrajectoryLab Issues](https://github.com/KAMCHIU-LAB/trajectory-lab/issues)。
