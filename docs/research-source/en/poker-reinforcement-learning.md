# Poker AI Learning: Counterfactual Values and Policy Training

Poker AI projects often use one model to estimate values and another to approximate action probabilities. A value depends on the game state, player perspective and payoff scale; a policy describes a distribution over legal actions. Matching tensor shapes do not make the two outputs interchangeable.

Deep Hold’em AI groups counterfactual-value work under [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv), training infrastructure under [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela), and supervised policy code under [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy). Inspect configuration and tests to confirm the target, normalization and data flow used by a particular run.

Keep model-fitting metrics separate from game-level evaluation. Record how training and validation states were generated, the checkpoint hash, configuration and random seed. If a strategy learns solver labels, lower imitation loss means a closer fit to those labels; it does not alone establish lower exploitability.

The repository’s [deployment checklist](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md) addresses offline workflow boundaries. Keep model artifacts, training settings and evaluation outputs in a separate experiment record.

Related: [Self-play](poker-self-play.md) · [Recursive solving](rebel-poker-ai.md) · [EV and exploitability](poker-gto-research.md)
