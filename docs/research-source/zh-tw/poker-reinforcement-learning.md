# 撲克 AI 學習：反事實價值與策略訓練

撲克 AI 專案常以不同模型估計價值和動作機率。價值取決於遊戲狀態、玩家視角與收益尺度；策略則描述合法動作上的機率分布。張量形狀相同，並不代表兩類輸出可以互換。

Deep Hold’em AI 將反事實價值程式放在 [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv)，訓練基礎設施放在 [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela)，監督策略程式則在 [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy)。請查看設定和測試，確認該次執行的訓練目標、正規化和資料流程。

網路擬合指標應與遊戲層評估分開。記錄訓練和驗證狀態的來源、檢查點雜湊、設定及隨機種子。若策略學習求解器標籤，模仿損失下降只代表更貼近該標籤，不能單獨證明可利用度下降。

倉庫的[部署檢查表](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md)說明離線流程界線；模型產物、訓練設定和評估輸出仍應另行記錄。

延伸閱讀：[自我對弈](poker-self-play.md) · [遞迴求解](rebel-poker-ai.md) · [EV 與可利用度](poker-gto-research.md)
