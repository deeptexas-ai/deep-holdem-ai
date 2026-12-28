# 德州 AI 原始碼如何審閱：Deep Hold'em AI 專案導覽

Deep Hold'em AI 的公開定位是單挑無限注德州撲克研究程式。README 說明了遊戲規則與狀態樹、CFR 子博弈求解、遞迴求解、反事實價值學習、自我對弈、監督策略，以及 C++ 蒙地卡羅元件。這個範圍不同於包含會員、金流、賽事和正式營運功能的完整撲克平台。

## 建議閱讀順序

先看 [game/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/game)，再追求解流程。README 將 CFR 子博弈入口指向 [game/subgame_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/subgame_solving.py)，並以 [game/recursive_solving.py](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/game/recursive_solving.py) 說明遞迴搜尋。學習相關程式分布於 [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv)、[rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) 和 [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy)；原生模擬則可從 [csrc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/csrc) 查起。

## 核對實際交付範圍

程式碼公開不等於模型、資料、外部服務和編譯產物全部齊備。閱讀實際腳本與設定，確認 Python、C++ 相依套件，再於隔離環境執行相關測試。

[License.md](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/License.md) 同時列有授權文字與商用授權聯絡說明。重新散布或商用前，請確認程式、素材、模型和服務各自適用的條款。

延伸閱讀：[CFR 演算法](poker-cfr-algorithm.md) · [HUNL 引擎](texas-holdem-source-code.md) · [建置檢查](poker-ai-build-guide.md)
