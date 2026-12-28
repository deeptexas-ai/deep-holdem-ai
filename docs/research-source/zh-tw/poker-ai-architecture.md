# Deep Hold'em AI 架構：遊戲、求解與學習模組

閱讀撲克 AI 倉庫時，容易把幾個不同責任混在一起。遊戲模型定義合法狀態和終局收益；求解器依照模型更新策略；學習元件估計價值或策略；模擬工具則支援計算與評估。

## 沿模組邊界閱讀

README 將 HUNL 狀態、CFR 與遞迴求解指向 [game/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/game)，反事實價值位於 [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv)，訓練基礎設施在 [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela)，監督策略學習則在 [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy)。專案也列出 [robot/rebel/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/rebel)、[robot/gto_mc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/gto_mc) 和 [csrc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/csrc) 等研究及原生運算區域。

## 檢查介面，不只看資料夾名稱

若修改牌面編碼、玩家順序或收益尺度，應追查所有使用該表示的模組。Python 與 C++ 的交界還要核對資料型別、綁定相容性、編譯參數和實際載入的函式庫。設定檔及啟動腳本也要與被啟動的模組一起檢查。

倉庫裡有訓練或部署腳本，並不代表整套流程已在新機器驗證。建議先跑測試和小型離線任務，再記錄環境與 commit。

延伸閱讀：[CFR 實作](poker-cfr-algorithm.md) · [訓練與價值網路](poker-reinforcement-learning.md) · [本地建置清單](poker-ai-build-guide.md)
