# Closed-Book Self-Testing and Retesting

**English** · [简体中文](closed-book-review.md)

Choose 3–5 questions per round. Cover at least one area among formula calculations, explanations of mechanisms, code tracing, and troubleshooting. Keep the first attempt, feedback, and later retest in the same entry.

1. **Make a closed-book first attempt.** Write down the derivation, code, or reasoning and mark where progress stalled. If you consult a reference, record the step at which you began using outside help.
2. **Check each answer.** Use the original question and grading criteria to classify conclusions as correct, omitted, incorrect, or insufficiently supported. List up to three gaps to address first. Leave unanswered topics marked as pending assessment.
3. **Do a focused practice exercise.** Target the first cause of error by changing the numbers or adding a boundary condition. Keep both the original answer and the correction so the specific improvement is visible.
4. **Retest with a variation after an interval.** Use new inputs to check whether you can reach the result independently and explain the boundary conditions. Record how you answered and the supporting evidence.

## Answer Template

~~~text
Date / question number / original question / time taken:
First attempt method (closed-book, with references, or restating after seeing the answer):
First answer and intermediate work:
Steps with uncertainty:
Check results and evidence:
Follow-up questions and answers:
Cause of error and focused practice exercise:
Retest date / new question / independent result:
~~~

## Completed Example

The original question asks for the effective batch size with 2 samples per GPU, 4 GPUs, and 4 gradient accumulation steps. The first answer is 8, and the work shows that only one step was counted. After checking, the practice exercise breaks the calculation into three factors by counting the samples per GPU, the GPUs working in parallel at each step, and the accumulation steps. The retest uses 3 samples per GPU, 2 GPUs, and 5 accumulation steps. The closed-book answer is 30, under the assumptions that each GPU processes different samples and all steps contribute to the same update.
