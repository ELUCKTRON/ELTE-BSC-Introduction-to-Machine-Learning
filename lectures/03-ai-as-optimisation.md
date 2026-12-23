# 03 - AI as Optimisation

> Summary of lecture 03 of Introduction to Machine Learning. Not official material.

## The core view
Most of today's AI can be written as an optimisation problem: pick the parameters that make a score as good as possible.

> **Formula.** $y = f(x; w)$, where $x$ is an input instance (an image, a sentence, ...), $w$ are the learned parameters, and learning means $`w^* = \arg\min_w L(w)`$ for a loss $L$.

Different kinds of "intelligent behaviour" are just different things to optimise.

## Problem solving = path finding
Puzzles (like the 15-puzzle with the fewest moves) and navigation (shortest or fastest route) are searches for the cheapest path in a graph.

| Algorithm | Idea | Finds shortest path? |
|---|---|---|
| DFS | go deep first | no |
| Backtracking | DFS that abandons partial solutions that are already bad | no |
| BFS | expand level by level | yes, if all edges cost the same |
| Dijkstra | always expand the cheapest known node | yes, non-negative weights |
| $`\text{A}^*`$ | Dijkstra plus a guess of the remaining distance | yes, if the guess never overestimates |

> **Formula (A-star search).** Expand the node with the smallest $f(n) = g(n) + h(n)$: $g$ is the cost so far, $h$ the estimated cost to the goal.

> **Example.** On a grid map, $h$ = straight-line distance to the target. $`\text{A}^*`$ then explores mostly towards the target instead of in all directions like Dijkstra.

## Games: minimax and alpha-beta
> **Rule (minimax).** Choose the move with the best *guaranteed* outcome, assuming the opponent always answers with the move that is worst for you: maximise the minimum gain (equivalently, minimise the maximum loss).

Alpha-beta pruning gives the same answer as minimax but skips branches that cannot change it.

- $\alpha$: best score the maximising player is already sure of (starts at $-\infty$).
- $\beta$: best score the minimising player is already sure of (starts at $+\infty$).

> **Rule (pruning).** As soon as $\alpha \ge \beta$ at a node, the rest of its children can be skipped.

> **Example.** MAX has two moves. Under the first, MIN can reach 3 or 5, so its value is 3 and $\alpha = 3$. Under the second, the first leaf is 2: MIN will get at most 2 < 3, so the remaining leaves there need not be looked at.

## Planning = combinatorial optimisation
Deciding the order of actions to get the largest total benefit. Example: scheduling factory orders with different products, batch sizes and tooling so that time lost on switching tools is minimal.

> **Definition.** *Combinatorial optimisation*: find the best object in a finite (discrete) set of feasible solutions, where every solution has a value.

## Recognition and learning
Recognising images, speech or text: minimise the error rate (or a loss), i.e. maximise accuracy. Learning is the loop *aim, check the result, adjust, repeat*.

> **Note.** The outcome of learning is a function: from training data $D$ we get weights $w$, and the problem is then solved by evaluating $f(x; w)$ on new inputs.

The three ML families (covered later):

- **Supervised:** training data with labels.
- **Unsupervised:** raw data without labels.
- **Reinforcement:** no dataset, but observable outcomes (rewards) of actions.

Learning is slow and data-hungry, for machines and humans alike: many examples, many games played, years of schooling.

## Generating something new
### GANs
A *generative adversarial network* is a duel between two networks, like a forger and the police:

- **Generator $G$:** turns random noise $z$ into fake samples.
- **Discriminator $D$:** outputs the probability that a sample is real.

> **Formula (GAN losses).** $L_D = -[\log D(x_{real}) + \log(1 - D(G(z)))]$ and $L_G = -\log D(G(z))$. Both networks are updated in turn.

Training loop per epoch: train $D$ on a batch of real and fake samples, then train $G$ so that $D$ labels its fakes as real.

> **Warning (GAN training is hard).** One network can overpower the other; the generator may produce only a few kinds of output (mode collapse); training may never converge (it is a zero-sum game); gradients may vanish; results depend strongly on hyperparameters; there is no agreed quality metric; and it is computationally expensive.

### Autoencoders
An encoder squeezes the input $x$ into a small *latent* code $z$; a decoder rebuilds $\hat{x}$ from $z$. The input itself is the target, so no labels are needed. To generate new data, decode a random $z$.

> **Example.** Train on images of circles with a 1-dimensional latent space. Reconstructions look roughly like circles, but $z$ does not cleanly encode the radius; variational (VAE) and convolutional variational autoencoders work better.

> **Tip.** A large reconstruction error signals that an input comes from a different distribution, which makes autoencoders useful for anomaly detection.

## Why optimisation is hard
The loss landscape over $w$ is difficult because of:

- **Dimensionality:** millions of parameters.
- **Non-monotonicity:** many local optima instead of one smooth valley.
- **Ruggedness:** the surface is jagged, so local slopes mislead.

There is no general method that works for all such problems, so AI borrows ideas from nature: the brain (neural networks), evolution (evolutionary algorithms) and social insects (swarm intelligence).

## In one minute
- AI as optimisation: learn $w$ in $f(x; w)$ by minimising a loss.
- Problem solving is path search: BFS, Dijkstra, $`\text{A}^*`$ with $f = g + h$.
- Games use minimax; alpha-beta prunes when $\alpha \ge \beta$.
- Planning is combinatorial optimisation over a discrete set.
- The result of learning is a function; supervised, unsupervised and reinforcement learning differ in feedback.
- GANs: generator vs discriminator; hard to train (mode collapse, instability).
- Autoencoders generate from a latent space and detect anomalies.
- High dimension, local optima and ruggedness make optimisation hard; nature-inspired methods help.
