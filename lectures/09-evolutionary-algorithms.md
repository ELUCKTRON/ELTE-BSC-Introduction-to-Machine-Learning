# 09 - Evolutionary Algorithms

> Summary of lecture 09 of Introduction to Machine Learning. Not official material.

## Motivation
Biological systems show several elements of intelligence: evolution, competition, reproduction, swarming, communication and learning. Evolutionary algorithms borrow the first three.

| Process | Order | Change is... |
|---|---|---|
| Learning | evaluate, then change | the purpose |
| Evolution | change, then evaluate | the result (selection keeps what works) |
| Adaptation | change after evaluation or due to the environment | a response to conditions |

## Where EAs sit among optimisers
- **Deterministic:** calculus-based methods, hill climbing.
- **Stochastic:** random search, simulated annealing, and **evolutionary algorithms**.

> **Definition.** An *evolutionary algorithm (EA)* is a stochastic search method that simulates natural evolution ("survival of the fittest") on a **population** of candidate solutions; over generations the population contains better and better individuals.

EAs are popular for continuous optimisation problems with many local optima, where gradient methods get stuck.

### History
| Branch | Origin | Original focus |
|---|---|---|
| Evolutionary programming | Fogel, 1962 | prediction problems |
| Evolution strategies | Rechenberg 1965, Schwefel 1968 | parameter optimisation |
| Genetic algorithms | Holland, 1975 | robust adaptive systems |
| Genetic programming | Koza, around 1990 | evolving computer programs |

## Terminology
| Term | Biology | In the algorithm |
|---|---|---|
| Gene | unit coding one trait | one variable / position of the encoding |
| Allele | a value of a gene | the value at that position |
| Locus | position of a gene | index in the chromosome |
| Genotype | combination of alleles | the encoded string |
| Phenotype | the actual organism | the decoded solution |
| Individual | a chromosome | one candidate solution |
| Population | all living individuals | the current set of candidates |

## Genetic algorithms (GA)
A population-based, stochastic method inspired by Darwin, using three operators: **selection, crossover, mutation**.

Loop:

1. Create a random initial population.
2. Evaluate each individual's **fitness** (how good a solution it is).
3. Select parents (fitter ones more likely).
4. Recombine parents with crossover, then mutate the children.
5. The children form the next generation; repeat from 2 until a stop condition.

> **Formula (roulette wheel selection).** Individual $i$ is chosen with probability $p_i = f_i / \sum_j f_j$: each one gets a slice of the wheel proportional to its fitness.

> **Rule (one-point crossover).** Pick a random cut point, split both parents there and swap their tails.

> **Rule (mutation).** Flip (change) each gene independently with a small probability $p_m$, the mutation rate.

Other crossovers: *n-point* (several cuts, alternate segments) and *uniform* (each gene comes from a random parent).

> **Example.** Maximise $x^2$ for $`x \in \{0, \dots, 31\}`$ with 5-bit strings. Population: 10110 (22, fitness 484), 00111 (7, 49), 11001 (25, 625), 01010 (10, 100). Total 1258, so selection probabilities are about 0.38, 0.04, 0.50, 0.08. Crossing 11|001 with 10|110 after bit 2 gives 11110 (30, fitness 900) and 10001 (17, 289): a better individual appears.

### Real-coded GA
Genes are real numbers within bounds $[LB_i, UB_i]$.

> **Formula (arithmetic crossover).** Child 1 $= \alpha x + (1-\alpha) y$, child 2 $= \alpha y + (1-\alpha) x$, for parents $x, y$ and $\alpha \in [0, 1]$ (e.g. $\alpha = 0.5$ gives the average).

Mutation replaces a gene with another value inside its bounds (e.g. a random value in $[LB_i, UB_i]$).

> **Pitfall.** Too little mutation lets the population converge early to a local optimum; too much turns the GA into random search.

## Genetic programming (GP)
GP applies the GA idea to the space of computer programs: many problems can be restated as "find a program that solves this".

> **Definition.** In GP each individual is a program represented as an **expression tree**: inner nodes are functions, leaves are terminals.

> **Example.** The C function that returns $(\text{time} > 10 ? 3 : 4) + 1 + 2$ is the tree `(+ 1 2 (IF (> TIME 10) 3 4))`.

Creating random programs: choose a function set (e.g. $`F = \{+, -, \times, \%, \text{IF}\}`$, where % is protected division) and a terminal set (e.g. $`T = \{X, Y, \text{constants}\}`$). Random trees of different sizes and shapes are built from them; each must be syntactically valid and executable.

Operators (each picks parents by fitness):

- **Reproduction:** copy one parent unchanged into the next generation.
- **Subtree mutation:** pick a node, delete the subtree below it, grow a fresh random subtree there.
- **Node mutation:** replace a single node with another of the same arity.
- **Crossover:** pick a random node in each of two parents and swap the subtrees below them.

All operators keep programs valid. The GP loop: generation 0 = random population; evaluate fitness; stop if done; otherwise build the next population with the operators and repeat.

> **Example (crossover).** Swapping the subtree $A \times B$ in "IF $X<10$ THEN 8 ELSE $A \times B$" with the subtree $A + B$ in another tree gives "IF $X<10$ THEN 8 ELSE $A + B$" and a second child containing $A \times B$.

## In one minute
- Evolution = change first, then selection; EAs simulate this on a population of solutions.
- EAs are stochastic, population-based optimisers for hard, multimodal problems.
- Four branches: evolutionary programming, evolution strategies, genetic algorithms, genetic programming.
- GA loop: fitness, roulette wheel selection ($p_i = f_i / \sum f_j$), crossover, mutation.
- Real-coded GAs use arithmetic crossover $\alpha x + (1-\alpha) y$ and bounded mutation.
- GP evolves expression trees with reproduction, subtree/node mutation and subtree crossover.
