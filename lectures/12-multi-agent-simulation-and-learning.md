# 12 - Multi-Agent Simulation and Learning

> Summary of lecture 12 of Introduction to Machine Learning. Not official material.

## Who is intelligent?
A foraging ant colony finds the shortest path to food cheaply and robustly. Is it intelligent? No single ant is, yet the colony solves the problem.

> **Idea.** Intelligence is in the eye of the observer, and there are different *levels* of observation: the individual (micro) level and the system (macro) level can look very different.

## Micro and macro behaviour
Systems can be built in two ways:

- **Top-down:** design the whole, then break it into parts.
- **Bottom-up:** design the parts and let the whole emerge.

Bottom-up becomes hard when the parts are autonomous: they make their own decisions, may be rational or intelligent, may come from different (unknown) makers and may have different goals. If we also judge the system by its overall performance, we are dealing with **collective intelligence**.

> **Example (unintended consequences).** Every driver wants to get through quickly, yet sensible individual behaviour such as braking a little harder than the car ahead creates traffic jams that nobody intended.

## Two related topics
| | Agent-based simulation | Multi-agent (reinforcement) learning |
|---|---|---|
| Direction | analysis | construction |
| Question | which micro rules generate an observed macro pattern? | how can agents learn to cooperate or swarm? |
| Use | a tool of explanation | building collective systems |

## Agent-based simulation
Many opinions exist on why a social phenomenon happens (economic reasons, attitudes, ...), but most are untested. A simplified model makes them testable: implement candidate micro rules and check whether they reproduce the macro pattern.

### Schelling's segregation model (1978)
Residential choice on a stylised 2D grid with two groups of agents and some empty cells.

> **Definition.** Each agent has a *tolerance* $T$ (in %). Let $N$ be the percentage of its neighbours that belong to the other group. The agent is *happy* if $N \le T$.

> **Rule (movement).** An unhappy agent moves to an empty location. Variants: a random empty cell, a random empty cell where it would be happy, or the closest empty cell; the neighbourhood definition can vary too.

> **Example.** An agent has 8 neighbours, 3 of the other group, so $`N = 37.5\%`$. With $`T = 30\%`$ it is unhappy and moves; with $`T = 40\%`$ it stays.

> **Rule (key result).** Even fairly tolerant agents (accepting a majority of the other group around them) produce strongly segregated neighbourhoods. Mild individual preferences can create a strong collective pattern that no individual asked for.

**NetLogo** is a free agent-based modelling environment with a large model library (e.g. biology models of herding and virus spread) for experimenting with such micro rules.

## Multi-agent reinforcement learning (MARL)
Goal: train teams of mobile robots to solve a task together, "learning to swarm". In the spirit of swarm robotics:

- no control hierarchy;
- no explicit, direct communication;
- no complex negotiation protocols;
- no dependence on team size, so the team degrades gracefully when members drop out.

Technical background (not examined in detail): neural policies (MLP or LSTM), trained with proximal policy optimisation (PPO), Q-learning or actor-critic methods; collisions give negative reward.

> **Pitfall.** Standard networks need a fixed-size observation, but the number of visible agents varies. Fixes: mask observations by distance, or pool over the $k$ nearest neighbours only.

### Examples
- **Tag game with multi-agent actor-critic:** instead of each agent learning alone, every agent has its own decentralised actor (policy), while a centralised critic sees everyone during training. The shared information makes learning work better in multi-agent settings.
- **Move the team to a target area:** agents see only their $N$ closest teammates and the goal if it is in range, cannot communicate, live on a grid, and the episode ends when over 80% reach the target (MLP + PPO). Learned behaviour: agents spread out as far as they can while staying in sight of each other; once the goal is found they oscillate to pass the information on. Two distinct strategies appear: *fast exploration* (spread wide, communicate later) and *fast communication* (stay together and explore as a group).
- **Traffic signal control:** instead of independent intersections or one central controller, each intersection is an agent that communicates only with its nearest neighbours; agents are grouped by their number of neighbours. Measured by number of stops as traffic grows.
- **Multi-target navigation (backup):** curriculum learning (first learn to walk, then to move collectively); penalties for staying at the border, being far from target and collisions; a logarithmic distance reward keeps the focus local; observing only the $k$ nearest objects lets one trained model work for any number of agents and targets.

## Additional material: collective decisions
Bee swarms choose a new hive site collectively: scouts advertise sites with a waggle dance whose length grows with site quality; idle bees who see a dance may go and inspect, then dance too; interest decays with repeated visits; when a quorum is seen at one site, bees return and start "piping", which spreads and ends the vote, and the swarm moves.

## In one minute
- Collective intelligence lives at the macro level, even when individuals are simple.
- Micro rules can have unintended macro consequences (traffic jams, segregation).
- Agent-based simulation: test micro rules that might explain an observed macro pattern.
- Schelling: agents move when too many neighbours differ; mild preferences give strong segregation.
- MARL: teams learn to cooperate without hierarchy, direct communication or fixed team size.
- Varying team size is handled by distance masking or $k$-nearest-neighbour pooling.
- Centralised critic + decentralised actors improves multi-agent learning.
