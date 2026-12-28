# 撲克蒙地卡羅：Equity、牌組限制與抽樣誤差

蒙地卡羅方法透過抽取合法結果，估計機率或期望值。撲克中已知的底牌和公共牌必須從牌組排除，也要說明未知手牌採用的範圍假設。

常見攤牌 equity 定義是勝局計 1、平手計 0.5、敗局計 0，再對樣本取平均。這是在指定範圍模型下估計底池份額，不包含後續下注，也不能單獨代表策略或均衡結果。

Deep Hold’em AI 將 C++ 蒙地卡羅元件列在 [csrc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/csrc)，相關工具可見 [robot/gto_mc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/gto_mc)。比較 C++ 與 Python 路徑前，核對牌 ID、平手處理、收益單位、種子和抽樣數。大型計時前先驗證一個可完整枚舉的小案例。

在相同假設下，增加樣本會降低隨機不確定性，但不能修正偏差的手牌範圍或不一致的遊戲模型。執行時間報告應列出編譯器、硬體、執行緒數、輸入大小與建置參數。

延伸閱讀：[HUNL 規則](texas-holdem-source-code.md) · [EV 與可利用度](poker-gto-research.md)
