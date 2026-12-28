# 德州 AI 研究：Deep Hold’em AI 原始碼閱讀順序

Deep Hold’em AI 是面向單挑無限注德州撲克的研究程式。專案公開介紹涵蓋遊戲狀態、CFR 子博弈求解、遞迴求解、反事實價值學習、自我對弈、監督策略與原生蒙地卡羅元件。這些是研究模組；不能只憑專案名稱就推定它是完整的玩家營運平台。

建議先讀 [game/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/game)，再追蹤 [CFR 子博弈求解](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/subgame_solving.py) 和[遞迴求解](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/recursive_solving.py)。學習流程分布在 [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv)、[rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) 與 [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy)。

閱讀結果時，請記錄遊戲變體、籌碼深度、動作抽象、對手、樣本量和指標。單看勝率可能忽略底池大小造成的波動。倉庫提供 [benchmark 工具](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/benchmark) 和 [tests](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/tests)；應追蹤實際評估流程並保存原始日誌。專案報告數字應在條件明確的設定下再核對。

延伸閱讀：[CFR 演算法](poker-cfr-algorithm.md) · [HUNL 模型](texas-holdem-source-code.md) · [EV 與可利用度](poker-gto-research.md)
