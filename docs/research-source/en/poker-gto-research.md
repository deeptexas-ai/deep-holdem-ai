# Poker AI Evaluation: EV, Best Response and Exploitability

A poker strategy result needs a defined game and a defined measurement. Expected value, best-response value and exploitability answer different questions. They are not interchangeable with a training loss or with a raw win percentage.

## Define the experiment first

For each comparison, record the HUNL rules, stack depth, action abstraction, opponent policy, sample procedure and payoff units. If you change the legal raise sizes or truncate a search tree, you have changed the problem being evaluated. Keep the configuration and source commit with the result.

The public project README lists EV, best-response and exploitability utilities as research metrics. Check the relevant implementation and tests before interpreting a number. Confirm whether exploitability is summed or averaged across players, how it is normalized, and which policy is held fixed.

## Separate estimates from conclusions

A lower loss can mean that a network fits its training target better; it does not by itself show that a policy is closer to equilibrium. Likewise, a higher win rate against one bot does not establish low exploitability. Use the same opponents and evaluation protocol across checkpoints, and report uncertainty where sampling is involved.

This article describes evaluation concepts, not a reproduced performance result for the repository. Keep logs, model hashes, seeds and limitations alongside any published figure.

Related: [CFR strategy](poker-cfr-algorithm.md) · [Monte Carlo estimates](poker-monte-carlo.md) · [Self-play records](poker-self-play.md)
