# 02 - History of AI

> Summary of lecture 02 of Introduction to Machine Learning. Not official material.

## AI and machine learning
Machine learning (ML) grew out of artificial intelligence (AI), but the two are not the same thing.

- AI also contains search, logic, planning and knowledge representation, not only learning.
- Today's AI is dominated by (deep) machine learning.
- ML is used outside AI as well: data science, autonomous systems, statistics-heavy engineering.

## What is AI?
There is no crisp definition, partly because we cannot even define *intelligence* well: humans are our only full example (animal cognition gives some partial ones).

> **Idea (moving target).** Once a problem is solved by a machine, people stop calling it AI. Today's ordinary computing (spell checking, route planning, search) is yesterday's AI, and today's AI is tomorrow's ordinary computing.

> **Note.** AI is not a miracle but a machine: built by people to do a task faster, cheaper or more precisely than people, just as a sewing machine did. Digitalisation plays the role for the 21st century that mechanisation played earlier.

## Narrow AI versus AGI
> **Definition.** *Narrow AI* matches or beats humans at one specific task in one domain. *Artificial general intelligence (AGI)* can learn to match or beat humans at any intellectual task a human (or animal) can do.

Further, more speculative notions:

- **Singularity:** technology improving itself until it runs out of human control.
- **Superintelligence:** intelligence qualitatively beyond ours, possibly not even understandable to us.
- **Conscious machines:** raises questions about cognition and theory of mind.

### Proposed tests for AGI
| Test | The machine must... | Status |
|---|---|---|
| Turing test | fool a human judge in a text conversation | ~30% of judges fooled in 2014 |
| College student | enrol, pass courses and get a degree | LLMs already pass many exams |
| Employment | do an economically valuable job as well as a person | happening in some roles |
| Flat-pack furniture | read instructions and assemble furniture with a robot | open |
| Coffee | enter an unknown home and brew coffee | not yet achieved |

> **Note.** The Turing test does not say what intelligence is; it only says that being recognisable as a machine counts as failing.

## Waves of AI
AI history alternates between hype waves and "AI winters" (periods of lost funding and interest). The field was founded in the mid-1950s; there were two major winters before the current wave.

### First wave: the frontal attack
Optimism that one general method could solve everything.

- *General problem solving*: describe a problem as states and operators, then search for a path to the goal.
- Path planning and heuristics, automated theorem proving (resolution).
- Game playing with minimax and alpha-beta pruning.
- First seeds of machine learning.

> **Example (why brute force fails).** Chess has roughly $10^{120}$ possible games, while the known universe has about $10^{80}$ atoms. No computer can enumerate all games, so pure search must be guided by heuristics.

Other problems of the first wave: the real world is rich and hard to translate into the abstract language of a general solver (toy "block worlds" were artificial), and the solvers were rigid and slow while the world changes fast. Still, many of its results (search algorithms, heuristics) are used daily.

### Second wave: expert systems
> **Definition.** An *expert system* solves problems by reasoning over a body of expert knowledge, stored mostly as if-then rules, instead of hand-written procedural code.

- Two parts: a **knowledge base** (rules and facts; not the same as a database) and an **inference engine** that applies rules.
- Related topics: knowledge representation, logic programming.
- First commercial successes of AI.

### 1990s mini-wave: situated, autonomous agents
- Treat a rich, dynamic environment as the default; the machine is always *situated* in it.
- Agents react to the environment while pursuing their own goals.
- *Multi-agent systems*: with networks and multitasking, an agent is never alone; other humans or agents are always around.

At the turn of the millennium a big missing piece was **common-sense knowledge**. Famous showcase successes from around that time are over 20 years old, so they are not what started the current wave.

## Why the current wave?
1. **Big data:** the internet and smartphones let companies collect data about almost everyone for decades (the name Google comes from *googol*, $10^{100}$). Example: speech recognition was first trained to recognise search keywords, using years of search logs.
2. **GPUs:** cheap massively parallel hardware.
3. **Deep learning:** especially convolutional neural networks for images.

> **Note.** The current wave is the first one financed mostly by private capital. Whether that makes it "too big to fail" or leads to a colder winter than ever is open.

## In one minute
- ML is a part of AI; AI also includes search, logic and planning.
- AI is a moving target: solved problems stop being called AI.
- Narrow AI solves one task; AGI would handle any intellectual task.
- AGI tests: Turing, college student, employment, flat-pack furniture, coffee.
- First wave: general search and heuristics; brute force fails on huge spaces like chess.
- Second wave: rule-based expert systems (knowledge base + inference engine).
- 1990s: situated agents and multi-agent systems.
- Current wave is driven by big data, GPUs and deep learning, and mostly privately funded.
