<div align="center">
  <img src="assets/embodied-rsi-banner.svg" width="100%" alt="Awesome Embodied RSI 横幅">
  <br><br>
  <a href="https://github.com/sindresorhus/awesome"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <img src="https://img.shields.io/badge/%E7%AD%9B%E9%80%89-%E4%BA%BA%E5%B7%A5%E5%AE%A1%E6%A0%B8-2ea44f?style=flat-square" alt="人工审核">
  <img src="https://img.shields.io/badge/%E6%9B%B4%E6%96%B0-%E6%AF%8F%E5%91%A8-6366f1?style=flat-square" alt="每周更新">
  <img src="https://img.shields.io/badge/RSI-L0%20%E2%86%92%20L4-f97316?style=flat-square" alt="RSI L0 到 L4">
  <a href="LICENSE"><img src="https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-0ea5e9?style=flat-square" alt="MIT 许可证"></a>
  <br><br>
  <strong>系统梳理具身智能体如何从经验中持续改进，<br>并进一步改进其“自我改进能力”。</strong>
  <br><br>
  <a href="README.md">English</a> · <a href="docs/TAXONOMY.zh-CN.md">分类体系</a> · <a href="CONTRIBUTING.zh-CN.md">贡献指南</a>
</div>

<br>

<table>
  <tr>
    <td align="center" width="20%"><a href="#overview"><b>🧭 项目概览</b></a><br><sub>定义与范围</sub></td>
    <td align="center" width="20%"><a href="#highlights"><b>🔥 每周精选</b></a><br><sub>近期重点条目</sub></td>
    <td align="center" width="20%"><a href="#research"><b>🧠 学术研究</b></a><br><sub>研究版图</sub></td>
    <td align="center" width="20%"><a href="#resources"><b>🧪 资源索引</b></a><br><sub>基准与综述</sub></td>
    <td align="center" width="20%"><a href="#contributing"><b>🤝 参与贡献</b></a><br><sub>推荐新资源</sub></td>
  </tr>
</table>

<p align="center"><b>86</b> 项研究 &nbsp;·&nbsp; <b>8</b> 条产业动态 &nbsp;·&nbsp; <b>8</b> 个基准 &nbsp;·&nbsp; <b>9</b> 篇综述</p>

<a id="overview"></a>

## 🧭 什么是 Embodied RSI？

具身递归式自我改进研究能够通过物理或模拟环境中的交互经验，对模型、策略、记忆、技能、Harness 或具身形态产生持久改进的智能体；在更高阶段，改进还会增强系统下一轮自我改进的能力。

<p align="center"><code>获取经验 → 自我评估 → 持久更新 → 重新部署 ↺</code></p>

## 🧩 范围、分类与 RSI 等级

| 等级 | 阶段 | 发生了什么变化？ | 在本列表中的定位 |
|:---:|---|---|---|
| `L0` | **Embodied** | 能感知和行动，但没有持久改进 | 背景 |
| `L1` | **Adaptive** | 任务内适应、反思或重新规划；变化不会跨任务保留。<br>**内循环保持固定。** | 相关工作 |
| `L2` | **Self-Improving (SI)** | 智能体利用自身经验产生持久的能力变化；改进流程保持固定。<br>**内循环学习，外循环冻结。** | **核心 SI** |
| `L3` | **Recursive (RSI)** | 改进流程本身也发生变化，并经验证能增强后续改进循环。<br>**内循环与外循环都学习。** | **核心 RSI** |
| `L4` | **Open-Ended & Lifelong** | 在长时间尺度和开放环境中自主生成目标并积累能力。 | 前沿 |

**内循环（inner loop）**指利用经验更新模型、策略、记忆、技能或 Harness 等能力；**外循环（outer loop）**指决定如何获取经验、评估结果及执行更新的改进流程。此处的“固定”或“冻结”表示该循环不会产生持久更新，不排除任务内的临时反思或纠错。

核心列表优先收录 L2–L4；L0–L1 只在构成重要基础或基准时收录。

`N/A Digital Reference` 表示仅在数字智能体上验证、可供方法借鉴的工作，不代表已达到具身 RSI 的某个等级。

<a id="highlights"></a>

## 🔥 每周精选

<!-- WEEKLY_HIGHLIGHTS -->
- **GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation** (2026-12-16) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2612.26856) · [Project](https://gigaai.cc/blog/gigabrain-r0)<br>
  <sub><b>作者:</b> GigaBrain Team, Angen Ye, Guan Huang, Hengyu Zhong, Kai Liu, Lv Feng, Pengfei Yi, Weijie Ke, Xiaofeng Wang, Xinze Chen, Yang Wang, Yifei Nie, Yun Ye, Zheng Zhu</sub><br>
  GigaBrain-R0 固定 VLA 与进度估计模块，用真机交互训练轻量的 actor-critic。在自主训练设置中，固定的监督模型负责判断结果与重置。五项精细操作任务的在线训练中，各次运行首次取得连续十次成功是在第 27 至 49 个回合之间。
- **RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation** (2026-12-15) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.24939)<br>
  <sub><b>作者:</b> Jixin Yan, Simon Sinong Zhan, Yiyan Peng, Feishi Wang, Changhe Chen, Xiangyu Shi, Philip Wang, Ruohan Zhang, Manling Li, Qi Zhu</sub><br>
  RehearseBot 在场景的仿真副本中预演程序，根据反馈修复后再执行。在八项长时序仿真任务上，完整系统成功率为 75%，最强对照为 40%。论文设计了可跨回合保留修复方案的技能库，但明确说明尚未评估技能复用。L1 对应实验验证的回合内适应。
- **ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree** (2026-12-15) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.24235)<br>
  <sub><b>作者:</b> Mu Huang, Yubin Hu, Liangjun Xing, Kerui Ren, Tao Lu, Bo Dai, Yinghao Xu</sub><br>
  ARISE 从轨迹中定位操作失败的阶段，修订该阶段跨任务共享的技能说明，验证后保留。离线更新三轮后，冻结策略在 RoboTwin 2.0 Hard 上的成功率提升了 17.4 个百分点。作者还在 Franka FR3 真机上测试了技能树迁移。
