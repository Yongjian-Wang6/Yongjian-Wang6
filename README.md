# Yongjian Wang | 王永健

I study how neural networks learn under hardware constraints, from spiking networks for continuous control to low-precision language models. I build small tools that help researchers check whether a reported improvement survives a closer look.

**M.Sc. in Artificial Intelligence** · University of Chinese Academy of Sciences / Institute of Automation, Chinese Academy of Sciences · 2023–2026

[Homepage](https://yongjian-wang6.github.io/) · [Email](mailto:wangyongjian23@mails.ucas.ac.cn) · [OpenReview](https://openreview.net/profile?id=~Yongjian_Wang3)

[中文](README.zh-CN.md)

## [大永聊 AI · Hands-on AI](https://yongjian-wang6.github.io/dayongliaoai/)

Can one neighbor beat a majority of three? [Try the nearest-neighbor experiment](https://yongjian-wang6.github.io/dayongliaoai/#knn), then [change the task weights](https://yongjian-wang6.github.io/dayongliaoai/#weights) until two models tie. Both experiments run in your browser, with explanations in Chinese.

### Reproduce the second experiment in Python

**[Can a quantized model get more answers right and still score lower?](https://github.com/Yongjian-Wang6/paired-eval/blob/main/docs/quantization.md)**

On eight synthetic questions, it gains **12.50 percentage points** when every question counts equally and loses **8.33 points** when every task counts equally. You can check the arithmetic by hand or run two Python commands on the same CSV. No GPU needed.

## Tools for reproducible experiments

| If you want to… | Start here |
| --- | --- |
| Compare two models on exactly the same examples | [paired-eval](https://github.com/Yongjian-Wang6/paired-eval) checks IDs, estimates paired differences and reports uncertainty. |
| See how an experiment recovers from an output mismatch | [Repro Flightdeck](https://github.com/Yongjian-Wang6/repro-flightdeck) runs and replays experiments with independent checks. [Explore the demo](https://yongjian-wang6.github.io/repro-flightdeck/) |
| Check whether train and test data overlap | [split-leakage-audit](https://github.com/Yongjian-Wang6/split-leakage-audit) checks sample IDs, groups and content fingerprints. |
| Evaluate a model that can abstain | [selective-risk-audit](https://github.com/Yongjian-Wang6/selective-risk-audit) tracks how error rates change with coverage. |
| Trace a claim back to a script and its outputs | [paper-evidence-audit](https://github.com/Yongjian-Wang6/paper-evidence-audit) checks the files behind a claim. |

If you have an evaluation case that gives a surprising result, [share a small synthetic example](https://github.com/Yongjian-Wang6/paired-eval/issues) with the expected calculation. Please keep private data out of public issues.

## Personal projects

**[Daybook](https://yongjian-wang6.github.io/daybook/)**  A small personal planner for tasks, habits, notes and reading links. Try the blank Chinese-language template without an account. Your entries stay in your browser.

## Publications & manuscripts

### Published

- **[Brain topology improved spiking neural network for efficient reinforcement learning of continuous control](https://doi.org/10.3389/fnins.2024.1325062)**  
  **Yongjian Wang**†, Yansong Wang†, Xinhe Zhang, Jiulin Du, Tielin Zhang, Bo Xu.  
  Frontiers in Neuroscience · 18:1325062 · 2024. † Equal contribution

- **基于信息化管理平台的安全问题数据分析与应用**  
  **王永健**.  
  建设监理 · 2022(10):62–65 · 2022.

### Under review

- **Agentic Mechanism Querying for Complex Material Requirements**  
  Shuxin Zeng, Xinyuan Cai, **Yongjian Wang**, Xiang Cheng.  
  ACM The Web Conference 2027 · 2026.

- **MechReason: Benchmarking Executable Mechanism Query Answering over a Literature-Derived Spoke Graph**  
  Shuxin Zeng, **Yongjian Wang**, YuZhe Gao, Xinyuan Cai.  
  ACL ARR · October 2026 · 2026.

- **Spiking Local Interaction and Adaptive Complementary Fusion for Spiking Transformers**  
  Dongcheng Zhao, Sicheng Shen, Zhiyuan Li, Zhenyu Yang, Jinyan Yu, **Yongjian Wang**, Tiechu Yao, Wenli Zhang, Tielin Zhang.  
  AAAI 2027 · 2026.

### Withdrawn & planned

- **[Beyond Surrogate-Gradient Agreement: Functional Barriers in Recurrent Spiking Reinforcement Learning](https://openreview.net/forum?id=svdnuUVRxL)**  
  **Yongjian Wang**, Shuxin Zeng.  
  AAAI 2027 · 2026. Withdrawn from AAAI 2027; an arXiv release is planned.

## Research & engineering

- **Brain topology for continuous control** — Embedding biological brain topology into spiking networks and optimizing synaptic weights with adaptive random search for continuous-control tasks in MuJoCo.
- **From whole slides to lesion localization** — Working on soft-tissue tumor grading and skin pathology through Virchow2-based multiple-instance learning, conditional segmentation, and DINOv2-based lesion recognition and weak supervision.
- **Physiology in continuous time** — Combining multimodal physiological signals, time-frequency analysis, and neural ODEs to model intraoperative dynamics and investigate early prediction of events such as hypotension.
- **Connecting algorithms and neuromorphic hardware** — Building simulation workflows with LIF / Izhikevich neurons and STDP online learning, with work spanning algorithm design, hardware mapping, and neuromorphic system iteration.

---

Open-source section updated 2026-12-25 · Manuscript statuses as of 2026-10-15
