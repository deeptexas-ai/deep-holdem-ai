# 遞迴撲克求解：公共狀態、信念與價值估計

公共牌和下注歷史無法揭露底牌，但行動歷史仍會影響哪些手牌較可能出現。遞迴求解在局部子博弈中搜尋，並隨公共狀態變化延續對隱藏資訊的信念。

專案 README 說明 ReBeL 風格遞迴求解，並指向 [game/recursive_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/recursive_solving.py)、[robot/rebel/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/rebel) 和 [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv)。建議追蹤公共狀態如何形成子博弈根節點、私有手牌信念如何表示，以及葉節點價值模型接收哪些資料。

搜尋邊界上的網路估值是近似值，不是精確終局收益。請記錄搜尋深度、檢查點、動作抽象和評估條件。專案描述指出研究方向，不能單獨證明完整重現某篇論文或整合第三方平台。

理論背景可參考 Brown 等人的論文〈Combining Deep Reinforcement Learning and Search for Imperfect-Information Games〉（NeurIPS 2020）。離線展示界線可查看倉庫的[部署檢查表](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md)；實驗資料請另外保存。

延伸閱讀：[CFR](poker-cfr-algorithm.md) · [反事實價值學習](poker-reinforcement-learning.md)