- **Self-Shot In-Context Learning for Robot-Use Agents** (2026-12-12) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.20074) · [Project](https://ai-nuts.github.io/self-shot/) · [Code](https://github.com/ai-nuts/self-shot-code)<br>
  <sub><b>作者:</b> Qihao Zhao, Zeyang Guan, Yangyu Huang, Yalun Dai, Lingao Xiao, Rui Gong, Haozhe Du, Xuehui Yu, Hao Li, Yunqi Cao, Luming Zhan, Ye Lu, Haowen Bai, Scarlett Li, Kim-Hui Yap</sub><br>
  Self-Shot 从执行轨迹中找出成功的夹爪交互片段，即使整个回合失败也能留下示范。后续尝试可以更新或淘汰这些示范，模型权重保持固定。在 42 项 RoboDojo 仿真任务上，计入最初尚无示范的尝试后，平均进度分从 40.9 升至 53.8。
- **Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot** (2026-12-11) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.18668) · [Project](https://thinkercosmos.ubtrobot.com/thinker-rsi/)<br>
  <sub><b>作者:</b> Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo, Zihao Mao, Baiyu Pan, Xiao Ren, Jiyuan Wang, Yiming Wang, Xiongwei Zhao, Yu Zheng</sub><br>
  Thinker-RSI 利用执行记录修订技能选择与失败恢复策略，另用执行反馈改进底层策略。实验覆盖仿真与优必选人形机器人，论文区分了技能调度和动作执行两个改进对象。

<a id="research"></a>

## 🧠 学术研究

| 研究方向 | 收录范围与主要分类标准 |
|---|---|
| [基础与定义](#foundations-definitions) | 收录概念、定义、边界与理论；当工作主要贡献是构建 Embodied RSI 的问题框架时归入此类。 |
| [目标与课程生成](#goal-curriculum-generation) | 收录目标、任务、奖励、实验或课程的自主生成；依据什么机制驱动智能体选择下一学习目标进行分类。 |
| [自主经验获取](#autonomous-experience-acquisition) | 收录交互经验的自主采集、生成与筛选；依据智能体如何获得自身改进所需数据进行分类。 |
| [自我评估与反馈](#self-evaluation-feedback) | 收录评价器、奖励、验证器、反思与结果诊断；依据系统如何衡量表现并产生反馈进行分类。 |
| **[自我改进机制](#self-improvement-mechanisms)** | 按持久变化的主要改进对象分类：模型或策略、记忆、技能、Harness 或具身形态。 |
| [模型与策略](#model-policy) | 收录模型、策略或世界模型的持久更新；当主要改进对象是学习参数或决策规则时归入此类。 |
| [记忆与知识](#memory-knowledge) | 收录所学知识的持久存储、修订、巩固与检索；依据智能体记住并复用的内容如何变化进行分类。 |
| [技能与行为](#skills-behaviors) | 收录技能或行为的获取、精炼、组合与复用；依据智能体可执行能力库的变化进行分类。 |
| [Harness 与系统](#harness-system) | 收录可变的中间件、工具、上下文、编排与运行时基础设施；当改进对象是智能体外部系统时归入此类。 |
| [具身适应](#embodiment) | 收录形态、传感器、执行器或控制接口的适应；依据智能体物理形态或具身耦合的持久变化进行分类。 |
| [终身与集体进化](#lifelong-collective-evolution) | 收录跨时间、任务、机器人或智能体的能力积累；依据长期保持、迁移、群体学习或集体进化进行分类。 |
| [安全与对齐](#safety-alignment) | 收录面向可变具身系统的约束、监督、审计、回滚与恢复；依据如何使自我改进保持可控和对齐进行分类。 |

<a id="foundations-definitions"></a>

### 🧱 基础与定义

_收录概念、定义、边界与理论；当工作主要贡献是构建 Embodied RSI 的问题框架时归入此类。_

- **Intelligent Robot Manipulation Requires Self-Directed Learning** (2026-03-04) · *OpenReview preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://openreview.net/forum?id=5IpSR7v4gj)<br>
  <sub><b>作者:</b> Li Chen, Chonghao Sima, Kashyap Chitta, Antonio Loquercio, Ping Luo, Yi Ma, Hongyang Li</sub><br>
  这篇观点论文认为，智能操作应超越模仿学习，转向通过真实环境交互和自身经验进行自导向学习。该范式面临两个区别于传统强化学习的核心挑战：真实世界通常不可逆且无法重置，反馈信号也往往含噪、模糊而缺少明确奖励；未来应重点研究自主目标识别、技能习得和效果评估。
- **Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents** (2025-05-29) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2505.22954) · [Project](https://sakana.ai/dgm/) · [Code](https://github.com/jennyzzt/dgm)<br>
  <sub><b>作者:</b> Jenny Zhang, Shengran Hu, Cong Lu, Robert Lange, Jeff Clune</sub><br>
  Darwin Gödel Machine 迭代修改并实证评估自身编码智能体代码库，同时维护已发现变体的档案以支持开放式探索。

<a id="goal-curriculum-generation"></a>

### 🎯 目标与课程生成

_收录目标、任务、奖励、实验或课程的自主生成；依据什么机制驱动智能体选择下一学习目标进行分类。_

- **NeuRobot: Self-Discovery-Driven Policy Evolution for Robot Manipulation with a Fully Autonomous Practice Loop** (2026-12-07) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.10197) · [Project](https://metarobo.github.io/NeuRobot/)<br>
  <sub><b>作者:</b> Huaiyuan Xu, Junliang Chen, Yixiong Jing, Hao Lu, Sixu Lin, Xuebin Sun, Yi Wang, Brian Sheil, Guangming Wang, Lap-Pui Chau</sub><br>
  NeuRobot 把宽泛指令转成适合当前场景的练习任务。视觉语言模型既出题，也观看执行视频判断是否完成，通过验证的轨迹用于训练机器人策略。作者报告，在八项真机任务上，π0.5 策略的平均成功率相对提高了 34.5%。
- **RoboACE: Adversarial Co-Evolution for Robot Self-Improvement** (2026-11-09) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.13034) · [Repository](https://github.com/DeLin1001/RoboACE)<br>
  <sub><b>作者:</b> Delin Zhao, Zhengrong Yue, Junlin He, Yali Wang</sub><br>
  RoboACE 交替修改选择练习任务的流程和执行任务的软件。在 LIBERO-PRO 仿真中，成功率比初始系统高 15 个百分点，达到 74%。后续运行复用了修改后的课程流程，但总增益包含课程和执行两方面的变化，保守标为 L2。
- **Playful Agentic Robot Learning** (2026-06-17) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2606.19419) · [Project](https://playful-rats.github.io/) · [Code](https://github.com/Playful-RATs/RATs)<br>
  <sub><b>作者:</b> Junyi Zhang, Jiaxin Ge, Hanjun Yoo, Letian Fu, Zihan Yang, Yaowei Liu, Raj Saravanan, Shaofeng Yin, Justin Yu, Dantong Niu, Zirui Wang, Roei Herzig, Ken Goldberg, Yutong Bai, David M. Chan, Ion Stoica, Angjoo Kanazawa, Jiahui Lei, Haiwen Feng, Trevor Darrell</sub><br>
  RATs 通过自主玩耍提出可学习的操作任务，执行并诊断代码策略，再将成功尝试提炼为持久技能库，并迁移到后续仿真与真实机器人任务。
- **OMNI-EPIC: Open-endedness via Models of human Notions of Interestingness with Environments Programmed in Code** (2024-05-24) · *NeurIPS 2024* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2405.15568) · [Project](https://omni-epic.vercel.app/)<br>
  <sub><b>作者:</b> Maxence Faldor, Jenny Zhang, Antoine Cully, Jeff Clune</sub><br>
  OMNI-EPIC 利用基础模型，根据智能体当前学习进展持续生成可学习且有趣的模拟任务、环境和奖励。

<a id="autonomous-experience-acquisition"></a>

### 🔄 自主经验获取

_收录交互经验的自主采集、生成与筛选；依据智能体如何获得自身改进所需数据进行分类。_

- **Data-Centric Recursive Self-Improvement for Navigation via Policy-Synchronized Language-Action Dual Bootstrapping** (2026-10-11) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2610.15782)<br>
  <sub><b>作者:</b> Songze Li, Haoming Gu, Ziyang Gong, Zhitong Wang, Gengze Zhou, Zun Wang, Yuhan Zhu, Tianxiang Jiang, Juanzi Li, Qi Wu, Weinan Zhang, Yu Qiao, Wenwei Zhang, Yi Wang</sub><br>
  RSI-Nav 分批处理无标注导航轨迹：当前策略生成指令、执行并筛选轨迹，再用保留样本训练后进入下一批。论文报告 R2R-CE 成功率 68.6%、RxR-CE 72.4%。实验显示仿真导航策略的迭代改进，尚未证明改进流程自身增强。
- **Exploratory, Communicative, and Deployable: Vision-Driven Embodied Agents for Open-World Mobile Manipulation** (2026-07-15) · *ECCV 2026* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2607.13653) · [Project](https://internrobotics.github.io/REAL/) · [Code](https://github.com/InternRobotics/REAL)<br>
  <sub><b>作者:</b> Boyu Mi, Mengchen Ma, Yifei Yao, Xing Gao, Junting Chen, Yangzi Li, Zihou Zhu, Guohao Li, Zhenfei Yin, Tai Wang, Yao Mu, Jiangmiao Pang, Hanqing Wang</sub><br>
  REAL 通过仿真—真机一致的接口结合主动探索、交互式意图消歧、监督微调与在线强化学习，并将所得智能体迁移到真实双臂移动机器人。
- **Autonomous Improvement of Instruction Following Skills via Foundation Models** (2024-07-30) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2407.20635)<br>
  <sub><b>作者:</b> Zhiyuan Zhou, Pranav Atreya, Abraham Lee, Homer Walke, Oier Mees, Sergey Levine</sub><br>
  该方法利用视觉语言模型自主采集并评估有意义的真实机器人经验，随后在无需人工标注的情况下改进指令跟随策略。整个系统提出一个端到端的自我改进循环：VLM 观察当前环境图像并提出任务，随后由机器人执行、进行成功检测与自我标注、后见重标并更新参数；其中后见重标可以复用失败数据。

<a id="self-evaluation-feedback"></a>

### 🪞 自我评估与反馈

_收录评价器、奖励、验证器、反思与结果诊断；依据系统如何衡量表现并产生反馈进行分类。_

- **TraceDance: An Automated System for Building Agent Behavior Benchmarks from Real-World Agent Deployment Traces** (2026-09-27) · *arXiv preprint* · `N/A Digital Reference` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Digital-only](https://img.shields.io/badge/Digital--only-6e7781?style=flat-square). [Paper](https://arxiv.org/abs/2609.33295) · [Project](https://zhishanq.github.io/TraceDance/) · [Repository](https://github.com/ZhishanQ/TraceDance)<br>
  <sub><b>作者:</b> Dehai Min, Daoan Zhang, Yiming Zeng, Huayi Zhang, Ziyi Chen, Yan Zhang, Qinbo Bai, Mengyuan Chao, Jing Ning, Qiyue Hua, Huiyi Chen, Hanrong Zhang, Henry Peng Zou, Jie Yang, Wei Xu, Philip S. Yu</sub><br>
  TraceDance 从已部署的编程和工具调用智能体轨迹中寻找不良行为，自动构建针对决策节点的基准与评分标准。论文基于 252,557 个会话生成 107 个基准、4,125 个样例，可作为未来 RSI 反馈环节的方法参考。实验仅涉及数字任务，并非机器人；公开仓库说明实现代码仍在内部审核。
- **Intrinsic Robot Rewarding: Reusing VLA Representations for Autonomous Evaluation and Policy Improvement** (2026-09-15) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2609.17115)<br>
  <sub><b>作者:</b> Tobias Schaffer, Mohab Elkhayat, Daniela Nicklas, Mustafa Almohamad, Elham Al-Fuqara</sub><br>
  Intrinsic Robot Rewarding 复用冻结 VLA 的视觉编码器，并以成功示范的终点构建参考库，对新的机器人结果进行评分，旨在减少重复的人工结果标注并连接内部评估与策略改进。工作报告了 TRL 4 的 COMAU Racer 3 演示系统，但将物理策略改进明确定位为下一步。
- **A Closed-Loop Multi-Agent Framework for Robust Multi-Robot Manipulation** (2026-07-08) · *RSS 2026* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2607.06990)<br>
  <sub><b>作者:</b> Yi-Xiang He, Lan Wei, Haoming Cen, Jian-Jian Jiang, Zhuohao Li, Guanxing Lu, Yihan Yang, Dandan Zhang, Wei-Shi Zheng</sub><br>
  该框架由规划智能体分配子任务、各机器人操作智能体调用自适应工具，并由验证智能体监控物理结果、返回语义纠正，从而闭合多机器人操作循环。
- **From Reaction to Anticipation: Proactive Failure Recovery through Agentic Task Graph for Robotic Manipulation** (2026-05-12) · *RSS 2026* · `L1 Adaptive` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2605.11951) · [Project](https://shengxu.net/AgentChord/) · [Code](https://github.com/EDEM-AI/AgentChord)<br>
  <sub><b>作者:</b> Sheng Xu, Ruixing Jin, Huayi Zhou, Bo Yue, Guanren Qiao, Yunxin Tai, Yueci Deng, Kui Jia, Guiliang Liu</sub><br>
  AgentChord 在执行前构建任务图并加入预判的情境化恢复分支，使低延迟监视器能够直接触发纠正行为，而无需等待完整的重新规划。
- **CycleVLA: Proactive Self-Correcting Vision-Language-Action Models via Subtask Backtracking and Minimum Bayes Risk Decoding** (2026-01-05) · *arXiv preprint* · `L1 Adaptive` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2601.02295) · [Project](https://dannymcy.github.io/cyclevla/) · [Code](https://github.com/dannymcy/cyclevla_code)<br>
  <sub><b>作者:</b> Chenyang Ma, Kai Lu, Guangyu Yang, Jiuming Liu, Shitong Xu, Bill Byrne, Ioannis Havoutis, Niki Trigoni, Andrew Markham</sub><br>
  CycleVLA 在子任务转移处预测即将发生的失败，在执行彻底失效前回退，并以最小贝叶斯风险解码提高重试成功率。它属于推理时自适应闭环而非持久 RSI，并在 LIBERO/LIBERO-Plus 及 AgileX PiPER 机械臂上通过自然失败和人工注入扰动进行评测。
- **MindPower: Enabling Theory-of-Mind Reasoning in VLM-based Embodied Agents** (2025-11-28) · *CVPR 2026* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2511.23055)<br>
  <sub><b>作者:</b> Ruoxuan Zhang, Qiyun Zheng, Zhiyu Zhou, Ziqi Liao, Siyu Wu, Jian-Yu Jiang-Lin, Bin Wen, Hongxia Xie, Jianlong Fu, Wen-Huang Cheng</sub><br>
  MindPower 加入面向机器人自身及人类信念、欲望与意图的心智理论推理，并以 Mind-Reward 优化推理链和生成动作之间的一致性。
- **RFTF: Reinforcement Fine-tuning for Vision-language-action Models with Temporal Feedback** (2025-09-19) · *OpenReview preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://openreview.net/forum?id=v8fZ1PbV4D)<br>
  <sub><b>作者:</b> Junyang Shu, Zhiwei Lin, Yongtao Wang</sub><br>
  RFTF 利用时序信息训练价值模型，为 VLA 策略的强化微调提供稠密反馈，并报告了在 CALVIN 上的快速任务适应能力。

<a id="self-improvement-mechanisms"></a>

### ♻️ 自我改进机制

_本组按照发生持久变化、并能在后续任务中继续使用的系统组件进行分类。_

<a id="model-policy"></a>

#### 🧠 模型与策略

_收录模型、策略或世界模型的持久更新；当主要改进对象是学习参数或决策规则时归入此类。_

- **GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation** (2026-12-16) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2612.26856) · [Project](https://gigaai.cc/blog/gigabrain-r0)<br>
  <sub><b>作者:</b> GigaBrain Team, Angen Ye, Guan Huang, Hengyu Zhong, Kai Liu, Lv Feng, Pengfei Yi, Weijie Ke, Xiaofeng Wang, Xinze Chen, Yang Wang, Yifei Nie, Yun Ye, Zheng Zhu</sub><br>
  GigaBrain-R0 固定 VLA 与进度估计模块，用真机交互训练轻量的 actor-critic。在自主训练设置中，固定的监督模型负责判断结果与重置。五项精细操作任务的在线训练中，各次运行首次取得连续十次成功是在第 27 至 49 个回合之间。
- **LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts** (2026-12-03) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.06147) · [Project](https://bofangjia.github.io/LoopEngine/) · [Code](https://github.com/BofangJia/LoopEngine)<br>
  <sub><b>作者:</b> Bofang Jia, Runxu He, Xinyang Song, Fengyin Ke, Jingbo Gao, Qi Zhang, Wei Xiao, Zhenyu Wu, Haichao Liu, Haoqian Wang, Shizhe Zhang, Jingsong Liang, Yingqi Zheng, Peizhi Tang, Minghui Lin, Yuquan Xue, Xiaofeng Wang, Zheng Zhu, Wanhua Li, Ziwei Wang</sub><br>
  LoopEngine 用机器人部署时自己采集的轨迹训练策略。它先模仿成功尝试，再将试验结果与同组及上一轮的结果比较，让失败也能提供训练信号。更新后的策略负责采集下一批经验。作者在仿真和真机操作中评估了这个循环。
- **Self-Upgrading Embodied Agents** (2026-11-23) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.31117) · [Project](https://www.jiajunfan.com/projects/self-upgrading/)<br>
  <sub><b>作者:</b> Jiajun Fan, Neil He, Qinglong Zheng, Changyi Yang, Tong Wei, Andy Mao, Zetian Li, Chaoran Cheng, Hui Ren, Ruihan Guo, Xianrui Zhong, Xizheng Yu, Jingyuan Li, Xi Zhu, Kaiqu Liang, Chang Xu, Zun Qian, Zidi Xiong, Yuezhu Zhao, Xu Huang, Ge Liu</sub><br>
  智能体在文本家庭仿真环境 ALFWorld 中回看自己的失败记录，并用原始策略作对照，检验权重修改。四种模型规模中，只有 27B 模型保留了一次有效修改，在留出任务上完成了更多目标，效果延续到后续轮次。
- **Old Experience, New Lessons: Relabeling Autonomous Robot Rollouts in Interactive Imitation Learning** (2026-11-18) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.24273)<br>
  <sub><b>作者:</b> Zhaoting Li, Cosimo Della Santina, Jens Kober</sub><br>
  SeRA 让后续多个策略版本给机器人自主采集的旧轨迹标注动作，筛出意见一致的样本，与人工纠错数据一起训练。作者报告，在同等人工反馈与训练预算下，真机采摘番茄的成功率达到 80%，基线为 40%。
- **ESI: An Embodied Self-Improvement Flywheel for LLM-VLA Agents** (2026-11-13) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.18176) · [Code](https://github.com/ZERITH-ZLab/ESI)<br>
  <sub><b>作者:</b> Yundi Cai, Zihan Wang, Chenxi Han, Yi Cheng, Houde Liu, Zilei Wang</sub><br>
  ESI 用语言模型成功纠错的片段和机器人随后的动作更新策略、技能接口与提示词。即使整个回合失败，局部恢复动作也能成为训练样本。作者在十项选定的 RoboDojo 仿真任务上报告平均成功率 49.41%。
- **AdaRSI: On-Demand Recursive Self-Improvement for Embodied Agents** (2026-10-14) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2610.20474)<br>
  <sub><b>作者:</b> Peidong Wang, Ying Chang, Zhiming Ma, Xiaocui Yang, Shi Feng, Daqi Liu, Yuzhe Yang, Xu Cao, Chuang Wang, Jian Su, Daling Wang</sub><br>
  AdaRSI 先修复技能与 Harness，再从保存的状态重试持续失败的子步骤，仅对仍不可靠的 VLA 子步骤使用自主收集的示范进行微调。在 50 项 RoboCasa365 仿真任务上，论文报告未见组合任务成功率从 4.6% 提升至 13.8%。证据支持系统和策略的持久改进，但尚未证明改进机制本身跨轮次提升。
- **SEES: A Self-Evolving Embodied System via Failure-Guided VLA Policy Adaptation** (2026-09-26) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.32698)<br>
  <sub><b>作者:</b> Ziwen Li, Hanlue Zhang, Zhenyang Ren, Tianyu Huang, Runqi Lin, Haoyu Wang, Zhengqing Gao, Yandong Guo, Fakhri Karray, Tongliang Liu, Chris Russell, Mingming Gong</sub><br>
  SEES 监测长程任务中反复失败的原子技能，在仿真中恢复已遇到的状态、生成特定任务的成功判据，并通过在线强化学习更新共享 VLA 适配器。论文报告了跨轮次累积改进以及向未见任务迁移，且无需新增专家示范。
- **Robot Self-Improvement via Human-Video Dynamics Models** (2026-06-19) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2606.21406) · [Project](https://ethz-mrl.github.io/)<br>
  <sub><b>作者:</b> Hanzhi Chen, Anran Zhang, Simon Schaefer, Kejia Chen, Shi Chen, Daniel Cremers, Oier Mees, Stefan Leutenegger</sub><br>
  该工作从人类视频中学习与具身无关的动作、动力学和价值表示，并提出 Dynamics-Guided Action Correction，为机器人失败状态生成并排序纠正动作。在移动操作平台和固定机械臂的七项真实操作任务上，该方法将多个策略骨干的成功率从 40% 提升到 81%。
- **Self-Improving Loops for Visual Robotic Planning** (2026-05-27) · *OpenReview preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://openreview.net/forum?id=HK9OWSMgoq)<br>
  <sub><b>作者:</b> Calvin Luo, Zilai Zeng, Mingxi Jia, Yilun Du, Chen Sun</sub><br>
  SILVR 使用自主产生的轨迹反复更新视觉规划模型(即视频生成模型)，并在未见过的模拟任务和真实机械臂操作上持续提升。
- **RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks** (2026-03-12) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2603.11558) · [Project](https://roboclaw-agibot.github.io/) · [Code](https://github.com/RoboClaw-Robotics/RoboClaw)<br>
  <sub><b>作者:</b> Ruiying Li, Yunlang Zhou, YuYao Zhu, Kylin Chen, Jingyuan Wang, Sukai Wang, Kongtao Hu, Minhui Yu, Bowen Jiang, Zhan Su, Jiayao Ma, Xin He, Yongjian Shen, Yang Yang, Guanghui Ren, Maoqing Yao, Wenhao Wang, Yao Mu</sub><br>
  RoboClaw 在同一 VLM 控制器下统一数据采集、策略学习与部署，并通过成对的正向和逆向行为实现自复位的在策略采集及真实机器人上的迭代策略改进。
- **VLAW: Iterative Co-Improvement of Vision-Language-Action Policy and World Model** (2026-02-12) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2602.12063) · [Project](https://sites.google.com/view/vla-w)<br>
  <sub><b>作者:</b> Yanjiang Guo, Tony Lee, Lucy Xiaoyang Shi, Jianyu Chen, Percy Liang, Chelsea Finn</sub><br>
  VLAW 交替使用真实机器人 Rollout 改进动作条件视频世界模型，再用该世界模型生成的合成 Rollout 改进 VLA 策略。
- **π*0.6: a VLA That Learns From Experience** (2025-11-18) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2511.14759) · [Official](https://www.pi.website/blog/pistar06)<br>
  <sub><b>作者:</b> Physical Intelligence, Ali Amin, Raichelle Aniceto, Ashwin Balakrishna, Kevin Black, Ken Conley, Grace Connors, James Darpinian, Karan Dhabalia, Jared DiCarlo, Danny Driess, Michael Equi, Adnan Esmail, Yunhao Fang, Chelsea Finn, Catherine Glossop, Thomas Godden, Ivan Goryachev, Lachy Groom, Hunter Hancock, Karol Hausman, Gashon Hussein, Brian Ichter, Szymon Jakubczak, Rowan Jen, Tim Jones, Ben Katz, Liyiming Ke, Chandra Kuchi, Marinda Lamb, Devin LeBlanc, Sergey Levine, Adrian Li-Bell, Yao Lu, Vishnu Mano, Mohith Mothukuri, Suraj Nair, Karl Pertsch, Allen Z. Ren, Charvi Sharma, Lucy Xiaoyang Shi, Laura Smith, Jost Tobias Springenberg, Kyle Stachowicz, Will Stoeckle, Alex Swerdlow, James Tanner, Marcel Torne, Quan Vuong, Anna Walling, Haohuan Wang, Blake Williams, Sukwon Yoo, Lili Yu, Ury Zhilinsky, Zhiyuan Zhou</sub><br>
  RECAP 通过多轮真实机器人执行、奖励反馈与纠正性干预，持续改进模型在长时程操作任务上的表现。它将“示范→纠错→练习”的三阶段学习过程工程化，结合离线 RL 预训练与在线 RL 微调、稀疏奖励与人类远程纠偏，并从失败数据中学习。
- **Self-Improving Embodied Foundation Models** (2025-09-18) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2509.15155) · [Project](https://self-improving-efms.github.io/)<br>
  <sub><b>作者:</b> Seyed Kamyar Seyed Ghasemipour, Ayzaan Wahid, Jonathan Tompson, Pannag Sanketi, Igor Mordatch</sub><br>
  该两阶段后训练方案从预训练具身基础模型中提取奖励(预测还需多少步到目标作为reward，基础模型自己派生奖励，不需要手工奖励工程)与成功检测能力，使机器人集群能够自主练习并获得新技能。
- **RoboCat: A Self-Improving Generalist Agent for Robotic Manipulation** (2023-06-20) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2306.11706) · [Official](https://deepmind.google/blog/robocat-a-self-improving-robotic-agent)<br>
  <sub><b>作者:</b> Konstantinos Bousmalis, Giulia Vezzani, Dushyant Rao, Coline Devin, Alex X. Lee, Maria Bauza, Todor Davchev, Yuxiang Zhou, Agrim Gupta, Akhil Raju, Antoine Laurens, Claudio Fantacci, Valentin Dalibard, Martina Zambelli, Murilo Martins, Rugile Pevceviciute, Michiel Blokzijl, Misha Denil, Nathan Batchelor, Thomas Lampe, Emilio Parisotto, Konrad Żołna, Scott Reed, Sergio Gómez Colmenarejo, Jon Scholz, Abbas Abdolmaleki, Oliver Groth, Jean-Baptiste Regli, Oleg Sushkov, Tom Rothörl, José Enrique Chen, Yusuf Aytar, Dave Barker, Joy Ortiz, Martin Riedmiller, Jost Tobias Springenberg, Raia Hadsell, Francesco Nori, Nicolas Heess</sub><br>
  RoboCat 能适应新的机械臂与任务，自主生成额外练习轨迹，并将这些数据纳入后续通用模型训练。
- **Self-Improving Robots: End-to-End Autonomous Visuomotor Reinforcement Learning** (2023-03-02) · *CoRL 2023* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2303.01488) · [Project](https://architsharma97.github.io/self-improving-robots/)<br>
  <sub><b>作者:</b> Archit Sharma, Ahmed M. Ahmed, Rehaan Ahmad, Chelsea Finn</sub><br>
  MEDAL++ 通过同时学习任务执行与环境复位，让真实机器人自主练习操作任务，并在极少持续监督下显著超过行为克隆。

<a id="memory-knowledge"></a>

#### 🗃️ 记忆与知识

_收录所学知识的持久存储、修订、巩固与检索；依据智能体记住并复用的内容如何变化进行分类。_

- **Self-Shot In-Context Learning for Robot-Use Agents** (2026-12-12) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.20074) · [Project](https://ai-nuts.github.io/self-shot/) · [Code](https://github.com/ai-nuts/self-shot-code)<br>
  <sub><b>作者:</b> Qihao Zhao, Zeyang Guan, Yangyu Huang, Yalun Dai, Lingao Xiao, Rui Gong, Haozhe Du, Xuehui Yu, Hao Li, Yunqi Cao, Luming Zhan, Ye Lu, Haowen Bai, Scarlett Li, Kim-Hui Yap</sub><br>
  Self-Shot 从执行轨迹中找出成功的夹爪交互片段，即使整个回合失败也能留下示范。后续尝试可以更新或淘汰这些示范，模型权重保持固定。在 42 项 RoboDojo 仿真任务上，计入最初尚无示范的尝试后，平均进度分从 40.9 升至 53.8。
- **WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception** (2026-11-30) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.41697) · [Project](https://ytydt-reuz.github.io/WB-RSI-Website/)<br>
  <sub><b>作者:</b> Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao, Boshi Zhang, Fenghua Zhang, Yuhang Ming, Haozhen Chi, Dibo Hou, Xiaojin Huang, Qiaojun Yu</sub><br>
  WB-RSI 固定模型权重，把验证过的恢复动作、预防失败的规则和技能留给下一轮部署。在仿真中，多轮积累提高了完成率，也减少了模型调用。另在宇树 G1 真机上，完整系统在五项任务中的平均成功率为 90%。
- **ME-Brain-1.0: Memory, Cognition and Action for Evolving Embodied Intelligence** (2026-09-21) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.24271)<br>
  <sub><b>作者:</b> Wei He, Hengtao Li, Chenfeng Wang, Zhongrui Yu, Xuhan Zhu, Maokui He, Zide Liu, Xiyue Zhang, Xianwei Mao, Chunpeng Zhou, Jia Shi, Yanze Xin, Jingwen Li, Jingxie Zheng, Sijie Zeng, Fan Lu, Zeyu Zhang, Shuai Guo, Hengxuan Zhang, Pengfei Yu, Yu Liu, Kun Zhan, Yan Xie</sub><br>
  ME-Brain 将经验获取、分层记忆巩固、技能抽象和动作执行连接成无需重新训练模型的持续适应闭环。论文报告了 RoboMME、RoboDojo 结果，并在 Piper 双臂真机上评测六项操作任务；但真机基准没有单独隔离在线演化带来的增益。
- **Safe Task Planning with Long-Term Graph Memory for Embodied Agents** (2026-09-08) · *CoRL 2026* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.08444) · [Project](https://sites.google.com/view/safemem)<br>
  <sub><b>作者:</b> Siyuan Li, Taiyan Lang, Aoqi Yan, Jia Yu, Feifan Liu, Yihan Du, Yu Zheng, Xun Wang, Peng Liu</sub><br>
  SafeMem 持续构建动态环境的长期语义图记忆，并以 LLM 风险预测器评估候选动作，在发现危险时触发保守式重规划并给出解释。论文在 IS-Bench 和真实机器人平台上报告了更安全的任务规划结果。
- **Don't Drop the BATON: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory** (2026-08-17) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2608.16889)<br>
  <sub><b>作者:</b> Bingxin Xu, Yuzhang Shang, Emilio Ferrara</sub><br>
  BATON 冻结 VLA 参数，通过智能体式测试时探索获得可复用的子任务方案，并写入具备转移感知能力的语言记忆。调用验证、交接状态恢复和前瞻式策略选择，使其无需更新参数即可在 RoboMemArena 上更可靠地组合长时程任务。
- **When Robots Do the Chores: A Benchmark and Agent for Long-Horizon Household Task Execution** (2026-05-14) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2605.14504)<br>
  <sub><b>作者:</b> Zilin Zhu, Longteng Guo, Yanghong Mei, Bowen Pang, Zongxun Zhang, Xingjian He, Ruyi Ji, Jing Liu</sub><br>
  LongAct 以自由形式的家务任务评估规划层自主性；HoloMind 则结合 DAG 规划器、多模态空间记忆、情景经验复用和全局 Critic 进行反思式监督。
- **ABot-Claw: A Foundation for Persistent, Cooperative, and Self-Evolving Robotic Agents** (2026-04-11) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2604.10096) · [Code](https://github.com/amap-cvlab/ABot-Claw)<br>
  <sub><b>作者:</b> Dongjie Huo, Haoyun Liu, Guoqing Liu, Dekang Qi, Zhiming Sun, Maoguo Gao, Jianxin He, Yandan Yang, Xinyuan Chang, Feng Xiong, Xing Wei, Zhiheng Ma, Mu Xu</sub><br>
  ABot-Claw 为智能体运行时加入能力驱动的多机器人调度、跨具身多模态记忆和基于 Critic 的反馈，以在真实环境中进行在线进度评估、纠错与重新规划。

<a id="skills-behaviors"></a>

#### 🧰 技能与行为

_收录技能或行为的获取、精炼、组合与复用；依据智能体可执行能力库的变化进行分类。_

- **RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation** (2026-12-15) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.24939)<br>
  <sub><b>作者:</b> Jixin Yan, Simon Sinong Zhan, Yiyan Peng, Feishi Wang, Changhe Chen, Xiangyu Shi, Philip Wang, Ruohan Zhang, Manling Li, Qi Zhu</sub><br>
  RehearseBot 在场景的仿真副本中预演程序，根据反馈修复后再执行。在八项长时序仿真任务上，完整系统成功率为 75%，最强对照为 40%。论文设计了可跨回合保留修复方案的技能库，但明确说明尚未评估技能复用。L1 对应实验验证的回合内适应。
- **ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree** (2026-12-15) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.24235)<br>
  <sub><b>作者:</b> Mu Huang, Yubin Hu, Liangjun Xing, Kerui Ren, Tao Lu, Bo Dai, Yinghao Xu</sub><br>
  ARISE 从轨迹中定位操作失败的阶段，修订该阶段跨任务共享的技能说明，验证后保留。离线更新三轮后，冻结策略在 RoboTwin 2.0 Hard 上的成功率提升了 17.4 个百分点。作者还在 Franka FR3 真机上测试了技能树迁移。
- **SteeringRSI: Self-Improving Steering for Persistent Deployment of Generalist Robot Policies** (2026-12-05) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.08756) · [Project](https://rip4kobe.github.io/SteeringRSI/)<br>
  <sub><b>作者:</b> Zhuo Li, Zheng Sun, Dijia Zhan, Zhihao Li, Yiming Chen, Dianxi Li, Zhipeng Dong, Fei Chen</sub><br>
  SteeringRSI 固定底层策略，从部署经验中学习如何筛选和修正动作，并将有效方法存入技能库。作者以空技能库作对照。在两种真机平台上，从仿真继承的技能都提高了两项测试任务的零样本成功率。
- **ReSkill: Selective Self-Improvement for Robot Manipulation** (2026-11-07) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.10510)<br>
  <sub><b>作者:</b> Zheng Sun, Zhihao Li, Zhuo Li, Wenrui Liu, Xin Wang, Fei Chen</sub><br>
  ReSkill 从操作记录中定位出错的技能或交接步骤，再用完整任务检验修复效果。部署时策略直接调用保留的技能，在八项真机任务的 80 次试验中成功 62 次。
