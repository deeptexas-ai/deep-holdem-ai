# CFR Poker Algorithm: Regret, Information Sets and Average Strategy

Counterfactual Regret Minimization (CFR) studies strategy in imperfect-information games. In poker, each player acts with private cards the opponent cannot see, so decisions are organized around information sets rather than a fully known pair of hands.

At an information set, CFR compares an action’s counterfactual value with the value of the current policy. The difference contributes to regret. Regret-matching variants use accumulated regret to form later policies; the average strategy tracks policy weight across iterations. These quantities should not be confused when reviewing solver output.

Deep Hold’em AI points to [game/subgame_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/subgame_solving.py) for CFR subgame solving. The actual game also depends on tree construction, configuration and action abstraction. Iteration budget, pruning, function approximation and search truncation can change practical results; classical regret guarantees do not automatically certify the full pipeline.

For theory, see Zinkevich et al., “Regret Minimization in Games with Incomplete Information” (NeurIPS 2007). Compare implementation behavior with [tests/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/tests), and define the evaluation metric explicitly. Lower training loss alone does not prove lower exploitability.

Related: [HUNL game model](texas-holdem-source-code.md) · [EV and exploitability](poker-gto-research.md) · [Learning modules](poker-reinforcement-learning.md)
