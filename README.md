# 迷走神经—胆碱能抗炎通路（Cholinergic Anti-Inflammatory Pathway, CAP）与炎症反射

- 日期 / date: 2026-12-11 14:17 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学奖轨道 / Physiology or Medicine Prize track）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

> 诚实边界：本仓库记录的是一个「本年度有望获得诺贝尔奖」的**选题调研**。「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 不代表已完成证明。

## 研究背景

长期以来，炎症被视为免疫系统对感染与损伤的局部应答，而神经系统主要被看作调节心率、胃肠蠕动等自主功能的控制系统。20 世纪 90 年代前后，研究者注意到促炎细胞因子（如 IL-1β）可经迷走传入神经把炎症信号传入中枢，提示存在一条「炎症反射」（inflammatory reflex）的神经—免疫双向环路。

Kevin J. Tracey 团队在大鼠内毒素（LPS）休克模型中发现：电刺激迷走神经传出支可显著抑制循环肿瘤坏死因子（TNF）升高并改善致死性内毒素血症。Borovikova 等人在《自然》发表「Vagus nerve stimulation attenuates the systemic inflammatory response to endotoxin」（Nature, 2000, 405, 458–462），将这一传出神经抑制细胞因子的机制命名为**胆碱能抗炎通路（cholinergic anti-inflammatory pathway, CAP）**。该方向把自主神经确立为炎症的生理性负反馈调节器，并催生了「生物电子医学」（bioelectronic medicine）这一非药物、神经调控抗炎的治疗范式。该方向**迄今尚未获得诺贝尔生理学或医学奖**。

## 作用机制与关键实验证据

- **传出迷走—脾—巨噬细胞轴**：迷走背运动核发出的节前纤维经腹腔—肠系膜上神经节换元，节后纤维经脾神经（儿茶酚胺能）投射至脾脏；脾内乙酰胆碱合成型 T 细胞作为中继释放乙酰胆碱，作用于红髓与边缘区巨噬细胞表面的 α7 烟碱型乙酰胆碱受体（α7nAChR），抑制 TNF、IL-1β、IL-6、IL-18 等促炎细胞因子释放，而不抑制抗炎因子 IL-10（Borovikova et al., Nature 2000）。
- **受体必需性**：Wang 等人（2003）用 α7nAChR 敲除小鼠证明该受体是迷走抑制 LPS 诱导 TNF 所必需；敲除小鼠血清、脾、肝 TNF 显著高于野生型，提示 CAP 对内毒素血症存在紧张性（tonic）抑制。
- **脾神经与中继细胞**：Rosas-Ballina 等人（PNAS, 2008, 105, 11008–11013）证明脾神经为两段串联神经元（节前迷走 + 节后交感），切除脾神经或耗竭儿茶酚胺可废除 VNS 的抗炎效应；Rosas-Ballina 等人（Science, 2011, 334, 98–101）进一步发现乙酰胆碱合成型 T 细胞在迷走—脾回路中中继神经信号。Huston 等人（J. Exp. Med., 2006, 203, 1623–1628）证明脾切除可使致死性内毒素血症与多菌脓毒症中的 CAP 失活。
- **中枢与参数分离**：中枢毒蕈碱网络依赖完整迷走神经参与调控（Pavlov et al., PNAS, 2006, 103, 5219–5223）；抑制 TNF 所用的 VNS 电压/频率低于降低心率的阈值，说明免疫调控与心脏控制在参数上可分离。

## 神经调控工程实现（器械与参数）

- **植入式迷走神经刺激（VNS）**：颈部迷走神经干上缠绕双极电极，由脉冲发生器输出低频（通常数赫兹）短脉冲；早期用于难治性癫痫与抑郁，后被用于炎症/自身免疫疾病的安全性与剂量探索。
- **非侵入与靶向刺激**：经皮/经耳迷走刺激（taVNS，刺激耳郭迷走耳支）、脾神经或靶器官局部刺激、以及脉冲超声等无创激活方式处于研究阶段。
- **药理替代**：选择性 α7nAChR 激动剂（如 GTS-21/DMXB-A）可在体外与动物模型中模拟 CAP 的细胞因子抑制效应。
- **可验证指标**：血清/组织 TNF、IL-1β、IL-6 水平，α7nAChR 敲除或脾切除后的效应消失，刺激参数与心率/呼吸副效应的分离。

## 应用场景