- **Compile Once, Run Cheap: Frozen, Portable Skills for Embodied Agents, and What Recursive Self-Improvement Adds** (2026-10-18) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2610.25114) · [Code](https://github.com/Orillusion/embodied-skill-rsi)<br>
  <sub><b>作者:</b> Jingwen Bai, Guochao Bai, Canbo Zhang, Shuangqi Li, Minchao Hu, Weichun Huang, Shuang Liu</sub><br>
  Skill-RSI 用离线编码智能体在 RoboTwin 2.0 仿真中编写、测试和修复机器人操作技能，再冻结技能进行留出布局评测和低成本复用。七项任务中有四项产出七个冻结技能；在八组配对实验中，继承旧版本的修复优于从头重写。作者的对照表明优势主要来自版本继承，开发反馈带来的额外增益证据有限，因此归为持久技能改进，而非已证实的元改进。仓库公开代码、实验账本和技能；实验仅在仿真中进行。
- **Skill-Space Shooting for Autonomous Robot Policy Improvement** (2026-09-29) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2609.38178) · [Project](https://skill-space-shooting.github.io/)<br>
  <sub><b>作者:</b> Zihang Rui, Renhao Wang, Haoxu Huang, Yang Gao</sub><br>
  Skill-Space Shooting 借助基础模型在可复用短技能空间探索纠错动作，再把真机成功试验转化为策略训练信号。论文报告了反复的自主策略改进和跨任务技能共享；项目视频采用纯策略评测，以区分已学得改进与在线修复辅助。
- **ASPIRE: Agentic /Skills Discovery for Robotics** (2026-06-30) · *arXiv preprint* · `L3 Recursive` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2607.00272) · [Project](https://research.nvidia.com/labs/gear/aspire/) · [Code](https://github.com/NVlabs/ASPIRE)<br>
  <sub><b>作者:</b> Runyu Lu, Yubo Wu, Ethan Kou, Letian Fu, Wenli Xiao, Ajay Mandlekar, Yinzhen Xu, Guanya Shi, Ken Goldberg, Ang Chen, Mosharaf Chowdhury, Yuke Zhu, Linxi "Jim" Fan, Guanzhi Wang</sub><br>
  ASPIRE 自主编写、执行、诊断、修复并验证 Code-as-Policy 机器人程序，再将成功修复提炼进持续扩展的技能库，以增强后续任务。其进化搜索探索多样化的任务序列与程序，并在 LIBERO-Pro、Robosuite、BEHAVIOR-1K 和 YAM 双臂真机上展示了持久技能复用、零样本迁移及跨具身 Sim-to-Real 迁移。
- **EmbodiSkill: Skill-Aware Reflection for Self-Evolving Embodied Agents** (2026-05-11) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2605.10332) · [Code](https://github.com/air-embodied-brain/EmbodiSkill)<br>
  <sub><b>作者:</b> Ruofei Ju, Xinrui Wang, Xin Ding, Yifan Yang, Hao Wu, Shiqi Jiang, Qianxi Zhang, Hao Wen, Xiangyu Li, Weijun Wang, Kun Li, Yunxin Liu, Haipeng Dai, Wei Wang, Ting Cao</sub><br>
  EmbodiSkill 通过轨迹反思区分技能指导缺陷与执行失误，并围绕冻结模型持续修订可复用的程序性技能。Simulation, no real machine
- **Lifelong Robot Library Learning: Bootstrapping Composable and Generalizable Skills for Embodied Control with Language Models** (2024-06-26) · *ICRA 2024* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2406.18746) · [Project](https://gtziafas.github.io/LRLL_project)<br>
  <sub><b>作者:</b> Georgios Tziafas, Hamidreza Kasaei</sub><br>
  LRLL 通过自主提出任务、在记忆中保存经验并将成功经验提炼为可复用skill策略，持续扩展可组合的机器人技能库。LRLL 不做梯度更新，目标就是把'固定技能库 + 手工提示'的范式，升级成一个会自己长大、自己总结技能的终身学习循环，整个学习过程靠LLM写代码 + 记忆检索 + 经验蒸馏来完成。
- **Voyager: An Open-Ended Embodied Agent with Large Language Models** (2023-05-25) · *TMLR 2024* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2305.16291) · [Project](https://voyager.minedojo.org/)<br>
  <sub><b>作者:</b> Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke Zhu, Linxi Fan, Anima Anandkumar</sub><br>
  Voyager 在 Minecraft 中自主提出任务、根据环境反馈改进可执行技能，并在持续探索中积累可复用的代码技能库。

<a id="harness-system"></a>

#### 🛠️ Harness 与系统

_收录可变的中间件、工具、上下文、编排与运行时基础设施；当改进对象是智能体外部系统时归入此类。_

- **Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot** (2026-12-11) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.18668) · [Project](https://thinkercosmos.ubtrobot.com/thinker-rsi/)<br>
  <sub><b>作者:</b> Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo, Zihao Mao, Baiyu Pan, Xiao Ren, Jiyuan Wang, Yiming Wang, Xiongwei Zhao, Yu Zheng</sub><br>
  Thinker-RSI 利用执行记录修订技能选择与失败恢复策略，另用执行反馈改进底层策略。实验覆盖仿真与优必选人形机器人，论文区分了技能调度和动作执行两个改进对象。
- **LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints** (2026-12-10) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.16642) · [Project](https://loopmaster.ai/loopros/?lang=en)<br>
  <sub><b>作者:</b> Meilin Suo, Jun Xie, Junliang Zhang, Huanxu Lin, Yangguang Sun, Zechen Bai, XiaoGuang Ma</sub><br>
  LoopROS 把验证过的运动修正和任务规则留给后续回合，并在执行中分段调整轨迹。作者报告 RoboDojo 成功率为 80.33%，另在三项双臂真机任务上各完成了十次成功试验。
- **R²SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents** (2026-12-07) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.11024) · [Project](https://r2si.worldscape.io/) · [Code](https://github.com/manifoldai-research/R2SI)<br>
  <sub><b>作者:</b> Honglin Zhang, Xvyuan Liu, Zhaolu Wang, Wentao Jiang, Zhiheng Zheng, Yuwei Du, Chunjia Zhu, Zinuo Zhang, Changxi Wen, Shengyuan Wang, Xiaoqian Qi, Xin Jin, Zhaokun Yue, Haisheng Su, Wei Wu, Fengli Xu, Chen Gao, Yong Li</sub><br>
  R²SI 根据执行轨迹修订跨任务共享的指令、Python 工具和运行设置，模型权重保持固定。在未参与修订和版本选择的八项任务上，成功率为 60%。另一组迁移实验使用仿真 Panda 机械臂，十项 RoboCasa365 任务的成功率从 62% 升至 72%。
- **Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work** (2026-12-04) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2612.06958)<br>
  <sub><b>作者:</b> JianHeng Song, Mingjie Pan, Yue Zhou, Sukai Wang, Runkun Ju, Xiaowei Cai, Shijie Wu, Shaowei Li, Long Zhang, Youlun Peng, Wangzheng Wang, JiangHan, Yifei Wei, Xiaoya Lu, Sen Chen, Zonghua Chen, Xindong He, Maoqing Yao, Guanghui Ren</sub><br>
  Genie Master-Harness 在 RoboDojo 中根据执行记录修改任务方案，重新运行，并保留经验证的修改。在六项真机任务上，完整系统平均成功率为 78.67%，对照系统为 38.83%。这组真机数字衡量整套系统，持久保留修改的单独贡献仍需区分。
