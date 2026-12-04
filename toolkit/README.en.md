# Toolkit for Workflows, Skills, and Prompts

**English** · [简体中文](README.md)

[Back to the profile](../README.md) · [Everyday tool development](../topics/tools/README.en.md)

Each task has resources you can use directly. Start by following a completed example, then try it with your own topic, data, or goal.

| What you want to do | Where to start | Templates and examples |
| --- | --- | --- |
| Learn a concept or a chapter | [Learning document prompt](prompts/learning-document.en.md) → [Closed-book self-test and retest](workflows/closed-book-review.en.md) | [Knowledge card template](templates/learning-card.en.md) · [Learning rate calculation example](examples/learning-rate-card.en.md) · [Effective batch size retest](workflows/closed-book-review.en.md#completed-example) |
| Design or review an experiment | [Experiment design and independent confirmation](workflows/experiment-confirmation.en.md) · [Historical backtest review](workflows/backtest-review.en.md) | [Experiment record template](templates/experiment-record.en.md) and [example](workflows/experiment-confirmation.en.md#fictional-example) · [Supplemental backtest record](workflows/backtest-review.en.md#backtest-supplement) and [example](workflows/backtest-review.en.md#simulated-example) |
| Hand off an engineering change to an agent | [Project execution and verification](workflows/agent-handoff.en.md) | [Task handoff template](templates/agent-task.en.md) · [CSV import example](workflows/agent-handoff.en.md#completed-example) |
| Work out whether a project is worth doing | [Cost-benefit calculation](workflows/cost-benefit.en.md) | [Cost-benefit table](templates/project-value.en.md#cost-benefit-table) · [Step-by-step calculation](examples/project-value-example.en.md#cost-benefit-calculation) |
| Explain a project's value to a reviewer or interviewer | [Presenting project value](workflows/value-presentation.en.md) | [Project value draft](templates/project-value.en.md#project-value-draft) · [Project report, README, and interview examples](examples/project-value-example.en.md#three-ways-to-present-the-value) |
| Write an article and verify its sources | [Drafting and review prompts](prompts/editorial-draft-and-review.en.md) → [Editorial production and delivery](workflows/editorial-production.en.md) | [Topic selection and delivery template](workflows/editorial-production.en.md#topic-selection-and-delivery-template) · [Review and finalization example](workflows/editorial-production.en.md#fictional-example) |
| Write a resume or maintain a contact workbook | [Resume Writer Skill](skills/resume-writer/SKILL.md) · [Contact Workbook Maintenance Skill](skills/network-profile-maintenance/SKILL.en.md) | [Two skill invocation examples](examples/skill-invocations.en.md) · [Contact workbook field conventions](skills/network-profile-maintenance/references/workbook-schema.en.md) |
| Retouch a portrait or process a batch of photos | [Portrait retouching prompt](prompts/portrait-retouch.en.md) · [Batch portrait retouching workflow](workflows/portrait-processing.en.md) | [Batch template](workflows/portrait-processing.en.md#batch-template) · [Sample edits and spot-check example](workflows/portrait-processing.en.md#fictional-example) |

## How to use the toolkit

- **Prompts** can be copied into a conversation and filled in with your own materials.
- **Workflows** list the inputs, outputs, and checks for each step. Use them to organize a task for yourself or an agent.
- **Skills** can be installed by copying the entire skill folder into the assistant's configured skills directory and then invoking the skill by name. You can also give the assistant the canonical `SKILL.md` together with its referenced files.

## Add your own resources

Place the file in `workflows/`, `prompts/`, or `skills/` according to its type, then link it from the relevant task in the table. Start with the [workflow template](templates/workflow.en.md), [prompt template](templates/prompt.en.md), or [Skill template](templates/skill.en.md). Include a completed example with each new resource so readers can check the inputs and results. For public versions, use sources that can be shared publicly and fictional examples.
