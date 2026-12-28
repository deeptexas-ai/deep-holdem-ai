# Deep Hold'em AI 建置與重現檢查清單

Deep Hold'em AI 包含 Python 研究程式、C++ 元件、模型路徑和歷史腳本。公開 README 建議先檢查環境與設定，再進行較大型的訓練。以下是審閱步驟，不代表特定 commit 已能在所有作業系統成功建置。

## 記錄實際環境

複製倉庫後先記下 commit，再修改檔案。確認目標模組需要的作業系統、Python、編譯器、CMake 與框架版本。檢查 [conf/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/conf)、[cmake/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cmake)、[tests/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/tests)，以及 main.py、run.py 和訓練腳本實際接受的參數。

倉庫根目錄的 [DEPLOYMENT-CHECKLIST.md](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md) 提醒先移除秘密資訊，將示範限制於離線用途，並核對 CFR、equity、range、遊戲狀態與 replay 流程。建議先在隔離環境執行小型測試；遇到匯入或原生模組錯誤時，先查環境，不要直接改掉斷言。

## 保留可重現資料

保存非機密設定、模型雜湊、日誌、隨機種子、硬體條件和來源 commit。全新、續跑與中斷的任務應分開記錄。發布牌局結果時，說明指標和實驗條件；程序成功退出本身不是效能證據。

引用、散布或商用前請閱讀 [License.md](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/License.md)，並將其中商用授權聯絡說明與授權條款、實際交付內容一併確認。

延伸閱讀：[專案架構](poker-ai-architecture.md) · [基準結果解讀](poker-gto-research.md)