- **Grounded Recursive Self-Improvement of Robot Agents** (2026-11-29) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.39595)<br>
  <sub><b>作者:</b> Zhanjiang Yang, Xinan Xu</sub><br>
  仿真六轴机械臂根据自身测量结果修改操作指令，用配对试验决定是否保留。在相同请求预算下，新版指令在 99 个留出回合中多完成了 18 至 42 个。作者还修改了产生新版指令的流程，但多次独立运行未能确认该流程具有稳定优势。
- **RoboEvo²: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution** (2026-11-25) · *arXiv preprint* · `L3 Recursive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.34675) · [Project](https://kaiknower.github.io/RoboEvo2/) · [Code](https://github.com/kaiknower/RoboEvo2)<br>
  <sub><b>作者:</b> Chenzhi Liu, Jiehong Lin, Wei Huang, Xuzhao Huang, Haoyuan Li, Yang Zhang, Junchao Huang, Chenyeyang Cai, Bo Wang, Kazuhiro Kosuge, Zhongrui Wang, Xiaojuan Qi</sub><br>
  RoboEvo² 会修改为下一版策略寻找纠错训练样本的 Harness。在 LIBERO-PRO 的三轮消融中，其独立策略相对固定 Harness 对照的成功率优势依次为 9.8、14.3 和 18.7 个百分点。L3 依据是仿真中生成训练反馈的环节变得更有效。G1-D 真机实验使用迁移后固定的 Harness。实现代码已公开，许可证尚未核实。
- **MetaAct: Self-Evolving Executable Action Constraints for Embodied Language Agents** (2026-11-16) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.20655) · [Code](https://github.com/BaiCubed/MetaAct)<br>
  <sub><b>作者:</b> Jiaxing Zhao, Hanwen Wang, Di Liu, Shaoteng Liu, Jing-Ran Su, Yanheng Li, Qian Zha, Jiaxi Li, Hongbin Xie, Haoran Zhang, Xuan Song, Haoxuan Che</sub><br>
  MetaAct 将执行反馈写成可复用的规则，在动作前提尚未满足时阻止执行，并用历史轨迹回放检验新规则。评测采用 ALFWorld、ScienceWorld 等文本交互环境。作者报告 ScienceWorld 中的违规率从 70% 降至 0%。
- **TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents** (2026-10-30) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2610.41216) · [Project](https://garfield-kh.github.io/TinyAstral/) · [Code](https://github.com/Garfield-kh/TinyAstral) · [Weights](https://huggingface.co/kehong/TinyAstral-weights) · [Data](https://huggingface.co/datasets/kehong/TinyAstral-SFT)<br>
  <sub><b>作者:</b> Kehong Gong, Xiaoxu Zheng, Guanli Hou, Seunghun Lee, Mengqi Guo, Runjia Tan, Zhengyu Wen, Qi Wang, Xiaoyu He, Mingyuan Zhang, Michael Bi Mi</sub><br>
  TinyAstral 先通过配对测试筛选对冻结教师模型的机器人 Harness 修订，再把轨迹和失败恢复行为蒸馏到使用同一 Harness 的 4B 学生模型。作者报告 RoboTwin 中教师模型成功率从 33.4% 升至 63.6%、学生模型达到 62.8%，并展示 SO-ARM101 闭环运行；真机演示本身并不等于真机自主改进的证据。
- **VISTA: Active Exploration for Self-Improvement in Embodied Agents** (2026-10-26) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2610.35051) · [Project](https://agenticei.github.io/VISTA-page/) · [Code](https://github.com/AgenticEI/VISTA)<br>
  <sub><b>作者:</b> Zhang Zhang, Shengjun Zhang, Simin Huang, Min Chen, Chong Xia, Xin Fei, Yueqi Duan</sub><br>
  VISTA 让元智能体主动在仿真中探查失败、修改可执行机器人 Harness，并将评测版本及证据保存在 Harness 图中。论文报告 LIBERO-Pro、RoboCasa 和 RoboTwin 上的提升；Apache-2.0 代码目前提供 LIBERO-Pro 实现，其他环境的集成尚待发布。
- **RoboDoctor: Training-Free Recursive Self-Improvement for Robot Policies** (2026-10-26) · *arXiv preprint* · `L1 Adaptive` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2610.35604) · [Project](https://robodoctor-rsi.github.io/) · [Code](https://github.com/THUSI-Lab/RoboDoctor)<br>
  <sub><b>作者:</b> Heyang Yu, Haomin Li, Sihang Li, Jixin Yan, Shiyun Peng, Wanqi Zhong, Tianyu Xin, Yuan Yao, Xiaoyu Tian, Yiming Li</sub><br>
  RoboDoctor 在模型权重固定的条件下，通过诊断、有限干预和操作修订调整机器人策略的执行，并记录经验供后续复用。作者报告了 54 项 RoboDojo-Sim 任务的结果，但也明确指出尚未用对照实验单独证实跨回合经验收益，因此暂保守标为 L1。
- **The Trinity: Capability-Driven Recursive Self-Improvement for Multimodal Agents** (2026-10-26) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2610.36077)<br>
  <sub><b>作者:</b> Weidong Tang, Ruiheng Wang, Jingxuan Zhang, Hexin Wang, Haoyuan Chen, Zhengfeiyang Zhang, Yixing Ma, Zichen Jiang, Ziyu Guo, Haodong Li, Zhengbo Jiao, Zhiqing Cui, Xinxiang Yin, Shuo Liang, Zhenglin Wan, Hongzhan Lin, Wangbo Zhao, Kaipeng Zhang, Pengfei Zhou, Odin Zhang, Yang You</sub><br>
  The Trinity 将可验证的环境生成与按能力组织的持久 Harness 修订结合，并在异构多模态任务上测试迁移，其中包含两项真实具身任务。主要证据覆盖大量非机器人基准，因此具身部分的证据范围小于总体提升；论文未单独证实改进器自身变强。
- **SenseNova-RoboRSI: Recursive Self-Improvement for Embodied Agents** (2026-10-22) · *Open-source system release* · `L2 Self-Improving` `system` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Code](https://github.com/OpenSenseNova/SenseNova-RoboRSI) · [Weights](https://huggingface.co/sensenova/sensenova-roborsi-27b-preview)<br>
  <sub><b>作者:</b> Hanming Deng, Zhongang Cai, Haiwen Diao, Zhi Hou, Zhonghua Wu, Qingyi Tao, SenseNova RoboRSI Team</sub><br>
  SenseNova-RoboRSI 公开 Apache-2.0 运行框架，利用执行轨迹和反馈测试 Harness 修订，并提供基于已验证交互经验训练的预览模型权重。10 月 22 日更新提供 RoboCasa365 Target50 代码与指南，并称模型已用于仿真和真机；完整技术报告尚待发布。现有基准对比由项目方报告，各改进组件的独立贡献仍待进一步核验。
- **Learning to Compose: Recursive Self-Improvement of Shared Executable Stacks for Zero-Shot Long-Horizon Robot Manipulation** (2026-10-17) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2610.24464) · [Project](https://cocacola-lab.github.io/Recursia-website/) · [Code](https://github.com/cocacola-lab/Recursia)<br>
  <sub><b>作者:</b> Yangzhi Chen, Feiran Liu, Zishuo Wang, Zijian Jin, Xin Zhu, Lecheng Ruan, Wenjuan Han</sub><br>
  Recursia 根据执行轨迹修复机器人工具、技能、契约、交接和验证器组成的共享可执行栈，将通过验证的版本冻结并复用于新任务组合。论文在 LIBERO-Pro Long 仿真和 Franka FR3 真机上评测，分别报告相对 ASPIRE 和技能文档基线的提升。Apache-2.0 仓库目前已提供真机实现，仿真代码尚待发布。
- **Harness^2: Recursive Agent Harnessing for an Open World** (2026-10-09) · *arXiv preprint* · `N/A Digital Reference` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Digital-only](https://img.shields.io/badge/Digital--only-6e7781?style=flat-square). [Paper](https://arxiv.org/abs/2610.14224) · [Code](https://github.com/google-research/harness2)<br>
  <sub><b>作者:</b> Ruiyao Xu, Yanfei Chen, Zhongying CuiZhu, Bhavana Dalvi Mishra, Yifei Ming, Han Yu, Rujun Han, Chen-Yu Lee, Tomas Pfister</sub><br>
  Harness² 将任务级 Harness 修改与从既往修改学习的持久改进 Harness 结合起来。作者评测的是办公、职业工作及法律智能体基准，并非机器人。双层递归设计可供具身 Harness 参考，但不据此赋予具身 RSI 等级。
- **Self-Evolving Coding Agents: From Digital Programs to Physical-World Intelligence** (2026-09-28) · *arXiv technical report* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.35432) · [Repository](https://github.com/HexaFuture/PhysicalCoding)<br>
  <sub><b>作者:</b> Hongcheng Gao, Jingjing Zhou, Zelin Zheng, Shijia Ge, Jay Zhu, Yazhe Wang, Jianshu Zeng, Xuan Shangguan, Di Wu, Lingyu He, Zhiqi Jia, Sihang Wu, Xiao He</sub><br>
  Physical Coding 用 Code as World 表示任务状态，用 Code as Policy 组织可执行的规划、验证和恢复。HexaAnything 将已验证轨迹用于 Harness、工具及初步数据到模型的更新；报告在 RoboCasa365、仿真物理实验室和 AgileX 双臂真机上评测。现有证据支持部分持久改进，模型与硬件的自主协同演化仍属未来工作；公开仓库目前提供报告和素材，未发布实现代码。
- **RoboFoundry: System-as-Policy Evolution for Self-Learning Embodied Agents** (2026-09-26) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.32862) · [Project](https://jingsongliang.com/robofoundry/) · [Repository](https://github.com/robofoundry2026/RoboFoundry)<br>
  <sub><b>作者:</b> Jingsong Liang, Shuhao Liao, Shizhe Zhang, Diyuan Hou, Yuxin Cai, Xinjian Deng, Chengyang He, Wenhui Huang, Runjia Tan, Zhidong Wang, Lan Yu, Xuesong Tian, Guillaume Sartoretti, Jie Luo, Yao Mu, Wenjun Wu, Wanhua Li, Chen Lv</sub><br>
  RoboFoundry 把上下文管理、持久记忆与分层技能作为可演化的系统策略，先验证任务级变更，再将反复有效的改进提升到通用系统。论文在 EmbodiedBench、RoboMemArena、LIBERO-PRO 和真机上评测；其公开仓库目前仍把代码发布列为待办，因此不将实现标成开源。
- **HarnessPAI: An Evolving Harness for Physical AI** (2026-09-24) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.29166) · [Project](https://darwin-agent.github.io/HarnessPAI/) · [Repository](https://github.com/Darwin-Agent/HarnessPAI)<br>
  <sub><b>作者:</b> Xin Wang, Wenhao Wu, Menghao Zhang, Zhi Wang, Kun Shao, Jian Luan, Yang Li, Qing Li, Shangding Gu, Huichi Zhou, Shuqing Shi, Fei Ni, Shuo Lu, Weicheng Meng, Kang Li, Jin Wu, Kang Zhao, Shangmin Guo, Gen Li, Yongqiang Tang, Zhizhong Zhang, Yuan Xie, Heng Qu</sub><br>
  HarnessPAI 在单次执行中固定可运行任务程序，并利用跨次执行反馈修订程序、沉淀失败修复经验。在七类仿真设置中，论文报告 LIBERO-PRO 相对 pi0.5 提升 61.6 个百分点、RoboCasa 原子任务相对 WorldDreamer 提升 27.2 个百分点；其公开仓库目前是文档，并未发布实现代码。
- **AdaHVLA: Adaptive Harnesses for Long-Horizon Vision-Language-Action Execution** (2026-09-24) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.29204)<br>
  <sub><b>作者:</b> Junyi Tang, Jie Peng, Zezhen Ding, Yuan Shen, Tianlong Chen</sub><br>
  AdaHVLA 以分工代理分别分析证据、修订代码式 harness、评估行为，并跨次执行保存假设、修订与效果关系图。论文报告了 NaVILA-LH 和操作策略的仿真增益及真机部署示例；现有证据支持持久 harness 适应，但尚未证明后续适应循环本身变强。
- **RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement** (2026-09-23) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2609.27612)<br>
  <sub><b>作者:</b> Kailin Wang, Haoxiang Jie, Yaoyuan Yan, Zhiyou Heng, Zhaosong Li</sub><br>
  RegenHarness 将规划提案、执行、验证与恢复隔离，并利用任务记录提出带版本的任务模板、路由及恢复规则变更；每次 harness 更新需通过回归检查和发布授权。论文展示了四足机器人的仓库任务，但尚未证明一次修改能提升后续改进循环，因此保守标为 L2。
- **RRSI: Regularized Recursive Self-Improvement of Agent Harnesses** (2026-09-21) · *arXiv preprint* · `N/A Digital Reference` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Digital-only](https://img.shields.io/badge/Digital--only-6e7781?style=flat-square). [Paper](https://arxiv.org/abs/2609.24972) · [Project](https://regularized-rsi.com/) · [Code](https://github.com/google-research/rrsi)<br>
  <sub><b>作者:</b> Peng Xia, Rujun Han, Zifeng Wang, Yanfei Chen, Yufan Zhuang, Yoonho Lee, Chengsong Huang, Han Yu, Zhongying CuiZhu, Yifei Ming, Huaxiu Yao, Burak Gokturk, Tomas Pfister, Chen-Yu Lee</sub><br>
  RRSI 约束编码智能体 Harness 的修改提议与验收：限制一次打包的改动、记录编辑历史、阻止基准泄漏，并剪除噪声性或代价过高的修改。论文在数字环境的编程、办公代理和工程设计基准上报告泛化增益；它可为具身 Harness 演化提供方法借鉴，但不是具身实验，也不据此赋予 L0–L4 等级。
- **EmbodiedSkills: A Unified Framework for Orchestrating, Training, and Deploying VLA Agents** (2026-09-01) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.01281)<br>
  <sub><b>作者:</b> Wei Wang, Wenqiao Zhang, Yutong Lin, Yuqian Yuan, Tianwei Lin, Jinhao Mao, Zhenxuan Fan, Mingjian Gao, Yang Dai, Wentong Li, Zheqi Lv, Zheng Dong, Yingjie Niu, Jiaqi Zhu, Jun Xiao, Chao Li, Yueting Zhuang</sub><br>
  EmbodiedSkills 将每次技能决策视为执行提案：固定的可执行技能接口检查前置条件、约束低层 VLA 执行、验证结果，并记录支持在线适应的结构化轨迹。论文在 RoboTwin 2.0 和 LIBERO 上评测了 Qwen3-VL 与 OpenPI/pi0.5。
- **Physical Agentic AI: An Architecture for Orchestrating a Robot Crew with LLMs** (2026-08-23) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2608.22657)<br>
  <sub><b>作者:</b> Xinyuan Liu, Eren Sadikoglu, Riana Chatterjee, Ransalu Senanayake</sub><br>
  Physical Agentic AI 将不直接驱动执行器的基础模型任务规划器，与确定性的机器人编排器分离；后者在执行前逐项检查类型化机器人技能是否满足能力、状态和工作流约束。Gazebo 无人机—地面车任务及 Unitree G1/Go2 试验表明，逐次调度验证可在故障引发机器人运动前将其阻断。
- **Neurosymbolic Embodied Agents** (2026-08-17) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2608.16794)<br>
  <sub><b>作者:</b> Mohammad Albinhassan, Yuming Feng, Alessandra Russo, Pranava Madhyastha</sub><br>
  该神经符号智能体先借助 VLM 与探索 Harness 获取目标相关谓词和对象绑定，再结合 PDDL 约束解码与蒙特卡洛树搜索生成可执行的长时程计划；无需专项训练，开放的 4B–27B 模型在 VirtualHome 和 ALFWorld 中均达到超过 90% 的成功率。
- **Self-Evolving Embodied Agents via Skill-Harness Evolution** (2026-08-11) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2608.11350)<br>
  <sub><b>作者:</b> Peidong Wang, Zhiming Ma, Ying Chang, Xufang Luo, Xiaocui Yang, Shi Feng, Yuqing Yang, Dongsheng Li</sub><br>
  SHAPER 保持模型参数冻结，利用目标环境中的执行轨迹进化可复用技能以及具身智能体外围的上下文代码 Harness。Simulation, no real machine.
- **ETA: A New Agentic Paradigm for Embodied Tasks** (2026-08-04) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2608.03924) · [Project](https://openmoss.ai/OpenETA/) · [Code](https://github.com/OpenMOSS/OpenETA)<br>
  <sub><b>作者:</b> Yitong Chen, Zezheng Huai, Sixian Li, Yubang Wang, Haozhe Zhang, Yifei Zhang, Hechang Chen, Jingjing Gong, Yu-Gang Jiang, Xipeng Qiu</sub><br>
  ETA 以 Planner—Interface—World 循环组织具身任务，验证执行结果并将交互转化为可复用经验；OpenETA 以可替换规划器、工具、技能、记忆和可回放轨迹实现该范式。
- **You Don't Need To Stay in The Loop: An Agentic Robotics Loop for Robot-Policy Improvement** (2026-08-02) · *arXiv preprint* · `L3 Recursive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2608.07555)<br>
  <sub><b>作者:</b> Hang Yu</sub><br>
  AgenticRobotics 将训练—评估—改进组织为持久、证据门控的事务，并加入基于提交的恢复、工具质量测量与可审计晋级，使机器人策略改进循环无需操作者持续值守。
