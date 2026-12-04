# 外尔半金属与凝聚态外尔费米子：动量空间手性节点、费米弧表面态与拓扑电子材料

- 日期 / date: 2026-12-05 04:08 (Asia/Shanghai)
- 学科 / field: 物理学（Physics）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

1929 年，Hermann Weyl 从狄拉克方程导出一类无质量、带手性的费米子（外尔费米子）。作为真空中的基本粒子，外尔费米子此后始终未被直接确认。凝聚态物理提供了另一条实现途径：在合适的晶体中，低能电子可以作为涌现准粒子表现出与外尔费米子相同的行为。

在外尔半金属中，两条非简并导带与价带在三维动量空间中于费米能附近交叉，形成成对出现、手性相反的外尔节点；节点附近能带沿三个动量方向线性色散，低能激发可由外尔方程描述。每个外尔节点在动量空间中充当贝里曲率（Berry curvature）的磁单极，并在材料表面连接成一段段不闭合的费米弧（Fermi arcs），这是外尔半金属最直接可观测的拓扑标志之一。

理论方面，Weng、Fang、Fang、Bernevig 与 Dai 在 Phys. Rev. X 5, 011029 (2015) 预言 TaAs、TaP、NbAs、NbP 等非中心对称过渡金属单磷/砷化物是天然外尔半金属，各自含 12 对外尔点；Huang 等人在 Nat. Commun. 6, 7373 (2015) 给出同类材料的理论预测。实验方面，2015 年 7 月多个国际团队利用角分辨光电子能谱（ARPES）在 TaAs 单晶中观测到体态外尔锥与表面费米弧，PRX 5, 031013 (2015) 与 Nature Physics nphys3426 分别报道了外尔节点与费米弧的直接观测；普林斯顿大学团队与中国科学院物理研究所团队等并行推进，马克斯·普朗克化学物理研究所与牛津大学等机构亦参与合作。

该方向后续扩展到手性反常导致的负磁阻、外尔轨道、外尔半金属薄膜与薄膜生长、以及外尔超导体与马约拉纳零能模等议题。2025 年未来科学大奖物质科学奖授予方忠、戴希、丁洪，表彰他们在拓扑电子材料的预测、发现与实验验证方面的开创性贡献（该奖项为国际之外的地区性科学荣誉，并非诺贝尔奖）。

## 待解命题

核心开放问题是：在何种晶体对称性、自旋轨道耦合与能带反转条件下，材料会稳定形成外尔节点；这些节点的手性、数目与表面费米弧如何由能带拓扑不变量确定；以及手性反常、外尔轨道等输运特征能否在可控器件中被定量复现。

形式化表述以本仓库 `Topic.lean` 中的开放命题占位：`candidateStatement` 为待证目标，当前以 `sorry` 标记，不代表已完成证明。

## 预期贡献

若对外尔半金属的拓扑分类、节点稳定性与输运机制形成更完整的理论与实验认识，可能为低耗散电子器件、手性电子学、以及通向拓扑量子计算的候选平台提供材料与物理基础。需要强调：这些属于潜在应用方向，本仓库不主张任何器件已经实现或商业化。

## 局限与风险

- 本仓库是基于公开资料的领域梳理，不代表原创科研结论；不同团队在优先权归属上存在并行发表，本文不做排名或裁决。
- 外尔节点的识别依赖 ARPES、输运与理论计算的相互印证；部分材料中的节点类型（一型/二型）、强关联效应与杂质影响仍在研究中。
- 与 2016 年诺贝尔物理学奖（Thouless、Haldane、Kosterlitz，表彰拓扑相变与物质拓扑相的理论发现）属于不同主题：2016 年工作奠定拓扑相分类基础，外尔半金属是其后在拓扑金属/半金属中实现的外尔准粒子体系。
- 应用前景（低耗散器件、拓扑量子计算）仍处于研究阶段，存在材料稳定性、样品质量与可集成性等工程难点。

## 关键资料 References

- Experimental Discovery of Weyl Semimetal TaAs, Phys. Rev. X 5, 031013 (2015): https://journals.aps.org/prx/abstract/10.1103/PhysRevX.5.031013
- Observation of Weyl nodes in TaAs, Nature Physics: https://www.nature.com/articles/nphys3426
- Cycling Fermi arc electrons with Weyl orbits, Nature Reviews Physics: https://www.nature.com/articles/s42254-021-00344-z
- Discovery of a Weyl Semimetal in non-Centrosymmetric Compound TaAs, arXiv: https://arxiv.org/html/1507.00521v2
- Max Planck Institute press release: Discovery of an exotic fundamental particle could speed up your smart phone: https://www.cpfs.mpg.de/2532697/20150825
- 中国科学院物理研究所：Weyl Semimetal Phase in Noncentrosymmetric Transition-Metal Monophosphides（Weng 等，PRX 5, 011029 所内资料）: https://www.iop.cas.cn/xwzx/kydt/201504/P020150407551193763769.pdf

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：与中文章节逐条对齐的英文摘要。
- `Topic.lean`：Lean 4 开放命题占位（`namespace NobelDaily`，`sorry` 标记开放目标）。
- `lakefile.toml`：Lake 构建配置，`defaultTargets` 与 `lean_lib` 名为 `NobelDaily`。
- `lean-toolchain`：固定 Lean 4 工具链版本。
- `.gitignore`：忽略 `.lake`、编译产物与 `lake-manifest.json`。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 诚实边界

- 「有望获奖」是基于公开研究热度、影响力与既有科学荣誉的选题判断，不构成获奖预测，也不代表本仓库取得了原创科研成果。
- 云端运行环境没有 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
- 本仓库不存储、不写入任何访问令牌、密码或凭证。

## 许可 / License

Apache-2.0。
