# Deep Hold'em AI 技术架构与 C++ / Python 模块划分

源码审阅中，经常需要判断一个错误到底出在游戏规则、求解器、神经网络，还是原生扩展。将模块和数据接口分开看，比从根目录逐个打开脚本更有效。

Deep Hold'em AI 的项目公开目录可以按责任边界理解。下表是阅读地图，详细的实际调用链须以代码为准：

| 目录 | 主要职责 |
|---|---|
| [game/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/game) | 游戏模型、树和子博弈计算 |
| [cfv/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cfv) | 价值学习及训练流程 |
| [rela/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/rela) | 回放缓冲和数据循环 |
| [supervised_strategy/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/supervised_strategy) | 策略标签与监督学习 |
| [robot/rebel/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/robot/rebel) | ReBeL 风格研究接口 |
| [csrc/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/csrc) | 原生模拟计算和绑定组件 |
| [conf/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/conf) | 游戏及实验参数 |
| [tests/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/tests) | 回归测试入口 |

## 接口最需要关注的地方

规则层传递给算法层的，不仅是一个状态对象，还包括对对象含义的共同约定：牌序、玩家编号、合法动作顺序、筹码或收益的尺度。如果网络输入或模拟器绑定用了另一套约定，即使程序没有类型错误，得到的数值也可能完全不可解释。

相反，原生扩展与 Python 的边界主要涉及数据类型、接口签名、内存布局和二进制兼容性。更新编译器或 Python 版本后，旧的扩展文件未必仍适用。先确认实际加载的模块路径，再分析计算结果。

## 维护建议

修改参数以前保留原值；改动共享编码时增添对称性或边界测试；新增实验时把配置、源码版本与结果分开保存。训练输出不宜混入核心源码目录，可按实验单独管理。

项目还包含历史脚本和辅助组件，目录存在并不能证明某条完整运行链已经验证。审阅时沿调用关系区分仍在使用的入口、实验脚本和历史代码，不要只凭目录名称作出交付判断。

相关：[游戏引擎](texas-holdem-source-code.md) · [CFR 求解](poker-cfr-algorithm.md) · [本地复现说明](poker-ai-build-guide.md)