- **Cortex: A Bidirectionally Aligned Embodied Agent Framework for Long-horizon Manipulation** (2026-07-06) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2607.05377) · [Project](https://steinate.github.io/Cortex/) · [Code](https://github.com/InternRobotics/Cortex)<br>
  <sub><b>作者:</b> Jiaqi Peng, Xiqian Yu, Delin Feng, Yuqiang Yang, Wenzhe Cai, Jing Xiong, Ganlin Yang, Jinliang Zheng, Jiafei Cao, Xueyuan Wei, Jiangmiao Pang, Yuan Shen, Tai Wang</sub><br>
  Cortex 通过 32 个规范技能原语、事件均衡训练数据、语义记忆与闭环验证，对齐高层 VLM 规划器和低层 VLA，以完成长时程操作任务。
- **ENPIRE: Agentic Robot Policy Self-Improvement in the Real World** (2026-06-18) · *arXiv preprint* · `L3 Recursive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2606.19980) · [Project](https://research.nvidia.com/labs/gear/enpire/)<br>
  <sub><b>作者:</b> Wenli Xiao, Jia Xie, Tonghe Zhang, Haotian Lin, Letian "Max" Fu, Haoru Xue, Jalen Lu, Yi Yang, Cunxi Dai, Zi Wang, Jimmy Wu, Guanzhi Wang, S. Shankar Sastry, Ken Goldberg, Linxi "Jim" Fan, Yuke Zhu, Guanya Shi</sub><br>
  ENPIRE 为编码智能体提供可重复的物理反馈循环，覆盖自动复位、验证、运行、策略改进，以及跨单机与机器人集群的训练基础设施和算法代码演化。
- **Harness Engineering for Physical AI: Robot Middleware Is the Harness Layer** (2026-06-08) · *arXiv preprint* · `L1 Adaptive` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2606.09416) · [PDF](https://arxiv.org/pdf/2606.09416) · [Zhihu Commentary](https://zhuanlan.zhihu.com/p/2049821645158756713)<br>
  <sub><b>作者:</b> Sanghoon Lee, Jiyeong Chae, Kyung-Joon Park</sub><br>
  这篇立场论文主张将机器人中间件升级为 Physical AI 的 Harness 层，在控制、计算和通信层面实施投影、隔离与迁移。 (position paper)
- **ROSClaw: An OpenClaw ROS 2 Framework for Agentic Robot Control and Interaction** (2026-03-27) · *arXiv preprint* · `L1 Adaptive` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2603.26997) · [Code](https://github.com/ros-claw/rosclaw)<br>
  <sub><b>作者:</b> Irvin Steve Cardenas, Marcus Anthony Arnett, Natalie Catherine Yeo, Lucky Sah, Jong-Hoon Kim</sub><br>
  ROSClaw 通过动态能力发现、观测归一化、执行前安全验证与审计日志，将模型无关的智能体运行时接入 ROS 2，并在三类真实机器人平台上评估执行层。
- **CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation** (2026-03-23) · *ICML 2026* · `L2 Self-Improving` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2603.22435) · [Project](https://capgym.github.io/) · [Code](https://github.com/capgym/cap-x)<br>
  <sub><b>作者:</b> Letian Fu, Justin Yu, Karim El-Refai, Ethan Kou, Haoru Xue, Huang Huang, Wenli Xiao, Guanzhi Wang, Dantong Niu, Fei-Fei Li, Guanya Shi, Jiajun Wu, Shankar Sastry, Yuke Zhu, Ken Goldberg, Linxi "Jim" Fan</sub><br>
  CaP-X 以 CaP-Gym 和 CaP-Bench 系统评测 Code-as-Policy 智能体，通过 CaP-Agent0 利用执行反馈与自动合成技能进行免训练改进，并以 CaP-RL 实现可从仿真迁移到真机的持久强化学习更新。
- **PhyAgentOS: A Session-Centered Runtime for Embodied Intelligence** (2026-03-12) · *Open-source project* · `L1 Adaptive` `system` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Code](https://github.com/PhyAgentOS-dev/PhyAgentOS) · [Project](https://phy-agent-os.net/)<br>
  <sub><b>作者:</b> Sun Yat-sen University HCP Lab, Peng Cheng Laboratory, X-Era Lab</sub><br>
  PhyAgentOS 是一个开源具身智能体 Harness，通过认知—物理解耦和 Session-Centered Runtime，提供目标与策略适配器、验证与恢复、可审计工作区协议、安全检查及仿真到真机部署。

<a id="embodiment"></a>

#### 🦾 具身适应

_收录形态、传感器、执行器或控制接口的适应；依据智能体物理形态或具身耦合的持久变化进行分类。_

- **Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware** (2026-11-29) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.39816)<br>
  <sub><b>作者:</b> Yida Yang, Ao Zhou, Wei He, Guang Chen</sub><br>
  HardwareRSI 根据操作失败的反馈重新设计机构或传感器，再次尝试任务。在 HardwareRSI-Bench 的 36 项仿真任务中，系统完成了 33 项，其中 30 项在改造硬件后才成功。另一次真机实验中，机器人第一次没能提起箱子，系统据此设计夹爪套，装上后成功提起。

<a id="lifelong-collective-evolution"></a>

### 🌱 终身与集体进化

_收录跨时间、任务、机器人或智能体的能力积累；依据长期保持、迁移、群体学习或集体进化进行分类。_

- **InstAgent: A Recursively Self-Improving Agent Operating System for Heterogeneous Robot Collaboration** (2026-10-16) · *arXiv preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2610.23098)<br>
  <sub><b>作者:</b> Haoyang Luo, Junhao Qin, Jingyan Cao, Yi Huang, Guangjie Yang, Xiaoyu Chen, Haotao Lu, Tianxiang Gui, Ye Shi, Jingya Wang</sub><br>
  InstAgent 用行为树表示异构机器人协作，根据执行反馈修订协作程序，并保存成功版本以供后续任务复用。作者在 20 项真实多机器人任务上报告成功率、首次完成率与效率提升。论文展示了持久修订，尚未证明更高层的改进机制自我增强。
- **Recursive Self-Improvement through Multi-Agent Self-Supervision** (2026-10-08) · *arXiv preprint* · `N/A Digital Reference` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Digital-only](https://img.shields.io/badge/Digital--only-6e7781?style=flat-square). [Paper](https://arxiv.org/abs/2610.12176) · [Project](https://pub.sakana.ai/mass/) · [Repository](https://github.com/SakanaAI/mass)<br>
  <sub><b>作者:</b> Hyunin Lee, Jinglue Xu, Jeffrey Seely, Donghyun Lee, Somayeh Sojoudi, Matei Zaharia, Yujin Tang</sub><br>
  MASS 交替进行多智能体工作流搜索和基于自生成轨迹的模型微调，在开放式数字任务基准上报告两轮改进。它可供集体自监督研究借鉴，但没有机器人执行或具身 RSI 证据。公开仓库有代码，本次未核实其许可证。
- **Hyperagents** (2026-03-19) · *arXiv preprint* · `L3 Recursive` `paper` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2603.19461) · [Code](https://github.com/facebookresearch/Hyperagents)<br>
  <sub><b>作者:</b> Jenny Zhang, Bingchen Zhao, Wannan Yang, Jakob Foerster, Jeff Clune, Minqi Jiang, Sam Devlin, Tatiana Shavrina</sub><br>
  DGM-Hyperagents 将任务智能体与可编辑的元智能体统一起来，使产生后续修改的机制本身也能进化。8 月 24 日版手稿报告了可跨运行累积、并在编程、论文评审、机器人奖励设计与数学评分之间迁移的持久记忆和性能跟踪改进；其中机器人相关证据来自仿真奖励设计，而非真机控制。
- **Lifelong Autonomous Improvement of Navigation Foundation Models in the Wild** (2024-09-05) · *OpenReview preprint* · `L2 Self-Improving` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://openreview.net/forum?id=vBj5oC60Lk) · [Project](https://kylestach.github.io/lifelong-nav-rl/) · [Code](https://github.com/kylestach/lifelong-nav-rl)<br>
  <sub><b>作者:</b> Kyle Stachowicz, Lydia Ignatova, Sergey Levine</sub><br>
  LiReN 将离线强化学习预训练与持续自主运行结合，使导航基础模型能够利用新部署环境中的在线经验继续微调。

<a id="safety-alignment"></a>

### 🛡️ 安全与对齐

_收录面向可变具身系统的约束、监督、审计、回滚与恢复；依据如何使自我改进保持可控和对齐进行分类。_

- **AGENTSAFE: Benchmarking the Safety of Embodied Agents on Hazardous Instructions** (2025-06-17) · *CVPR 2026* · `L0 Embodied` `paper` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2506.14697)<br>
  <sub><b>作者:</b> Zonghao Ying, Le Wang, Yisong Xiao, Jiakai Wang, Yuqing Ma, Jinyang Guo, Zhenfei Yin, Mingchuan Zhang, Aishan Liu, Xianglong Liu</sub><br>
  AGENTSAFE 提出 SAFE-THOR、SAFE-VERSE 与 SAFE-DIAGNOSE，在 1,350 个对抗性仿真任务上评估具身 VLM 智能体面对危险指令时的感知、规划与执行安全。

<a id="resources"></a>

## 🧪 基准与数据集

- **EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?** (2026-11-27) · *arXiv preprint* · `L1 Adaptive` `benchmark` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2611.37053)<br>
  <sub><b>作者:</b> Xueyuan Yang, Yuxi Wang, Ruizhe Chen, Zhenliang Zhang, Yujia Peng</sub><br>
  EmbodiedMonitor 覆盖 39 个仿真场景、41,321 个任务实例，用环境真值核对智能体对进度、单步动作效果和最终结果的判断。八个受测模型常会高估进度或漏报倒退。基准衡量的是单次任务中反馈是否可信。
- **Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents** (2026-11-06) · *arXiv preprint* · `L2 Self-Improving` `benchmark`. [Paper](https://arxiv.org/abs/2611.08946) · [Project](https://flex-rsi.github.io/) · [Code](https://github.com/flex-rsi/rsi-bench)<br>
  <sub><b>作者:</b> Jingdong Zhang, Jionghao Wang, Zhengming Yu, Yancheng Cai, Wei Chow, Chris Choy, Zhiyang Dou, Hang Hua, Jiachen Li, Zhixuan Liu, Chen Wang, Songlin Wei, Siyuan Yang, Yu Yuan, Xiaohang Zhan, Yucheng Zhang, Shuhong Zheng, Xin Li, Lingjie Liu, Wojciech Matusik, Zhengzhong Tu, Wenping Wang</sub><br>
  在固定预算内，执行器提出解法，改进器可修改后续轮次使用的 Harness。隐藏测试评价最终解法，配对实验衡量 Harness 修改的贡献。机器人动作是多类任务中的一类，L2 标记该基准评测的持久更新。
- **RobotAgentBench: Towards Open-world Robot Autonomy** (2026-10-26) · *arXiv preprint* · `L2 Self-Improving` `benchmark` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/html/2610.34649v1) · [Project](https://aetherlabsai.github.io/RobotAgentBench/) · [Code](https://github.com/AetherLabsAI/RobotAgentBench) · [Data](https://huggingface.co/datasets/AetherLabs-AI/RobotAgentBench-assets) · [Model](https://huggingface.co/AetherLabs-AI/InternVLA-A1.5-RAB)<br>
  <sub><b>作者:</b> Lingjun Mao, Jinglin Cao, Lukun He, Wenpeng Xu, Yuchen Yan, Hengyu Jin, Zijun Zhang, Jinzhou Tang, Songyao Jin, Ziche Liu, Yifei Shao, Junbo Huang, Fang Nan, Ruobing Han, Ziqiao Xi, Ziming Xu, Shuang Liang, Sibo Zhu, Wenyi Wu, Xinyue Wang, Yiming Huang, Xinkai Zou, Gao Zhu, Kun Zhou, Biwei Huang</sub><br>
  RobotAgentBench 在 50 种家庭布局中考察机器人发现任务、执行与恢复的能力。在十轮仿真实验中，三个智能体跨任务保留并修订控制函数，任务和场景得分均有提升。L2 对应这项持久工具学习实验。论文另取配对任务做了真机对照。
- **RoboQuest: Generalist Physical Agents that Search, Inspect and Test** (2026-10-07) · *arXiv preprint* · `L1 Adaptive` `benchmark` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2610.10388) · [Project](https://declare-lab.github.io/RoboQuest/) · [Code](https://github.com/declare-lab/RoboQuest) · [Data](https://huggingface.co/datasets/declare-lab/RoboQuest)<br>
  <sub><b>作者:</b> Liu Renhang, Navonil Majumder, Tej Deep Pala, Soujanya Poria</sub><br>
  RoboQuest 在基于 MuJoCo 的 RoboCasa365 厨房仿真中，以十项移动操作任务评测单次任务内的适应：机器人需要寻找隐藏物体、检查属性并测试陌生机制。项目开放 5,000 条已验证示范。智能体利用本轮探索获得的证据调整行动，但改进不会跨回合保留；论文报告多数受测模型仍难以通过试错学习。因此它是 L1 基础评测资源，而非具身 RSI 的证据。
- **EmbodiedMemory-Bench: Benchmarking Embodied Memory for Long-Horizon Embodied Tasks** (2026-09-23) · *arXiv preprint* · `L0 Embodied` `benchmark` ![Open-source](https://img.shields.io/badge/Open--source-2ea44f?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square). [Paper](https://arxiv.org/abs/2609.28236) · [Project](https://zju-omniai.github.io/EmbodiedMemoryBench/) · [Code](https://github.com/ZJU-OmniAI/Embodied-Omni/tree/main/embodied_memory) · [Data](https://huggingface.co/datasets/lzLiang/EmbodiedMemoryBench)<br>
  <sub><b>作者:</b> Lizhou Liang, Xinyu Zhong, Miao Pan, Xiaohe Zhou, Xuanyu Liu, Qinfeng Li, Peng Li, Jintao Chen, Xuhong Zhang, Wenqi Zhang</sub><br>
  EmbodiedMemory-Bench 在 2,554 个仿真回合中评测早期观测与交互形成的记忆能否支持后续具身行动，覆盖视觉细节记忆、动态状态追踪、交互结果记忆与经验泛化。它是基础评测资源，并不证明递归式自我改进。基准子目录代码采用 Apache-2.0 许可证；公开数据采用 CC BY-NC 4.0，策略权重是否发布尚未核实。
- **X2Real: an eXtensive simulation benchmark for real-world generalist policies** (2026-09-23) · *arXiv preprint* · `L0 Embodied` `benchmark` ![Closed-source](https://img.shields.io/badge/Closed--source-d73a49?style=flat-square) ![Simulation](https://img.shields.io/badge/Simulation-8250df?style=flat-square) ![Real-machine](https://img.shields.io/badge/Real--machine-0969da?style=flat-square). [Paper](https://arxiv.org/abs/2609.27449) · [Data](https://huggingface.co/datasets/x-square-robot/X2Real-Dataset)<br>
  <sub><b>作者:</b> Lian Ruan, Jade Yang, Sherphylan Gao, Felix Gao, Kyson Liang, Galen Liu, Ligo Wu, Lane Jin, Guu Gu, Bevan Xie, Cloud Yan, Zongzi Yuan, Kino Luo, Emma Chen, Shuwen Chen, Yang Ping, Miles Guo, Rain Sun, Kayden Zhang, Alex Du, Ruihai Wu, Liang Hao, Zhaoshuo Li, Roy Gan, Hao Wang, Qian Wang</sub><br>
  X2Real 提出与真机结果校准的仿真基准，包含 10 个能力维度、44 项长时程任务和近 300 小时带标注的仿真轨迹；论文报告仿真与真机评测相关系数为 0.84。它可支持通用策略及未来自我改进的评测，本身并不证明 RSI。
- **Embodied-BenchForge: A Closed-Loop Agentic Workflow for Embodied Benchmark Construction** (2026-09-11) · `L1 Adaptive` `benchmark`. [Paper](https://arxiv.org/abs/2609.13082)<br>
  <sub><b>作者:</b> Baoyang Jiang, Fengchun Zhang, Leyuan Wang, Haotian Li, Yida Wang, Zhe Ji, Jinshan Lai, Xi Ren, Danyang Li, Zheng Yang, Jianwei Hu, Qiang Ma</sub><br>
  Embodied-BenchForge 通过前向合成、反向验证、依赖追踪以及局部修复或回滚，将评测意图转化为具身基准测试产物；它构建离线和交互式赛道，并研究验证与技能复用如何提升基准质量。
- **EmbodiedGovBench: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems** (2026-04-13) · `L1 Adaptive` `benchmark`. [Paper](https://arxiv.org/abs/2604.11174)<br>
  <sub><b>作者:</b> Xue Qin, Simin Luan, John See, Cong Yang, Zhijun Li</sub><br>
  EmbodiedGovBench 面向能力边界、运行漂移、恢复、策略可移植性、升级安全、人工接管和审计完整性提出具身治理评测。

## 🏭 产业与实验室动态

- **Google DeepMind reports Gemini Robotics 2.5 automotive kitting pilot with Apollo 2** (2026-11-10) · `L1 Adaptive` `news`. [Official](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/)<br>
  在梅赛德斯-奔驰工厂，Apollo 2 使用 Gemini Robotics 跟踪配料流程、抓取金属支架，并在执行时纠正遗漏。Google DeepMind 报告，经过后训练的系统在试点中成功率为 96%。L1 对应任务内的纠错能力。
- **NVIDIA demonstrates an agent-assisted Microduck simulation-to-policy workflow** (2026-10-23) · `L0 Embodied` `news`. [Official](https://developer.nvidia.com/blog/using-ai-agents-to-teach-robots-like-microduck-to-walk-in-simulation/)<br>
  NVIDIA 展示智能体辅助规划与搭建 Microduck 障碍赛道仿真环境，再用 Isaac Lab 在 4,096 个并行环境中训练策略并进行本地评测。文章把硬件适配作为后续步骤，未展示智能体自主修改改进流程，也未展示部署反馈跨轮次积累。这是一例智能体辅助机器人开发流程，标为 L0。
- **NVIDIA expands Cosmos tools for physical-AI data, world-model adaptation and policy evaluation** (2026-10-21) · `L0 Embodied` `news`. [Official](https://blogs.nvidia.com/blog/cosmos-open-train-evaluate-deploy-world-models/) · [Framework](https://github.com/NVIDIA/cosmos-framework)<br>
  NVIDIA 发布 Cosmos Data Factory 新蓝图、用于训练和适配世界模型的智能体技能，以及可重复进行 Physical AI 策略测试的仿真检查点，并介绍工业巡检和机器人策略评测用例。这些工具可支持经验获取与评测闭环；公告未证明部署中的机器人实现自主、持久的自我改进，因此标为 L0。
- **NVIDIA releases ASPIRE v1.0 with real-robot skill refinement and new simulation results** (2026-10-16) · `L2 Self-Improving` `news`. [Official](https://github.com/NVlabs/ASPIRE) · [Project](https://research.nvidia.com/labs/gear/aspire/) · [Announcement](https://x.com/DrJimFan/status/2111128797181567466)<br>
  NVIDIA 发布 ASPIRE v1.0，开放用于迭代修复机器人程序与复用技能的代码，并展示真机技能发现。团队报告在 80 项 LIBERO-Pro 仿真任务上达到 99% 成功率。其模型扩展对比表明，更强的底层模型显著影响这一结果，不能把 99% 全部归因于自我改进，也不能外推到所有真机任务。
- **NVIDIA Isaac ROS 5.0 adds agent-ready robotics development workflows** (2026-09-22) · `L0 Embodied` `news`. [Official](https://blogs.nvidia.com/blog/isaac-ros-5-0-agentic-open-source-robotics/) · [Documentation](https://nvidia-isaac-ros.github.io/)<br>
  NVIDIA 发布 Isaac ROS 5.0，加入面向 AI 代理的文档及可复用的环境设置、操作和 FoundationStereo 微调技能。这是与 Physical AI harness 相关的开发工具动态，但公告未证明具身代理能从执行经验中持续自我改进，因此标为 L0。
- **OpenAI reports reaching its automated research intern milestone** (2026-09-06) · `L3 Recursive` `news`. [Official](https://openai.com/index/research-acceleration-view-inside-openai/)<br>
  OpenAI 表示，根据其内部测量，已达到此前宣布的“自动化研究实习生”目标：系统可在人类指导下完成定义明确的研究任务，包括需要熟练研究员数天完成的工作。这是产业界报道的 bounded RSI 信号，并不等同于已实现完全自主的递归自我改进；OpenAI 仍强调由人类设定研究优先级并判断结果。
- **Unitree describes a self-evolving Physical AI development loop** (2026-08-20) · `L3 Recursive` `news`. [Report](https://finance.sina.com.cn/stock/wbstock/2026-08-20/doc-ininxvfu2065291.shtml)<br>
  宇树上市后参加世界机器人大会时，据报道创始人王兴兴介绍了一个 Physical AI 闭环：由顶级大模型生成机器人控制代码，在仿真环境测试，并部署到实体机器人，同时由团队参与。这条记录标注为产业方向信号，而非已验证的生产级 RSI 系统。
- **SIMA 2: A Gemini-Powered AI Agent for 3D Virtual Worlds** (2025-12-05) · `L2 Self-Improving` `news`. [Official](https://deepmind.google/blog/sima-2-an-agent-that-plays-reasons-and-learns-with-you-in-virtual-3d-worlds/) · [Report](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/sima-2-an-agent-that-plays-reasons-and-learns-with-you-in-virtual-3d-worlds/SIMA_Tech_Report_2025.pdf)<br>
  Google DeepMind 报告称，SIMA 2 能利用 Gemini 生成的任务与反馈，在未见过的 3D 世界中使用自主经验训练后续代智能体。

## 📚 综述

- **Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show** (2026-12-04) · *arXiv preprint* · `L0 Embodied` `survey`. [Paper](https://arxiv.org/abs/2612.06775)<br>
  <sub><b>作者:</b> Zhaoqing He, Hang Li, Xian Pu, Li Wang</sub><br>
  这篇综述追问：机器人改过自己的学习流程后，能否用同样的资源学到更多？作者逐项梳理实验实际改变了什么、用什么作对照，并建议从相同起点比较新旧流程，同时记录真机占用时间、重置次数、人工协助，以及已学任务是否退步。
- **Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation** (2026-10-28) · `L0 Embodied` `survey`. [Paper](https://arxiv.org/abs/2610.38266) · [Repository](https://github.com/nkd-lkz/physical-ai-rsi-survey)<br>
  <sub><b>作者:</b> Xiaofeng Han, Kaize Luo, Zenghuang Fu, Zichong Zhu, Zhe Feng, Changwei Wang, Rongtao Xu, Weiliang Meng, Xiaopeng Zhang</sub><br>
  这篇综述区分学习器的持久增益与改进流程本身的变化，比较策略、记忆、技能和可执行 Harness，并提出检验改进器修订是否增强后续迭代的对照方法。其 L0-L3 证据量表是论文自定义框架，与本仓库的 L0-L4 标签并不相同；它是综述，并非已实现的 RSI 系统。
- **Toward Recursive Self-Improvement in Physical AI** (2026-10-21) · `L0 Embodied` `survey`. [Paper](https://arxiv.org/abs/2610.29677) · [Project](https://physical2rsi.github.io/)<br>
  <sub><b>作者:</b> Meng Luo, Zechen Bai, Shanqing Xu, Yanlin Li, Kaixin Li, Mengchen Qian, Weifeng Lu, Ran Zhang, Yingtian Zou, Ziyang Luo, Wei Chen, Hongzhan Lin</sub><br>
  这篇综述区分机器人行为本身的改进与产生后续改进的流程之改进，梳理物理经验反馈、跨任务与硬件迁移，以及安全和成本约束。作者指出，现有实体研究尚未单独证实由递归机制本身带来的增益。作为综述，它标为 L0，而非已实现的 RSI 系统。
- **From Sliding Windows to Self-evolving Lifelong Memory: A Dual-perspective Survey of Memory Paradigms for Long-Horizon Robotics VLA Models** (2026-10-16) · `L0 Embodied` `survey`. [Paper](https://arxiv.org/abs/2610.23319)<br>
  <sub><b>作者:</b> Yong Wang, Boyu Shen, Xinwei Zhang, Yizheng Li, Keyuan Luo</sub><br>
  这篇综述按作用范围与持久性梳理长时程 VLA 智能体的记忆机制，对比五种已有范式及新兴的终身记忆方向，并讨论记忆管理和知识演化对未来具身自我改进的作用。它是文献综述，不是 RSI 的实验验证。
- **World Models for Embodied Intelligence: From Plausible to Controllable to Actionable** (2026-09-15) · `L0 Embodied` `survey`. [Paper](https://arxiv.org/abs/2609.16697) · [Project](https://3dagentworld.github.io/)<br>
  <sub><b>作者:</b> Nanjie Yao, Hao Wang, Chong Cheng, Zhikang Chen, Wenzhe Li, Jiafei Lyu, Li Shen, Peilin Zhao, Zongqing Lu, Gao Huang, Steven Hoi, Dacheng Tao, Deheng Ye</sub><br>
  该综述按世界模型是否具备 Plausible、Controllable 和 Actionable 能力进行分层，并将几何、物理与动作落地维度和数据、奖励、策略、模型改进闭环交叉组织；它将评估重点从视觉逼真度转向可测量的闭环行为增益。
- **The Last AI Built by Humans: Toward Genuine Recursive Self-Improvement** (2026-09-10) · `L0 Embodied` `survey`. [Paper](https://arxiv.org/abs/2609.11873)<br>
  <sub><b>作者:</b> Yi Duan, Ying Liu, Zirui Tang, Haodong Chen, Jun Zhou, Yumou Liu, Bangrui Xu, Yukai Wu, Sidi Chen, Yuhan Zhou, Haoyu Wang, Xiaoyou Yu, Shaokun Han, Xuzhou Zhu, Le Zhou, Bolin Lu, Wei Zhou, Jiachen Liu, Nuozhou Fang, Jiaxin Tian, Ruoyu Chen, Yuxuan Li, Kai Zuo, Kaiyan Zhang, Qianyu Yang, Zijie Wang, Jiantao Qiu, Conghui He, Guoliang Li, Bowen Zhou, Zhiyuan Liu, Zhoufutu Wen, Jihua Kang, Xuanhe Zhou, Fan Wu</sub><br>
  该综述与立场论文提出从改进执行自主、改进策略自主、经验获取自主和环境适应自主走向递归元改进的路线图；它比较科学发现、具身智能和软件工程中的 RSI 要求，并强调评估与人类控制。
- **Self-Evolving AI for Humanoids: Mechanisms, Safety, and Evaluation of Post-Deployment Self-Improvement** (2026-09-02) · `L0 Embodied` `survey`. [Paper](https://arxiv.org/abs/2609.13236)<br>
  <sub><b>作者:</b> Loc X. Nguyen, Avi Deb Raha, Huy Q. Le, Eui-Nam Huh, Dusit Niyato, Choong Seon Hong</sub><br>
  该综述将人形机器人部署后的自进化定义为对策略、感知、记忆、工作流和身体状态的更新，并按自学习、自适应、自优化和自生成组织机制；它将安全、不确定性、世界模型验证和人类监督作为可接受进化的约束。
- **Self-Improving Agents in the Era of Experience: A Survey of Self- to Meta-Evolution** (2026-06-25) · `L0 Embodied` `survey`. [Paper](https://openreview.net/pdf?id=IUltZSgLMm) · [Code](https://github.com/FrontisAI/Awesome-Self-Improving-Agents)<br>
  <sub><b>作者:</b> Che Jiang, Jincheng Zhong, Yu Fu, Kai Tian, Junlin Yang, Kaikai Zhao, Yuchong Wang, Tianwei Luo, Weizhi Wang, Yuxin Zuo, Guoli Jia, Xingtai Lv, Dianqiao Lei, Sihang Zeng, Yuru Wang, Zhenzhao Yuan, Xinwei Long, Ermo Hua, Can Ren, Xin Jiang, Shulei Xie, Yuanchun Zheng, Youbang Sun, Biqing Qi, Ning Ding, Kaiyan Zhang, Bowen Zhou</sub><br>
  该综述梳理经验驱动的自改进智能体，从技能、记忆、上下文、工具和环境的运行时适应，延伸到智能体强化学习、元智能体与进化编排。(无具身)
- **Self-evolving Embodied AI** (2026-02-04) · `L2 Self-Improving` `survey`. [Paper](https://arxiv.org/abs/2602.04411)<br>
  <sub><b>作者:</b> Tongtong Feng, Xin Wang, Wenwu Zhu</sub><br>
  该综述从记忆更新、任务切换、环境预测、具身适应和模型进化等维度构建自进化具身 AI 框架。

<a id="contributing"></a>

## 🤝 参与贡献

请阅读 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。每项候选资源都会依据一手来源核验，并经人工审核后进入主列表。

## 📄 许可证

MIT
