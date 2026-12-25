# 王永健 | Yongjian Wang

我研究硬件约束下的神经网络，从用于连续控制的脉冲神经网络，到低精度大语言模型。我也写开源工具，帮研究者核对一次实验里的提升究竟从哪里来。

**人工智能硕士** · 中国科学院大学 / 中国科学院自动化研究所 · 2023–2026

[个人主页](https://yongjian-wang6.github.io/) · [Email](mailto:wangyongjian23@mails.ucas.ac.cn) · [OpenReview](https://openreview.net/profile?id=~Yongjian_Wang3)

[English](README.md)

## [大永聊 AI](https://yongjian-wang6.github.io/dayongliaoai/) · 先猜一下，再跑一遍

[多问两个邻居，判断就更准吗？](https://yongjian-wang6.github.io/dayongliaoai/#knn) 换一组点，看看最近的 1 票能不能赢过 3 票。再试试[拖动任务权重](https://yongjian-wang6.github.io/dayongliaoai/#weights)，找到两个模型打平的那一刻。每期都能在浏览器里自己验证。

### 用代码复算

**[量化模型多答对了一道题，为什么平均准确率反而下降了？](https://github.com/Yongjian-Wang6/paired-eval/blob/main/docs/quantization.md#量化后准确率提高了吗)**

用八道合成题做个实验。每道题等权时，准确率上升 **12.50 个百分点**。每个任务等权时，准确率下降 **8.33 个百分点**。两次计算用的是同一份 CSV。你可以手算，也可以用两条 Python 命令复算，无需 GPU。

## 开源工具

| 你想核对什么 | 从这里开始 |
| --- | --- |
| 两个模型是否在同一批题目上比较 | [paired-eval](https://github.com/Yongjian-Wang6/paired-eval) 对齐样本 ID，计算配对差值和不确定性。 |
| 实验输出与预期不符时，如何恢复并复核 | [Repro Flightdeck](https://github.com/Yongjian-Wang6/repro-flightdeck) 执行实验、独立验证并回放过程。[打开交互演示](https://yongjian-wang6.github.io/repro-flightdeck/) |
| 训练集与测试集是否重叠 | [split-leakage-audit](https://github.com/Yongjian-Wang6/split-leakage-audit) 按样本、分组和内容指纹检查。 |
| 允许模型拒答后，错误率如何随覆盖率变化 | [selective-risk-audit](https://github.com/Yongjian-Wang6/selective-risk-audit) 对比不同覆盖率下的预测风险。 |
| 论文结论对应哪些代码和结果文件 | [paper-evidence-audit](https://github.com/Yongjian-Wang6/paper-evidence-audit) 记录证据路径并校验文件。 |

如果你的评测结果也有反直觉的地方，欢迎[提交一个小型合成示例](https://github.com/Yongjian-Wang6/paired-eval/issues)，附上预期的计算过程。请勿上传私有数据。

## 个人项目

**[日常 · Daybook](https://yongjian-wang6.github.io/daybook/)**  把清单、习惯、随手记和阅读收藏放在一页。打开就是一份空白看板，无需登录，记录保存在你的浏览器里。

## 论文与研究稿件

### 已发表

- **[Brain topology improved spiking neural network for efficient reinforcement learning of continuous control](https://doi.org/10.3389/fnins.2024.1325062)**  
  **Yongjian Wang**†, Yansong Wang†, Xinhe Zhang, Jiulin Du, Tielin Zhang, Bo Xu.  
  Frontiers in Neuroscience · 18:1325062 · 2024. † 共同第一作者

- **基于信息化管理平台的安全问题数据分析与应用**  
  **王永健**.  
  建设监理 · 2022(10):62–65 · 2022.

### 在投

- **Agentic Mechanism Querying for Complex Material Requirements**  
  Shuxin Zeng, Xinyuan Cai, **Yongjian Wang**, Xiang Cheng.  
  ACM The Web Conference 2027 · 2026.

- **MechReason: Benchmarking Executable Mechanism Query Answering over a Literature-Derived Spoke Graph**  
  Shuxin Zeng, **Yongjian Wang**, YuZhe Gao, Xinyuan Cai.  
  ACL ARR · October 2026 · 2026.

- **Spiking Local Interaction and Adaptive Complementary Fusion for Spiking Transformers**  
  Dongcheng Zhao, Sicheng Shen, Zhiyuan Li, Zhenyu Yang, Jinyan Yu, **Yongjian Wang**, Tiechu Yao, Wenli Zhang, Tielin Zhang.  
  AAAI 2027 · 2026.

### 撤稿与后续计划

- **[Beyond Surrogate-Gradient Agreement: Functional Barriers in Recurrent Spiking Reinforcement Learning](https://openreview.net/forum?id=svdnuUVRxL)**  
  **Yongjian Wang**, Shuxin Zeng.  
  AAAI 2027 · 2026. 已撤回 AAAI 2027 投稿，计划上传 arXiv。

## 研究与工程

- **让脑拓扑参与连续控制** — 将生物脑拓扑嵌入脉冲神经网络，以 ARS 进化策略优化连接权重，在 MuJoCo 连续控制任务中探索结构与学习的协同。
- **从整张切片到病灶定位** — 围绕软组织肿瘤分级与皮肤病理图像，研究基于 Virchow2 的多实例学习、条件分割，以及基于 DINOv2 的病灶识别与弱监督分割。
- **连续时间的生理信号建模** — 结合多模态生理信号、时频分析与 Neural ODE，建模术中生理变化并研究低血压等高危事件的提前预测。
- **连接类脑算法与低功耗硬件** — 搭建包含 LIF / Izhikevich 神经元和 STDP 在线学习的仿真验证平台，参与神经形态芯片的算法设计、硬件映射与协同迭代。

---

开源部分更新于 2026-12-25 · 稿件状态沿用 2026-10-15 的记录
