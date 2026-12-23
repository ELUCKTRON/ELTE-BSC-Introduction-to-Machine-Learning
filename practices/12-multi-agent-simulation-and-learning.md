# 12 - Multi-Agent Simulations in NetLogo

> Summary of practice class 12 of Introduction to Machine Learning. Not official material.

The class explores agent-based models in NetLogo. For each model: run it, change the sliders, and explain how a macro pattern (segregation, jams) arises from simple micro rules, with no central cause.

## Exercise 1: Segregation
**Task.** Two groups (orange and blue) live on a wrapping grid. Vary the density and the *%-similar-wanted* level and observe how segregated the final layout becomes and how long it takes to settle.

**Method.**

1. Each agent counts its occupied neighbouring cells (8-neighbourhood): $s$ of its own colour, $o$ of the other.
2. It is happy if $s \ge \frac{\text{wanted}}{100}(s + o)$.
3. Every unhappy agent jumps to a random nearby empty cell (random direction, random distance, retry until the cell is free).
4. Repeat until everyone is happy. Track the *percent similar* (average share of same-colour neighbours) and *percent unhappy*.

> **Example.** 30% wanted. An agent with 2 same-colour and 5 other neighbours needs $s \ge 0.3 \cdot 7 = 2.1$, so it is unhappy and moves. With 3 same-colour and 5 others it needs $2.4$, and $3 \ge 2.4$ makes it happy.

**What to observe.** At the start percent similar is about 50% (random mixing). Even with a modest wanted level such as 30%, the final percent similar ends far higher, around 70%: moves tip the balance of the neighbourhoods left behind and of those entered, so clusters snowball. Very high wanted levels may never settle, because almost nobody can be happy.

## Exercise 2: Traffic Basic
**Task.** Cars drive on a one-lane circular road. Vary the number of cars, acceleration and deceleration, and explain how jams form without any accident or bottleneck.

**Method (per car, per tick).**

1. If there is a car on the cell directly ahead, set speed = (that car's speed) $-$ deceleration.
2. Otherwise speed = speed + acceleration.
3. Clamp the speed to $[0, \text{speed limit}]$ and move forward by it.

> **Example.** Acceleration 0.005, deceleration 0.03, speed limit 1. A car at 0.8 behind a car at 0.6 drops to $0.6 - 0.03 = 0.57$, slower than the car it follows. A free car at 0.8 speeds up to 0.805.

**What to observe.** Jams start from small random clusters of slow cars and the jam moves *backwards* while every car moves forward: a wave whose behaviour differs from that of the individual cars. Braking much harder than accelerating (the usual setting) makes jams more likely; with deceleration 0 cars just copy the speed ahead.

## Exercise 3: Traffic 2 Lanes
**Task.** Same idea on two lanes, where drivers may change lanes. Check whether lane changing helps.

**Method.** Each car has its own top speed and a *patience* value.

1. Speed up tentatively; if a car blocks the way ahead in the same lane, match its speed and then brake a little more.
2. Each braking costs one unit of patience.
3. When patience reaches 0, choose the nearest other lane as target and reset patience to the maximum.
4. While not in the target lane, move sideways if nothing blocks the move; otherwise adjust speed (brake or accelerate) until the blocking car clears the gap.

> **Example.** Max patience 3: a car stuck behind a slower car brakes in 3 successive ticks, patience hits 0, so it targets the other lane and starts moving over if the gap is free.

**What to observe.** Lane changes rarely remove jams; impatient drivers mostly move the congestion from one lane to the other, and the lane histogram keeps oscillating.

## Exercise 4: Traffic Grid
**Task.** Cars drive on a city grid with traffic lights. Change the grid size, number of cars, speed limit, cycle length and the phase of individual lights, and find light settings that improve traffic. Compare quality measures: number of stopped cars, average wait time, average speed.

**Method.**

- Each car: stop at a red light; stop if the car ahead goes in the crossing direction; if a car ahead goes the same way, match its speed and slow down; otherwise accelerate up to the speed limit.
- Each light in *auto* mode flips once per cycle, when the global phase counter reaches that light's own phase offset. Lights can also be switched by hand.

> **Example (green wave).** If a car needs about 5 ticks between two consecutive intersections on a road, shift the second light's phase by 5 ticks relative to the first, so a car that passes one on green arrives at the next just as it turns green.

**What to observe.** With all lights in the same phase, cars bunch up and stop at every intersection; offsets along the main flow direction reduce stops, but help one direction at the cost of the crossing one. Different measures (stops, waits, speed) can rank the same setting differently.

## Methods
- **Segregation:** happy if the same-colour share of neighbours $\ge$ wanted %; unhappy agents move; measure percent similar.
- **Traffic Basic:** follow the car ahead at its speed minus deceleration, otherwise accelerate, within limits.
- **Traffic 2 Lanes:** patience drops with each braking; at zero, switch to the nearest lane.
- **Traffic Grid:** lights flip at their own phase each cycle; tune phase offsets and compare stops, waits and speed.
