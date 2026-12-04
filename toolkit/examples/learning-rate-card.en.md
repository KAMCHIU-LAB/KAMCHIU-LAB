# Learning Rate and a Single Parameter Update

**English** · [简体中文](learning-rate-card.md)

## Goal and Intuition

The model first makes a prediction with its current parameters, then computes the gradient of the loss with respect to each parameter. In ordinary gradient descent, the learning rate scales all these gradients by the same factor. Two parameters can therefore change by different amounts even when they share a learning rate.

## Formula and Notation

The prediction is `y=wx+b`, where `x` is the input, `w` is the weight, and `b` is the bias. The target is `t`, and the loss for a single example is `L=0.5(y−t)²`. Multiplying each parameter's gradient by the learning rate `η` determines its adjustment. The update rule is `new parameter value = old parameter value − η × gradient for that parameter`.

## Worked Example

Given `x=2`, `w=3`, `b=1`, `t=10`, and `η=0.1`, find the parameters, prediction, and loss after one update.

1. The forward pass gives `y=3×2+1=7`, an error of `y−t=−3`, and a loss of `L=0.5×9=4.5`.
2. Differentiate the loss with respect to the output to get `∂L/∂y=y−t=−3`. Increasing the weight by 1 increases the prediction by `x=2`, so `∂L/∂w=(−3)×2=−6`. Increasing the bias by 1 increases the prediction by 1, so `∂L/∂b=−3`.
3. Compute both gradients using the parameters before the update. The weight increases by `0.1×6=0.6` and the bias increases by `0.1×3=0.3`. The updated parameters are `w=3.6` and `b=1.3`.
4. A second forward pass gives `y=3.6×2+1.3=8.5` and a new loss of `0.5×(8.5−10)²=1.125`.

## Common Pitfalls and Limits

In this example, the weight gradient is twice the bias gradient, so the weight changes by twice as much at the same learning rate. With a learning rate of `0.5`, the same gradients would take the prediction to `14.5` and raise the loss to `10.125`. Assess the effect of the learning rate using the actual gradients.

## Practice Problem

Keep the initial inputs and parameters and change the learning rate to `0.2`. Find the updated `w`, `b`, `y`, and `L`.

## Answer and Self-Check

The updated parameters are `w=4.2` and `b=1.6`, giving `y=2×4.2+1.6=10` and `L=0`. Without notes, explain where both gradients come from, how much each parameter changes, and why hitting the target exactly depends on the numbers in this problem.
