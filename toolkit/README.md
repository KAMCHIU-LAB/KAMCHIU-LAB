# 工作流 Skill 与提示词资源库

[English](README.en.md) · **简体中文**

[返回个人主页](../README.zh-CN.md) · [日常工具开发](../topics/tools/README.md)

每个任务都有可直接使用的资源。先照一份填好的样例做一遍，再换成自己的主题、数据或目标。

| 我想做什么 | 从哪里开始 | 模板和样例 |
| --- | --- | --- |
| 学懂一个概念或一章 | [学习文档提示词](prompts/learning-document.md) → [闭卷自测和复测](workflows/closed-book-review.md) | [知识卡模板](templates/learning-card.md) · [学习率计算样例](examples/learning-rate-card.md) · [有效 batch 复测](workflows/closed-book-review.md#填写样例) |
| 设计或复核一个实验 | [实验设计和独立确认](workflows/experiment-confirmation.md) · [历史回测复核](workflows/backtest-review.md) | [实验记录模板](templates/experiment-record.md)和[样例](workflows/experiment-confirmation.md#虚构样例) · [回测补充模板](workflows/backtest-review.md#回测补充记录)和[样例](workflows/backtest-review.md#模拟样例) |
| 交给 Agent 做一项工程改动 | [项目执行和核验](workflows/agent-handoff.md) | [任务交接模板](templates/agent-task.md) · [CSV 导入样例](workflows/agent-handoff.md#填写样例) |
| 算一个项目值不值得做 | [成本收益计算](workflows/cost-benefit.md) | [成本收益表](templates/project-value.md#成本收益表) · [逐步演算](examples/project-value-example.md#成本收益演算) |
| 把项目价值讲给评审或面试官 | [价值呈现](workflows/value-presentation.md) | [价值呈现稿](templates/project-value.md#价值呈现稿) · [汇报、README 与面试样例](examples/project-value-example.md#三种呈现方式) |
| 写文章并核查出处 | [写稿和审校提示词](prompts/editorial-draft-and-review.md) → [内容编辑和交付](workflows/editorial-production.md) | [选题与交付模板](workflows/editorial-production.md#选题与交付模板) · [审校和定稿样例](workflows/editorial-production.md#虚构样例) |
| 写简历或维护联系人表 | [简历 Skill](skills/resume-writer/SKILL.zh-CN.md) · [联系人 Skill](skills/network-profile-maintenance/SKILL.md) | [两份调用样例](examples/skill-invocations.md) · [联系人字段约定](skills/network-profile-maintenance/references/workbook-schema.md) |
| 修一张人像或处理一批照片 | [人像修图提示词](prompts/portrait-retouch.md) · [批量修图流程](workflows/portrait-processing.md) | [批次模板](workflows/portrait-processing.md#批次模板) · [样片和抽检示例](workflows/portrait-processing.md#虚构样例) |

## 使用方式

- **提示词**可直接复制到对话，填入自己的材料。
- **工作流**列出各步的输入、产物和检查点，可用来安排自己或 Agent 完成任务。
- **Skill** 可将整个文件夹复制到助手配置的技能目录，再用技能名调用。也可以把 `SKILL.md` 和它引用的参考文件一起交给助手。

## 添加自己的条目

按文件类型放进 `workflows/`、`prompts/` 或 `skills/`，再到上表对应任务补链接。可从[工作流模板](templates/workflow.md)、[提示词模板](templates/prompt.md)或[Skill 模板](templates/skill.md)开始。每次新增一份材料，附一条填好的示例，让读者能复查输入和结果。公开版使用可公开的来源和虚构示例。
