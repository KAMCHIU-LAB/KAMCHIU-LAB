# Learning Document Prompt

**English** · [简体中文](learning-document.md)

Copy the full prompt below and fill in the topic. Attach any existing handouts, notes, or cards. To work through a single concept, set the scope to one card or specify the particular step that is causing difficulty.

## Copyable Prompt

~~~text
Write a learning document in Chinese using Markdown. The goal is to explain the principles in my own words, solve problems independently, and decide how to apply the ideas in a different setting.

Topic: [Required]
Prior knowledge and sticking points: [Optional. Assume basic algebra and programming, with no prior systematic study of this topic.]
Goal and scope: [Optional. For example, an introduction, interview preparation, hands-on project work, a single card, or a full chapter.]
Reference material: [Optional. Attach handouts, code, existing documents, or file paths.]

For a broad topic, open with a short learning path. Order the cards by prerequisites and mark essential and advanced material. For a single concept, go directly to one card. Let the number of cards follow from the steps needed to understand the topic. Reuse an example across dependent concepts when it can show how the output of one step becomes the input to the next.

Write each card in this order.

1. Goal and intuition. Describe the real-world problem and where it arises in training, inference, or the practical workflow. State what the step acts on, what inputs it takes, what it produces, and why it is needed. When a short analogy helps, use one sentence and map it back to the actual objects.
2. Formula or rule. Define symbols and terms when they first appear. Explain what each represents, where it comes from, and its units or tensor shape when applicable. State the key assumptions and what observations the statistics cover. For ratios, explain what the numerator and denominator each count. For tensors, start by explaining what each axis represents, then identify the axis being operated on, the axes that remain, and what one output element represents.
3. Worked example. Restate the problem in plain language and identify what is given and what must be found. Prefer a single example and small numbers that can be calculated by hand. Check the given conditions, choose a rule, substitute values step by step, show intermediate results, and interpret the answer. Give a brief reason for each key step. If the problem specifies only shapes, derive the output shape first. If needed, use a separate numerical example to show how to calculate individual elements. For an engineering workflow, trace one concrete request and explain who checks it, how its state changes, and what happens if a step fails.
4. Common pitfalls and limits. Pick the concept or step that is easiest to confuse with this one. Use the same input or scenario to compare them and explain what each acts on. If an assumption determines the conclusion, show which step changes and what happens to the result when that assumption changes.
5. Practice problem and answer. Give a variation that changes a number, shape, or condition. Keep the question and answer separate. Show the key steps in the answer and give one criterion that checks understanding without notes, such as “Explain why the reordering result has to be checked first in this case.”

Use concrete objects and verbs. If you say “transform features,” “optimize,” or “process data,” identify the data, show how the operation works, and explain what it produces and why it helps. For a long calculation, isolate the smallest step first, then return to the full problem. Add code when it helps check a formula or explain behavior, and include clear inputs and outputs.

If asked to expand an existing document, keep its numbering and terminology and add the explanation where the reader first gets stuck. Before delivering, verify the notation, units, shapes, example arithmetic, and consistency between each problem and its answer. Label any numbers invented for teaching examples as assumptions. Return the complete learning document directly.
~~~

## Quick Start

An assistant with access to this file can use it as a template and take a request like the one below. When copying the full prompt, enter the same information in the corresponding fields.

> Topic: Learning rate and parameter updates. Prior knowledge: Can compute the forward pass and loss, but it is unclear why the same learning rate changes different parameters by different amounts. Goal and scope: One card using `y=wx+b`. Calculate the prediction and loss before and after the update by hand.

See the [completed learning rate card](../examples/learning-rate-card.en.md). To write a card yourself, use the [blank learning card](../templates/learning-card.en.md), then follow the [closed-book self-assessment workflow](../workflows/closed-book-review.en.md) to retest with a variation of the problem.
