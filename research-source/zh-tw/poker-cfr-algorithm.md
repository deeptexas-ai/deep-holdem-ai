# CFR 撲克演算法：遺憾、資訊集與平均策略

反事實遺憾最小化（CFR）用於研究不完全資訊遊戲策略。撲克玩家依據對手看不到的底牌行動，因此決策以資訊集整理，而非假設雙方底牌都已知。

在一個資訊集上，CFR 比較動作的反事實價值與目前策略的價值，差值會形成遺憾。不同 regret-matching 變體依累積遺憾產生後續策略；平均策略則追蹤多輪迭代的策略權重。閱讀求解器輸出時，應分清這些數值。

Deep Hold’em AI 將 [game/subgame_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/subgame_solving.py) 列為 CFR 子博弈求解入口。實際遊戲模型還取決於樹建構、設定和動作抽象。迭代預算、剪枝、函數逼近與搜尋截斷都可能改變結果；經典遺憾保證不會自動驗證整條工程流程。

理論背景可參考 Zinkevich 等人的論文〈Regret Minimization in Games with Incomplete Information〉（NeurIPS 2007）。請對照 [tests/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/tests) 檢查實作，並明確定義評估指標。訓練損失較低本身不能證明可利用度下降。

延伸閱讀：[HUNL 遊戲模型](texas-holdem-source-code.md) · [EV 與可利用度](poker-gto-research.md) · [學習模組](poker-reinforcement-learning.md)
