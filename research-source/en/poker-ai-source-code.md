# Poker AI Source Code: Reviewing Deep Hold'em AI

Deep Hold'em AI is presented as a research codebase for heads-up no-limit Texas Hold'em. Its public README describes game rules and state trees, CFR subgame solving, recursive solving, counterfactual-value learning, self-play, supervised strategies and C++ Monte Carlo components. This is a narrower scope than a complete poker platform with accounts, cashier, tournaments and production operations.

## Where to start

Read [game/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/game) before following solver code. The README identifies [game/subgame_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/subgame_solving.py) for CFR subgame solving and [game/recursive_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/recursive_solving.py) for recursive search. Learning work is grouped under [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv), with [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) and [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy) supporting training workflows. Native simulation code can be reviewed under [csrc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/csrc).

## Check the delivery boundary

A visible source tree does not establish that every model, data file, external service or build artifact is included. Read the actual scripts and configuration, identify the Python and C++ dependencies, and run the relevant tests in an isolated environment.

The repository’s [License.md](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/License.md) contains license text and a separate commercial-authorization contact section. Confirm which files, assets, models and services are covered before redistributing or using them commercially.

Related: [CFR algorithm](poker-cfr-algorithm.md) · [HUNL engine](texas-holdem-source-code.md) · [Build checklist](poker-ai-build-guide.md)
