# 撲克 AI 自我對弈：資料、回放與實驗追蹤

自我對弈會在可控模擬中產生經驗。要讓訓練結果可解讀，必須追蹤規則、資料生成策略、模型版本和回放設定。程序沒有報錯地結束，仍可能產生標籤錯誤或格式不相容的樣本。

相關模組包括 [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv)、[rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) 和 [robot/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot)。每次執行都要核對入口與設定，並保存來源 commit、樣本生成參數、模型雜湊、隨機種子、回放規則和驗證集切分方式。

高度相似的狀態可能同時出現在隨機切分後的訓練與驗證資料。適當時可按生成批次或實驗版本拆分，並交代原因。最終離線比較前，凍結待評估策略，固定對手和座位輪替方式。

[部署檢查表](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md)說明安全的離線流程界線，但不能取代實驗追蹤。

延伸閱讀：[價值與策略模型](poker-reinforcement-learning.md) · [評估概念](poker-gto-research.md)
