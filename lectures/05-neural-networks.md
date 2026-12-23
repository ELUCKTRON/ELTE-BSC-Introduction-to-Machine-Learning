# 05 - Neural Networks

> Summary of lecture 05 of Introduction to Machine Learning. Not official material.

## The biological model
The human nervous system thinks, remembers, solves problems and makes decisions. Its basic unit is the **neuron**.

- About $10^{11}$ neurons, each linked to roughly 1000 others, so about $10^{14}$ connections.
- A neuron collects signals from other neurons through its **dendrites**; the **soma** combines them; if the total is strong enough the neuron *fires* and sends a signal along its **axon**; **synapses** pass it on to the next neurons.

| | Computer | Brain |
|---|---|---|
| Speed | several GHz | a neuron reacts in tens of ms |
| Mode | mostly serial | massively parallel |
| Recognising a face | hard, depends on view and background | about half a second |

The brain makes up for slow units by doing a huge amount in parallel.

## The artificial neuron
> **Definition.** An artificial neuron computes a weighted sum of its inputs and passes it through an activation function: $v = \sum_{i=1}^{n} w_i x_i - \theta$, $y = \varphi(v)$, where $\theta$ is the threshold.

| Biological | Artificial |
|---|---|
| soma | neuron (summing unit) |
| dendrite | input |
| axon | output |
| synapse | weight |

One neuron can only do simple processing; many connected neurons together produce complex behaviour.

### Activation functions
The activation keeps the output in a bounded range.

- **Step:** $y = 1$ if $v \ge 0$, else $y = 0$ (the threshold is already inside $v$).
- **Sigmoid:** $y = \dfrac{1}{1 + e^{-a v}}$, with $a$ controlling how steep it is; $y = 0.5$ at $v = 0$.

## The perceptron
The single-layer perceptron (Rosenblatt, 1958), built on the McCulloch-Pitts neuron, was the first model of learning with a teacher, i.e. supervised learning.

### Linear separability
With two inputs, the perceptron outputs 1 on one side of the line $w_1 x_1 + w_2 x_2 = \theta$ and 0 on the other side.

> **Theorem.** A single perceptron can only separate classes that a straight line (hyperplane) can separate.

This limitation was widely read as "neural networks can't do much", which led to a quiet period for the field in the 1970s. The claim was too strong: **multilayer** perceptrons can separate non-linearly separable classes, including XOR.

### Logic gates by hand
Pick weights and a threshold so the outputs match the truth table (output 1 iff $\sum w_i x_i \ge \theta$):

| Gate | Weights | Threshold $\theta$ |
|---|---|---|
| AND | $w_1 = w_2 = 1$ | 1.5 |
| OR | $w_1 = w_2 = 1$ | 0.5 |
| NOT | $w = -1$ | $-0.5$ |

Since every logical function can be built from AND, OR and NOT, networks of such neurons can compute anything Boolean, but the resulting networks get large. We would rather find weights directly.

> **Example (each pattern is an inequality).** For AND: $(0,0)\to 0$ gives $0 < \theta$; $(0,1)\to 0$ gives $w_2 < \theta$; $(1,0)\to 0$ gives $w_1 < \theta$; $(1,1)\to 1$ gives $w_1 + w_2 \ge \theta$. Infinitely many solutions exist.

> **Example (XOR is impossible).** XOR needs $0 < \theta$, $w_1 \ge \theta$, $w_2 \ge \theta$ and $w_1 + w_2 < \theta$. Adding the middle two gives $w_1 + w_2 \ge 2\theta > \theta$, a contradiction. One perceptron cannot do XOR.

## Training a perceptron
Instead of solving inequalities by hand, let the perceptron learn from its errors.

1. **Initialisation:** small random weights $w_i$ and threshold $\theta$ (e.g. in $[-0.5, 0.5]$); learning rate $0 < \eta < 1$.
2. **Activation:** for pattern $p$, compute $`y(p) = \text{step}\big(\sum_i x_i(p)\, w_i(p) - \theta\big)`$.
3. **Weight update:** error $e(p) = d(p) - y(p)$, then $w_i(p+1) = w_i(p) + \Delta w_i(p)$.
4. **Iteration:** move to the next pattern; repeat epochs until an entire epoch produces no error.

> **Rule (perceptron learning rule).** $`\Delta w_i(p) = \eta \, x_i(p) \, e(p)`$: change a weight only when the output is wrong, and only for inputs that were active.

> **Example.** Learn AND with $w = (0.2, 0.4)$, $\theta = 0.3$, $\eta = 0.1$. Epoch 1: $(0,1)$ gives $v = 0.1$, $y = 1$ but $d = 0$, so $e = -1$ and $w_2 \to 0.3$; the other patterns are correct. Epoch 2: $(0,1)$ gives $v = 0$, $y = 1$, again wrong, so $w_2 \to 0.2$. Epoch 3: all four patterns are correct with $w = (0.2, 0.2)$; training stops.

> **Pitfall.** The rule only converges if the classes are linearly separable; on XOR it keeps changing weights forever.

## In one minute
- Biological neurons sum inputs through dendrites and fire along the axon when the sum is large enough.
- Artificial neuron: $y = \varphi(\sum w_i x_i - \theta)$; synapse = weight.
- Activations: step or sigmoid.
- A single perceptron separates only linearly separable classes; AND, OR, NOT work, XOR does not.
- Multilayer networks overcome the XOR limit.
- Perceptron training: $\Delta w_i = \eta x_i e$, repeated epoch by epoch until no errors remain.
