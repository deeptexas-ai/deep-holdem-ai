# Deep Hold'em AI Architecture: Game, Solving and Learning

The repository separates several concerns that are easy to blur together when reading a poker AI project. The game model defines legal states and terminal rewards; the solver updates strategies over that model; learning components estimate values or policies; simulation utilities support calculation and evaluation.

## Follow the module boundaries

The README points to [game/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/game) for HUNL states and CFR/recursive solving, [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv) for counterfactual values, [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) for training infrastructure and [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy) for supervised policy learning. The project also identifies [robot/rebel/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/rebel), [robot/gto_mc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/gto_mc) and [csrc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/csrc) as research and native-computation areas.

## Trace interfaces, not just folders

When changing card encoding, player order or payoff scale, check every consumer of that representation. Python and C++ boundaries add their own concerns: data types, binding compatibility, build flags and loaded-library paths. Configuration files and scripts should be reviewed alongside the module they launch.

The presence of a training or deployment script is not proof that the entire stack has been validated on a new machine. Start with tests and a small offline run, then record the environment and exact commit.

Related: [CFR implementation](poker-cfr-algorithm.md) · [Training and value networks](poker-reinforcement-learning.md) · [Local build checklist](poker-ai-build-guide.md)
