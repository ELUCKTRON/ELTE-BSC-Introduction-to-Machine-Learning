# 04 - Supervised Learning

> Summary of lecture 04 of Introduction to Machine Learning. Not official material.

## Learning instead of programming
- **Classic programming:** input + program give the output.
- **Supervised learning:** inputs + desired outputs are given; the computer produces the program (the model).
- **Unsupervised learning:** only inputs are given; the computer finds structure in them.

> **Definition.** *Machine learning*: a branch of AI where a system improves at a task by finding patterns in observed data. An agent *learns* if its performance improves from observations.

Two task types:

- **Classification:** the output is one value from a finite set (dog / cat / bird).
- **Regression:** the output is a number (a price, a temperature).

Three kinds of feedback: supervised (input-output pairs), unsupervised (no feedback, e.g. clustering), reinforcement (rewards and punishments for actions).

## The supervised setup
We get $P$ training patterns $(x_1^{(p)}, \dots, x_n^{(p)}, d^{(p)})$: an $n$-dimensional input and a desired output $d$. The model computes $y$; the error $e = d - y$ is fed back to adjust the model.

> **Definition.** There is an unknown true function $f$ with $d = f(x)$. Learning searches a *hypothesis space* $H$ for a *hypothesis* (model) $h \in H$ that approximates $f$ well.

Every learner is a combination of three choices:

| Component | Examples |
|---|---|
| Representation | rules, fuzzy system, decision tree, neural network, SVM |
| Evaluation | error, accuracy, cost, entropy |
| Optimisation | gradient-based methods, evolutionary algorithms |

## Generalisation
Performance on the training set is not the goal; performance on *unseen* data is.

> **Definition.** $h$ *generalises* well if it predicts the outputs of a separate test set accurately.

- **Underfitting:** the model is too simple and misses the pattern; poor on both training and test data.
- **Overfitting:** the model memorises the training set, including noise; great on training data, poor on test data. Causes: too complex a model, too little data, data not diverse enough.

> **Mistake.** Judging a model only by its training accuracy. A large gap between training and test accuracy is the classic sign of overfitting.

## Decision trees
A decision tree maps a vector of attribute values to one decision through a sequence of tests: start at the root, follow the branch matching the attribute value, stop at a leaf that holds the answer. Inputs and outputs can be discrete or continuous.

> **Property.** A Boolean decision tree is equivalent to a logical formula $`\text{Output} \Leftrightarrow (\text{Path}_1 \lor \text{Path}_2 \lor \dots)`$, where each path is a conjunction of attribute tests leading to a "true" leaf.

### Learning a tree
Greedy, top-down: pick the most important attribute, split the data on it, then solve each subset as a smaller problem. "Most important" = largest *information gain*, the expected drop in entropy of the output.

> **Formula (entropy).** For class proportions $p_k$: $H = -\sum_k p_k \log_2 p_k$. A 50/50 split has $H = 1$ bit; a pure set has $H = 0$.

> **Formula (information gain).** $`\text{Gain}(A) = H(\text{parent}) - \sum_v \frac{n_v}{n} H(\text{subset}_v)`$, summing over the values $v$ of attribute $A$.

> **Example.** Will we wait for a table? 12 examples, 6 yes and 6 no, so $H = 1$. Splitting on *Patrons*: None (0 yes / 2), Some (4 / 4), Full (2 / 6). Only Full is mixed, with $H(1/3) \approx 0.918$, so $\text{Gain} = 1 - \tfrac{6}{12}\cdot 0.918 \approx 0.54$. Splitting on restaurant *Type*, where each type is half yes and half no, gives gain 0. So *Patrons* goes to the root.

The learned tree is usually shorter than a hand-made one, but it only fits the examples, not the true function.

### Overfitting and pruning
- More attributes make overfitting more likely; more training examples make it less likely.
- **Pruning:** look at a test node whose children are all leaves; if the test looks irrelevant (low information gain, checked with a significance test), replace it with a leaf.

| Pros | Cons |
|---|---|
| easy to understand | greedy search gives suboptimal accuracy |
| scales to large data | very deep trees are slow to evaluate |
| handles discrete and continuous inputs | unstable: one new example can change the whole tree |
| does classification and regression | |

## Linear regression
Predict a continuous value from features by fitting a line (or hyperplane).

> **Formula.** Univariate model: $h_w(x) = w_1 x + w_0$. Squared (L2) loss over $N$ examples: $L(w) = \sum_{j=1}^{N} \big(y_j - h_w(x_j)\big)^2$.

Setting the partial derivatives to zero gives a closed form:

$$w_1 = \frac{N\sum x_j y_j - \sum x_j \sum y_j}{N\sum x_j^2 - \left(\sum x_j\right)^2}, \qquad w_0 = \frac{\sum y_j - w_1 \sum x_j}{N}$$

> **Example.** Points $(1,2), (2,4), (3,5)$: $N=3$, $\sum x = 6$, $\sum y = 11$, $\sum xy = 25$, $\sum x^2 = 14$. Then $w_1 = (75-66)/(42-36) = 1.5$ and $w_0 = (11 - 9)/3 \approx 0.67$, so $h(x) = 1.5x + 0.67$.

### Gradient descent
For harder models there is no closed form, so we walk downhill on the loss:

1. Start at a random point in weight space.
2. Estimate the gradient of the loss.
3. Take a small step in the steepest downhill direction.
4. Repeat until the loss stops decreasing.

It is hill climbing turned upside down (minimising loss instead of maximising gain). The **learning rate** $\alpha$ sets the step size.

> **Rule (update).** $w_i \leftarrow w_i - \alpha \frac{\partial L}{\partial w_i}$. For the line, with the chain rule (factor 2 folded into $\alpha$): $w_0 \leftarrow w_0 + \alpha \sum_j (y_j - h_w(x_j))$ and $`w_1 \leftarrow w_1 + \alpha \sum_j (y_j - h_w(x_j))\,x_j`$.

Using one example per update is *stochastic* gradient descent; summing over all examples is *batch* gradient descent.

> **Pitfall.** Too large $\alpha$ overshoots and can diverge; too small $\alpha$ converges very slowly.

## In one minute
- Supervised learning learns a function from input-output pairs; classification gives classes, regression gives numbers.
- A learner = representation + evaluation + optimisation.
- The goal is generalisation; watch for underfitting (too simple) and overfitting (too complex, too little data).
- Decision trees split greedily on the attribute with the highest information gain (entropy drop).
- Pruning removes irrelevant tests to fight overfitting; trees are readable but unstable.
- Linear regression minimises squared error; it has a closed form for a line.
- Gradient descent: step against the gradient with learning rate $\alpha$.
