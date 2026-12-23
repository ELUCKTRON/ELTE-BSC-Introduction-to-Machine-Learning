# 08 - Bio-Inspired Collective Algorithms

> Summary of lecture 08 of Introduction to Machine Learning. Not official material.

## Three sources of inspiration
| Nature | Computing method |
|---|---|
| brain | artificial neural networks |
| evolution | evolutionary algorithms |
| social insects | swarm intelligence |

This lecture is about the third row: many simple agents that together solve a hard problem.

> **Definition.** *Swarm intelligence* (biologically inspired self-organisation): a collective of agents that performs complex tasks in a changing environment without external control or a central coordinator. The group achieves far more than any single member could.

Typical properties:

- distributed and massively parallel, with many cheap, simple, replaceable agents;
- usually stochastic, so two runs give slightly different results;
- "intelligence" means approximate optimisation, often running continuously with no fixed stop;
- adapts to a changing environment;
- **robust**: degrades gracefully when agents (even many) are removed.

## Brood sorting and cemeteries: AntSort
Ant colonies keep eggs, larvae, cocoons and food sorted into separate piles, and some species pile up dead nestmates into "cemeteries". No ant has a plan of the nest, yet the result is a spatial clustering.

> **Definition (spatial clustering problem).** Objects of several types lie scattered on a 2D grid; move them so that objects of the same type end up close together.

### Simple threshold version
Ants wander randomly on the grid, see their 8 neighbouring cells, and carry at most one object.

> **Rule (pick up).** If not carrying and standing on an object that has *few* same-type neighbours (below a threshold), pick it up.

> **Rule (put down).** If carrying and on an empty cell that has *many* neighbours of the carried type (at or above a threshold), drop it there.

Objects are taken from sparse places and dropped in dense places, so piles grow.

### Difficulties
- The configuration never stops changing and there is no clear end, which is also why it is robust.
- The best threshold depends on the object density and the number of types.
- Bad thresholds cause either early freezing (no clustering) or ants that never put anything down.
- A threshold that changes over time can help.

### Classic probabilistic model
Ants keep a short memory of recently visited cells; $f$ is the fraction of objects of the same type among them.

> **Formula.** $P_{pick} = \left(\dfrac{k_1}{k_1 + f}\right)^2$ and $P_{drop} = \left(\dfrac{f}{k_2 + f}\right)^2$, with constants $k_1, k_2$.

> **Example.** With $k_1 = 0.1$: in a sparse area ($f = 0.05$) $P_{pick} = (0.1/0.15)^2 \approx 0.44$, but inside a pile ($f = 0.9$) $P_{pick} = (0.1/1.0)^2 = 0.01$. Isolated objects get moved; objects in piles stay.

Variants differ in: one object per cell or piles, number of types, what the ant perceives (neighbourhood or memory), and the decision rule (thresholds or density-dependent probabilities). Tuning means choosing constants and memory length.

Applications: distributed data mining, text retrieval, graph partitioning (mostly before deep learning), and more recently swarm robotics, edge computing and mobile agents.

## Ant foraging
Observed behaviour: ants march in lines, exploit the nearest food source first, and their trail between nest and food becomes nearly straight.

The mechanism is **pheromones**: volatile chemicals that trigger a response in members of the same species.

- Ants lay one pheromone while searching for food ($\alpha$) and another while carrying food home ($\beta$).
- They follow, probabilistically, the gradient of the *other* pheromone: $\beta$ when searching, $\alpha$ when going home.
- Pheromone evaporates, so trails that are not refreshed fade away.

A simpler variant uses only the food pheromone and assumes ants "know" where the nest is; homing is easier but less general.

### The model
- Ants start at the nest on a toroidal grid, avoid obstacles and move by a probabilistic rule.
- A *heading* gives the movement momentum, so walks are not completely jittery; the heading picks which neighbouring cells count as "ahead".
- An ant picks up food where it stands (if empty-handed) and drops it at the nest.
- Each step it deposits one unit of the right pheromone on its cell.
- Each pheromone field (one value per cell) changes by **evaporation** (a fixed fraction disappears), **diffusion** (a fixed fraction is spread evenly to the 8 neighbours) and new deposits.

> **Formula (movement).** Among the candidate cells $i$, choose cell $i$ with probability $P(i) = \tau_i / \sum_j \tau_j$, where $\tau_i$ is the pheromone level there.

> **Example.** Three candidate cells with pheromone 0.5, 0.3 and 0.2: the ant moves to them with probabilities 50%, 30% and 20%.

### Why the shortest path wins
> **Rule.** Take two routes, A twice as long as B. An ant needs twice as long to revisit every cell of A, while deposits per step are constant and evaporation is exponential at every cell. So cells of the shorter route are refreshed more often and hold more pheromone, and more ants choose it: positive feedback.

Random paths also get straightened because ants follow each other with a delay, each one cutting the corner slightly.

### Ant colony optimisation (ACO)
The generalisation to graphs (Dorigo, 1992):

1. Pheromone sits on the **edges** of a graph instead of grid cells.
2. Each ant starts at a random node and picks the next node with probability proportional to edge pheromone.
3. When an ant completes a solution, pheromone on its path is increased in proportion to the solution's quality; pheromone also evaporates.
4. Stop when most ants choose the same solution.

Applications: routing (telecom, vehicles), approximate graph search, scheduling, quadratic assignment, the travelling salesman problem.

## Further examples (not examined)
- **Flocking** (birds, fish): no leader; each agent keeps a minimum distance, matches its neighbours' velocity and stays near the group centre. Useful for drones, robot groups and convoys, where central coordination does not scale.
- **Hive-site selection** by bees: scouts advertise sites with a dance whose length grows with site quality; interest decays with each revisit; when a quorum gathers at one site, bees switch to a signal that ends the "vote" and the swarm moves.

## In one minute
- Swarm intelligence: many simple, cheap agents, no central control, robust and adaptive.
- AntSort: pick up objects from sparse places, drop them in dense places; piles emerge.
- Thresholds are hard to tune; the probabilistic version uses $P_{pick} = (k_1/(k_1+f))^2$, $P_{drop} = (f/(k_2+f))^2$.
- Foraging works through two pheromones, gradient following, evaporation and diffusion.
- Shorter paths are refreshed more often and keep more pheromone, so they win.
- ACO moves the idea to graphs: pheromone on edges, reinforcement by solution quality.
