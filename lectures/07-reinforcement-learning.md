# 07 - Reinforcement Learning

> Summary of lecture 07 of Introduction to Machine Learning. Not official material.

## Where RL fits
- **AI:** any technique that lets computers imitate human intelligence.
- **Machine learning:** the part of AI where systems improve with experience, using statistics.
- **Deep learning:** the part of ML that trains many-layered neural networks on large amounts of data.

| Paradigm | Gets | Goal |
|---|---|---|
| Supervised | labelled examples | generalise to new inputs |
| Unsupervised | inputs only | find hidden structure, extract features |
| Reinforcement | rewards for actions | learn which actions pay off |

> **Note.** A cautionary case: a fake event listing, probably machine-generated, drew real crowds to a parade that did not exist. Generative AI makes convincing fake content cheap.

## What reinforcement learning is
> **Definition.** *Reinforcement learning (RL)*: learning what to do, i.e. how to map situations to actions, so as to maximise a numerical reward, by interacting with an environment.

- Key features: **trial and error** and **delayed reward** (in chess you only learn at the end whether you won, not which move was good).
- It is closest to how humans and animals learn: an infant playing (no teacher) or a dog learning a trick (with treats).
- "RL" names three things: a kind of problem, the class of methods that solve it, and the research field.
- Roots: psychology of animal learning, optimal control, game theory.

> **Rule (exploration vs exploitation).** The agent must *exploit* actions that paid off before to collect reward, but also *explore* untried actions to discover better ones. Doing only one of the two fails.

### The RL landscape
- **Model-based** (knows or learns the environment's rules; dynamic programming, value and policy iteration) vs **model-free**.
- Model-free splits into **value-based** (Q-learning, SARSA, temporal-difference and Monte Carlo methods, DQN) and **policy-based** (policy gradient); **actor-critic** combines both.
- **On-policy** methods learn about the policy they follow (SARSA); **off-policy** methods learn about a different, e.g. greedy, policy (Q-learning).

## Vocabulary
| Term | Meaning |
|---|---|
| Agent | the learner that takes actions |
| Environment | the world the agent acts in |
| State $s$ | the situation the agent observes |
| Action $a$, action space $A$ | a possible move; the set of all moves |
| Reward $r$ | feedback on how good the last action was |
| Model | the rules or physics of the environment |
| Policy $\pi$ | the agent's strategy: which action in which state |
| Trajectory | the sequence of states, actions and rewards in one run |

> **Example (grid world).** A robot on a 12-cell grid with actions up, down, left, right. One cell gives $+1$, another $-1$. The state is the cell number; the policy says which direction to move from each cell.

## Markov decision processes
> **Definition.** A *Markov decision process (MDP)* models step-by-step decisions under uncertainty: states $S$, actions $A$, transition probabilities $T(s, a, s')$ and rewards $R$. Outcomes are partly random and partly chosen by the agent.

> **Property (Markov).** The next state depends only on the current state and action, not on the history. The rules are also *stationary*: they do not change over time.

- **Deterministic** transitions: an action always leads to one particular next state.
- **Stochastic** transitions: an action leads to several possible states with probabilities that sum to 1 (e.g. "up" works 80% of the time, slips left or right 10% each).
- **Solution:** a policy. The *optimal* policy maximises the expected long-term reward.

> **Warning (credit assignment).** With delayed rewards it is hard to tell which earlier action earned the final $+1$ or $-1$; small changes in reward or transition probabilities can change the optimal policy.

## Return and the Q-function
> **Formula (discounted return).** $`R_t = \sum_{i=0}^{\infty} \gamma^i \, r_{t+i}`$, with discount factor $0 \le \gamma < 1$: rewards in the far future count less.

> **Example.** Rewards $0, 0, 1$ from now on with $\gamma = 0.9$: $R_t = 0 + 0.9 \cdot 0 + 0.81 \cdot 1 = 0.81$.

> **Definition.** $Q(s, a) = \mathbb{E}[R_t \mid s_t = s, a_t = a]$: the expected total future reward when taking action $a$ in state $s$.

> **Formula (greedy policy).** $`\pi^*(s) = \arg\max_a Q(s, a)`$.

Two families of deep RL algorithms follow:

- **Value learning:** learn $Q(s, a)$, then act with $a = \arg\max_a Q(s, a)$.
- **Policy learning:** learn $\pi(s)$ directly and sample $a \sim \pi(s)$.

Estimating Q-values is hard even for humans: in Breakout, a move that looks safe may be worth less than a risky one that tunnels the ball behind the bricks.

## Deep Q-networks (DQN)
Use a neural network to approximate $Q$.

- Option 1: input $(s, a)$, output one $Q(s, a)$; needs one forward pass per action.
- Option 2 (used): input $s$, output $Q(s, a_1), \dots, Q(s, a_n)$ in one pass. More efficient.

> **Example.** The network outputs $Q(s, a_1) = 20$, $Q(s, a_2) = 3$, $Q(s, a_3) = 0$, so the agent takes $a_1$, sends it to the environment and receives the next state.

Training pushes $Q(s, a)$ towards the target $r + \gamma \max_{a'} Q(s', a')$. DQN learned to play many Atari games above human level from screen pixels alone.

> **Pitfall (limits of Q-learning).** It only handles small, discrete action spaces (no continuous actions like "how fast"), and the policy is a deterministic argmax, so it cannot learn stochastic policies.

## Policy gradient
Policy gradient methods optimise the policy directly: the network outputs a probability distribution $P(a \mid s)$ over actions, and the agent samples from it.

- **Discrete actions** ("which direction?"): one probability per action, summing to 1.
- **Continuous actions** ("how fast?"): output the mean $\mu$ and variance $\sigma^2$ of a Gaussian, then sample a speed from it.

Training (REINFORCE-style):

1. Initialise the agent.
2. Run the policy until the episode ends.
3. Record all $(s_t, a_t, r_t)$.
4. Lower the probability of actions that led to low reward.
5. Raise the probability of actions that led to high reward.
6. Repeat with the updated policy.

> **Formula.** $`\text{loss} = -\log P(a_t \mid s_t) \, R_t`$, and gradient descent gives $`w \leftarrow w + \eta \, \nabla_w \log P(a_t \mid s_t) \, R_t`$.

> **Note.** Running thousands of episodes until termination is impossible in the real world (think of a self-driving car crashing), so RL agents are trained in realistic **simulators** first.

## In one minute
- RL learns a state-to-action mapping that maximises reward, by trial and error with delayed reward.
- Balance exploration and exploitation.
- MDP: states, actions, transition probabilities, rewards; the Markov property says only the present matters.
- Discounted return $R_t = \sum \gamma^i r_{t+i}$; $Q(s,a)$ is its expectation; act with argmax.
- DQN: a network maps a state to Q-values for all actions; limited to discrete actions.
- Policy gradient: a network outputs action probabilities (or Gaussian parameters); reinforce good actions, weaken bad ones.
- Real-world RL is trained in simulation.