- **自身免疫与炎症疾病**：类风湿关节炎、炎症性肠病、脓毒症、缺血再灌注损伤、胰腺炎等模型中 VNS 或 α7 激动剂可减轻细胞因子介导损伤；类风湿关节炎的植入式 VNS 已进入早期人体安全性试点。
- **生物电子医学**：以局部、闭环、按需的神经电刺激替代或减少全身免疫抑制药物，降低长期用药的感染与代谢副作用。
- **神经—免疫交叉研究**：为理解脑—脾—免疫轴、炎症对中枢（发热、厌食、抑郁样行为）的反馈提供机制框架。

## 待解命题

本课题为神经免疫学议题，其核心开放命题可表述为：

> 能否完整解析炎症反射从迷走传入—中枢整合—传出迷走—脾神经—ACh 中继—α7nAChR 巨噬细胞的细胞类型与分子环路，并在可重复的人体试验中以安全、可量化的神经调控（或 α7 激动）参数稳定降低特定炎症性疾病的促炎细胞因子负荷与临床活动度，从而把「神经生理性抗炎」从动物模型推进为可标准化、可对照验证的治疗手段？

该命题属于神经免疫机制与临床转化交叉，本仓库不提供证明，仅以 `Topic.lean` 中的占位 `sorry` 标记为开放目标。

## 预期贡献

- 梳理 CAP 自 2000 年 Borovikova/Tracey Nature 论文以来的传出迷走—脾—α7nAChR 巨噬细胞机制与关键遗传学/切除实验证据。
- 记录脾神经两段神经元、ACh 合成型 T 细胞中继等细胞环路发现，以及生物电子医学的器械与药理实现路径。
- 厘清 CAP（迷走传出抗炎）与迷走传入发热/厌食、与经典交感—肾上腺髓质应激、与免疫检查点（2018 年诺贝尔奖）及光遗传学（2026 年诺贝尔奖）之间的概念边界。

## 局限与风险

- 环路细节（脾内 ACh 来源、T 细胞中继的普遍适用性、不同物种与疾病模型差异）仍有争议，部分机制结论在重复实验中被质疑或修正。
- 人体临床证据多为小样本早期安全性试点，缺乏大样本随机对照的明确疗效终点；长期植入的副效应、最优刺激参数与获益人群尚无定论。
- 跨模型（大鼠内毒素血症 → 慢性人类自身免疫病）外推存在不确定性。
- 该方向是否会被提名或获得诺贝尔生理学或医学奖无法核实（提名保密），本仓库不作任何获奖预测；其国际大奖背书（引文桂冠/拉斯克/突破奖等）目前有限。
- 本仓库为开放命题 stub，云端无 Lean 工具链与 Mathlib，`candidateStatement` 为占位，不构成形式化定理。

## 关键资料 References

1. Borovikova L.V., Ivanova S., Zhang M., Yang H., Botchkina G.I., Eaton J.W., Tracey K.J., "Vagus nerve stimulation attenuates the systemic inflammatory response to endotoxin", Nature 405, 458–462 (2000)（综述引用见 Pavlov & Tracey, Nat. Neurosci. 2017）：https://www.nature.com/articles/nn.4477
2. Rosas-Ballina M. et al., "Splenic nerve is required for cholinergic antiinflammatory pathway control of TNF in endotoxemia", PNAS 105, 11008–11013 (2008)（PMC 全文）：https://pmc.ncbi.nlm.nih.gov/articles/PMC2504833/pdf/zpq11008.pdf
3. Rosas-Ballina M., Olofsson P.S., Ochani M., …, Tracey K.J., "Acetylcholine-Synthesizing T Cells Relay Neural Signals in a Vagus Nerve Circuit", Science 334, 98–101 (2011)：https://www.science.org/doi/10.1126/science.1209985
4. Huston J.M. et al., "Splenectomy inactivates the cholinergic antiinflammatory pathway during lethal endotoxemia and polymicrobial sepsis", J. Exp. Med. 203, 1623–1628 (2006)（引用见 Nat. Rev. Neurosci. 2021 综述）：https://www.nature.com/articles/s41583-021-00555-4
5. Pavlov V.A., Tracey K.J., "Neural regulation of immunity: molecular mechanisms and clinical translation", Nature Neuroscience 20, 184–194 (2017)（综述，含 CAP 机制与生物电子医学临床进展）：https://www.nature.com/articles/nn.4477
6. 2026 年诺贝尔生理学或医学奖官方公布（Deisseroth / Hegemann / Nagel，光遗传学，避让参照）：https://www.nobelprize.org/prizes/medicine/2026/press-release/

## 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 与中文逐条对齐的英文摘要
├── Topic.lean       # Lean 4 开放命题 stub（sorry 为未完成证明的开放目标）
├── lakefile.toml    # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 许可 / License

本仓库以 Apache-2.0 许可发布；内容为公开资料整理，不代表相关机构立场。
