# Recursive Poker Solving: Public State, Beliefs and Value Estimates

Public cards and betting history do not reveal private hands, but the history still shapes which hands are plausible. Recursive solving studies a local subgame while carrying beliefs about hidden information forward as the public state changes.

The project’s README describes ReBeL-style recursive solving and points readers to [game/recursive_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/recursive_solving.py), [robot/rebel/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/rebel) and [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv). Trace how the public state becomes a subgame root, how private-hand beliefs are represented, and what a value model receives at a leaf.

A network estimate at a truncated search frontier is an approximation, not an exact terminal payoff. Record search depth, checkpoint, abstraction and evaluation conditions. The project description identifies a research direction; it does not by itself prove a full reproduction of a paper or integration with a third-party platform.

For background, see Brown et al., “Combining Deep Reinforcement Learning and Search for Imperfect-Information Games” (NeurIPS 2020). Review the repository’s [deployment checklist](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md) for safe offline-demo boundaries, and keep experiment metadata separately.

Related: [CFR](poker-cfr-algorithm.md) · [Counterfactual value learning](poker-reinforcement-learning.md)
