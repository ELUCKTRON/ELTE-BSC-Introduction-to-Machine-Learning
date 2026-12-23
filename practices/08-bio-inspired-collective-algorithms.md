# 08 - Bio-Inspired Collective Algorithms in NetLogo

> Summary of practice class 08 of Introduction to Machine Learning. Not official material.

The class works with two NetLogo models. In each one you run the model, change the sliders and explain the emerging collective behaviour from the agents' simple local rules.

## Exercise 1: Flocking
**Task.** Simulate a flock of birds with no leader and study how the parameters shape the flock: population, vision radius, minimum separation, and the maximum turning angle allowed for each rule (align, cohere, separate). Find settings for tight or loose flocks, few or many flocks, frequent or rare splitting.

**Method: three steering rules with a priority.** Every bird moves forward at constant speed each tick and only changes its heading:

1. **Find flockmates:** all other birds within the vision radius. If there are none, keep flying straight.
2. **Nearest neighbour:** if it is closer than the minimum separation, **separate**: turn away from its heading, by at most the max separate turn. Separation overrides the other two rules.
3. Otherwise **align** (turn towards the average heading of the flockmates, limited by the max align turn) and **cohere** (turn towards the average direction pointing at the flockmates, limited by the max cohere turn).

> **Rule (turn limit).** Compute the angle difference to the desired heading; if it is larger than the max turn, turn only by the max turn in that direction, otherwise turn by the full difference.

> **Pitfall (averaging angles).** Headings cannot be averaged as plain numbers: the mean of 10° and 350° is 0°, not 180°. Add up the unit vectors $(\sin h, \cos h)$ of all headings and take the angle of the sum with atan.

> **Example.** A bird with heading 90° sees two flockmates at 80° and 120°. Vector sum: $(\sin 80° + \sin 120°, \cos 80° + \cos 120°) \approx (1.85, -0.33)$, whose angle is about 100°. The desired turn is +10°; with a max align turn of 5° the bird turns only 5°, to 95°.

**What to observe.**

- Flocks form without any leader, and the rules are deterministic (randomness only in the start positions).
- After a while most birds share roughly the same heading, because alignment keeps pulling headings together.
- Flocks are not permanent: birds break away when separation pushes them out of others' vision.
- Setting a turn angle to 0 switches that rule off; try each rule alone to see what it contributes.

## Exercise 2: Naive AntSort
**Task.** Ants wander on a grid covered with coloured "objects" (patches) and should sort them into same-colour clusters. Compare two decision behaviours, *Threshold* and *Stochastic*, while varying the number of ants, the number of objects (density), the number of colours and the threshold.

**Method.** Each tick every ant turns by a small random angle, steps forward, then looks at its cell and its 8 neighbours:

- *Pick up:* if the ant is empty-handed and stands on an object, count the neighbours with the same colour as that object.
- *Put down:* if the ant carries an object and stands on an empty cell, count the neighbours with the colour it is carrying.

| Behaviour | Pick up when | Put down when |
|---|---|---|
| Threshold | same-colour count < threshold | same-colour count $\ge$ threshold |
| Stochastic | with probability $(8 - n)/8$ | with probability $n/8$ |

Here $n$ is the number of same-colour neighbours (0 to 8). In both versions objects leave sparse areas and land in dense ones, so clusters grow.

> **Example.** Threshold 3. An empty-handed ant on a blue object with 1 blue neighbour picks it up ($1 < 3$). Later, carrying it, it reaches an empty cell with 4 blue neighbours and drops it ($4 \ge 3$). In the stochastic version the same ant would pick up with probability $7/8$ and drop with probability $4/8$.

**What to explore and possible extensions.**

- With low density and a fixed threshold, an object may never have enough same-colour neighbours, so ants carry forever or sorting freezes. The stochastic rule always leaves some chance, so even sparse single-colour situations get sorted.
- The best threshold depends on density and the number of colours; try instead a majority rule ("drop if most non-empty neighbours have my colour").
- Increase the threshold over time so the configuration gradually freezes into a sorted state.

## Methods
- **Flocking:** constant speed; separation has priority over alignment + cohesion; turns are capped; average headings as vectors.
- **Threshold AntSort:** pick up below the threshold, put down at or above it, counting same-colour neighbours.
- **Stochastic AntSort:** pick up with probability $(8-n)/8$, put down with probability $n/8$.
