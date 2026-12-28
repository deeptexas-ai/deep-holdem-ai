# Texas Hold’em AI Research: How to Read Deep Hold’em AI

Deep Hold’em AI is a research codebase for heads-up no-limit Texas Hold’em. The public project description covers game states, CFR subgame solving, recursive solving, counterfactual-value learning, self-play, supervised strategies and native Monte Carlo components. These are research modules; the repository name alone does not establish a complete player-facing poker service.

Begin with the [game module](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/game), then follow [CFR subgame solving](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/subgame_solving.py) and [recursive solving](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/recursive_solving.py). The learning workflow is distributed across [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv), [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) and [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy).

When reading a result, record the game variant, stack depth, action abstraction, opponent, sample count and metric. A win percentage alone may obscure pot-size variance. The repository includes [benchmark tools](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/benchmark) and [tests](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/tests); trace the actual evaluation path and keep raw logs. Treat project-reported figures as results to verify under a documented setup.

Related: [CFR algorithm](poker-cfr-algorithm.md) · [HUNL model](texas-holdem-source-code.md) · [EV and exploitability](poker-gto-research.md)
