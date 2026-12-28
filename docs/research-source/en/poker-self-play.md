# Poker AI Self-Play: Data, Replay and Experiment Tracking

Self-play generates experience inside a controlled simulation. To keep the training run interpretable, track the rules, data-generation policy, model version and replay configuration. A process can finish without errors and still produce mislabeled or incompatible samples.

Relevant modules are listed under [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv), [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) and [robot/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot). Check the entry point and configuration for each run. Save the commit, sample-generation settings, model hashes, seeds, replay policy and validation split.

Highly similar states can leak across a random training and validation split. Where useful, split by generation batch or experiment version and explain the choice. Freeze the evaluated policy before the final offline comparison and keep opponents and seat rotation fixed.

The [deployment checklist](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md) covers safe offline workflow boundaries; it does not replace experiment tracking.

Related: [Value and policy models](poker-reinforcement-learning.md) · [Evaluation concepts](poker-gto-research.md)
