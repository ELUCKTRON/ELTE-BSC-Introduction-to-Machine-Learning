# 10 - Swarm Intelligence

> Summary of lecture 10 of Introduction to Machine Learning. Not official material.

## Idea
Swarming and communication are, next to evolution and learning, elements of intelligence in nature.

> **Definition.** *Swarm intelligence*: a group of agents that, without external control or a central coordinator, performs complex tasks in a changing environment and achieves a collective result no single member could. It is a natural model for distributed problem solving.

Examples in nature: bird flocks, fish schools, ant colonies, bee swarms. This lecture covers three optimisation algorithms built on the idea.

## Particle swarm optimisation (PSO)
Introduced by Kennedy and Eberhart (1995). A swarm of **particles** flies through the search space; each particle is a candidate solution (a point) and adjusts its flight using its own experience and the swarm's experience.

> **Definition.** $p_i$ (*pbest*): the best position particle $i$ has found so far. $g$ (*gbest*): the best position found by the whole swarm.

Each particle accelerates towards pbest and gbest with randomly weighted pulls. Its next move depends on its current position, current velocity, distance to pbest and distance to gbest.

> **Formula (velocity).** $`v_i \leftarrow w\,v_i + c_1 r_1 (p_i - x_i) + c_2 r_2 (g - x_i)`$, with random $r_1, r_2 \in [0, 1]$, acceleration constants $c_1, c_2$ and inertia weight $w$ ($w = 1$ in the original form).

> **Formula (position).** $x_i \leftarrow x_i + v_i$.

The three terms are *inertia* (keep going), the *cognitive* pull (back to my own best) and the *social* pull (towards the swarm's best).

Algorithm:

1. Initialise every particle with a random position and velocity.
2. Evaluate the fitness of each particle; update its pbest if the new value is better.
3. Set gbest to the best pbest of all particles.
4. Update every velocity, then every position.
5. Repeat 2-4 until the iteration limit or the error target is reached.

> **Example (one update).** $x = 2$, $v = 0.5$, $p = 3$, $g = 5$, $w = 0.7$, $c_1 = c_2 = 2$, $r_1 = 0.5$, $r_2 = 0.25$. Then $v = 0.35 + 2 \cdot 0.5 \cdot 1 + 2 \cdot 0.25 \cdot 3 = 2.85$ and $x = 4.85$, past gbest; inertia will carry it a bit further and then pull it back.

In the lecture demo on a rugged 2D test function with many local optima, the particles start spread out, gather around promising regions within a few dozen generations, and after a few hundred generations gbest matches the known optimum to four decimals.

## Simplified swarm optimisation (SSO)
SSO drops velocities. Each variable $j$ of a new solution is copied from one of four sources, chosen by a uniform random number $\rho \in [0, 1]$ and thresholds $C_w < C_p < C_g$:

> **Rule (SSO update).** $x_{ij} \leftarrow x_{ij}$ if $\rho < C_w$; $p_{ij}$ (pbest) if $C_w \le \rho < C_p$; $g_j$ (gbest) if $C_p \le \rho < C_g$; a random value in $[LB_j, UB_j]$ if $\rho \ge C_g$.

The thresholds set the probabilities of keeping the current value, copying pbest, copying gbest, or exploring randomly.

> **Example.** With $C_w = 0.2$, $C_p = 0.5$, $C_g = 0.9$ and $\rho = 0.63$, variable $j$ takes the gbest value $g_j$.

## Firefly algorithm
Proposed by Yang. Fireflies produce "cold" light chemically and flash to attract mates or prey and to warn predators; light fades with distance.

Assumptions:

- all fireflies are unisex, so any one can attract any other;
- attractiveness grows with brightness and falls with distance;
- brightness is given by the objective function (better solution = brighter).

Each firefly moves towards every brighter one.

> **Formula (light).** In a vacuum light falls as $I(d) = I_0 / d^2$; with an absorption coefficient $\gamma$ the model uses $I(d) = I_0 e^{-\gamma d^2}$.

> **Formula (attractiveness).** $\beta(d) = \beta_0 e^{-\gamma d^2}$, where $d = \lVert x_i - x_j \rVert$ is the Euclidean distance.

> **Formula (movement).** $x_i \leftarrow x_i + \beta_0 e^{-\gamma d_{ij}^2} (x_j - x_i) + \alpha \left(\text{rand} - \tfrac{1}{2}\right)$: a step towards the brighter firefly $j$ plus a random step whose maximum size is set by $\alpha$.

Special cases of $\gamma$:

- $\gamma = 0$: perfectly clear air, attractiveness is $\beta_0$ at every distance, everyone sees everyone; too much exploitation.
- $\gamma \to \infty$: thick fog, attractiveness is about 0, fireflies cannot see each other and do a random walk; too much exploration.

Pseudo-code: initialise fireflies randomly; repeat for every pair $(i, j)$: if $j$ is brighter than $i$, move $i$ towards $j$, then re-evaluate brightness; rank the fireflies and keep the best; stop after the iteration limit.

> **Note.** Because attraction weakens with distance, the swarm can split into subgroups around several optima, which helps on multimodal functions.

Applications: image compression and processing, feature selection, fault detection, antenna and structural design, scheduling, clustering, dynamic problems, image registration.

### Comparison
On benchmark functions (four-peak, parabolic, Rastrigin, Styblinski and others such as Ackley, Griewank, Schwefel, Rosenbrock), the reported success rates were highest for the firefly algorithm, then PSO, then the genetic algorithm; the gap is largest on highly multimodal functions such as Rastrigin.

## In one minute
- Swarm intelligence: decentralised agents solving problems together.
- PSO: particles pulled by inertia, their own best (pbest) and the swarm best (gbest).
- PSO update: $v \leftarrow w v + c_1 r_1 (p - x) + c_2 r_2 (g - x)$, then $x \leftarrow x + v$.
- SSO: each variable is copied from current, pbest, gbest or random, by thresholds on one random number.
- Firefly: dimmer fireflies move to brighter ones; attraction $\beta_0 e^{-\gamma d^2}$ plus a random step.
- $\gamma$ trades exploitation ($\gamma = 0$) against random exploration ($\gamma \to \infty$).
- In the shown benchmarks, firefly beat PSO, which beat GA.
