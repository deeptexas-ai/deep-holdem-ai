# Poker Monte Carlo: Equity, Card Constraints and Sampling Error

Monte Carlo methods estimate probabilities or expected values by sampling legal outcomes. In poker, known private and public cards must be removed from the deck, and the assumptions used for unknown hands must be stated.

A common showdown-equity convention assigns 1 to a win, 0.5 to a tie and 0 to a loss, then averages over samples. This estimates pot share under the selected range model. It does not include future betting decisions and is not, by itself, a strategy or equilibrium result.

Deep Hold’em AI lists a C++ Monte Carlo component under [csrc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/csrc) and related tools under [robot/gto_mc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/gto_mc). Before comparing C++ and Python paths, check card IDs, tie handling, payoff units, seed behavior and sample count. Validate a small enumerable case before timing a larger run.

More samples reduce random uncertainty under the same assumptions, but cannot correct a biased range or inconsistent game model. Runtime reports should include compiler, hardware, thread count, input size and build flags.

Related: [HUNL rules](texas-holdem-source-code.md) · [EV and exploitability](poker-gto-research.md)
