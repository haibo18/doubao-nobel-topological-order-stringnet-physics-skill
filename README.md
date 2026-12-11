# 拓扑序、长程纠缠与弦网凝聚（Xiao-Gang Wen / 文小刚）

- **日期 / Date：** 2026-12-12 00:15（Asia/Shanghai）
- **学科 / Field：** 物理学（Physics 轨道）
- **状态 / Status：** Open — formal statement, NOT proved（开放命题，仅占位，未证明）
- **许可 / License：** Apache-2.0

> 诚实边界：本仓库把「有望获诺贝尔奖」作为基于公开研究热度与影响力的**选题判断**，**不构成获奖预测**，也不代表任何原创科研成果；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 1. 研究背景 / Background

传统凝聚态物理用朗道（Landau）对称性破缺与局域序参量描述物态：固、液、气、铁磁、铁电等相都可由「哪些连续对称性自发破缺」区分。1980 年代量子霍尔效应的实验与理论打破了这一框架——整数量子霍尔态、分数量子霍尔态彼此对称性相同，却无法用局域序参量区分。

1989 年，文小刚（Xiao-Gang Wen，MIT Cecil and Ida Green 讲席教授）在研究手征自旋态（chiral spin state）时引入**拓扑序（topological order）**概念：一类不能由对称性破缺刻画、而由多体系统的**长程量子纠缠模式**决定的全新物态（Wen, Phys. Rev. B 40, 7387 (1989)；扩充版 IJMPB 4, 239 (1990) "Topological orders in rigid states"）。拓扑序物态具有：

- 基态在 genus 为 g 的闭合曲面上的简并度（如手征自旋态为 \(2k^{2}\)），对局域微扰稳定；
- 分数化激发（fractionalized excitations），携带分数电荷、分数自旋；
- 分数统计，包括**非阿贝尔统计**（non-Abelian statistics），准粒子交换会改变简并基态空间中的量子态。

1991 年，文小刚与 Moore–Read 分别独立提出分数量子霍尔体系中的非阿贝尔拓扑序（Wen, Phys. Rev. Lett. 66, 802–805 (1991)）。为给拓扑序一个微观物理图像，Levin 与文小刚 2005 年提出**弦网凝聚（string-net condensation）**：局域自由度在低能组织成延展的弦网结构，弦网凝聚后自然产生规范相互作用与费米子末端（Levin & Wen, Phys. Rev. B 71, 045110 (2005)）。Chen、Gu 与文小刚（2010）进一步把拓扑序定量定义为一类长程纠缠（long-range entanglement）结构，与仅含短程纠缠、受对称性保护的拓扑绝缘体（SPT）相区分。

**认可记录（非诺奖）：** 2017 年美国物理学会 Oliver E. Buckley 凝聚态物理奖（"for theories of topological order and its consequences"）；2018 年 ICTP 狄拉克奖章（与 Subir Sachdev、Dam Thanh Son 共享，表彰对强关联多体新相的独立贡献）；2018 年当选美国国家科学院院士，2024 年当选美国艺术与科学院院士。

**与已收录/已授奖方向的区分：** 拓扑绝缘体（另一独立仓库）是对称性保护的短程纠缠 SPT 相，不含拓扑序；本课题的拓扑序是长程纠缠、含分数激发与分数统计的物态。避让 2016 年 Thouless/Haldane/Kosterlitz（拓扑相变与拓扑相理论）、1998 年 Laughlin/Störmer/Tsui（分数量子霍尔）、1985 年 von Klitzing（整数量子霍尔）、2025 年超导电路、2022 年纠缠光子。

## 2. 待解命题 / Open Problem

- 2+1 维（及更高维）拓扑序的完整分类：给定长程纠缠模式，如何系统列举全部拓扑序及其融合规则（fusion rules）、量子维数（quantum dimension）与手征中心荷？
- 手征拓扑相（如分数量子霍尔态）的微观弦网/格点实现，及其 gapless 边缘理论的起源。
- 拓扑序中分数化、非阿贝尔准粒子的可操控编织（braiding）与容错拓扑量子计算方案的实验实现。
- 长程纠缠、拓扑序与规范相互作用、费米子「涌现」之间的统一关系。

## 3. 预期贡献 / Expected Contribution

- 为凝聚态物态分类提供超越朗道对称破缺的纠缠语言，连接强关联电子、量子霍尔与拓扑量子计算。
- 为非阿贝尔任意子（anyons）的编织操作与容错量子比特设计提供理论框架。
- 为理解规范场与费米子的「起源」提供从多体纠缠出发的涌现视角（弦网凝聚）。

## 4. 局限与风险 / Limitations & Risks

- 纯理论框架，手征拓扑相的无冲突格点构造与可观测实验签名仍不完整。
- 与 2016 年拓扑相变奖、1998/1985 量子霍尔奖存在领域邻近，评审可能视为同一拓扑物态脉络的延伸。
- 非阿贝尔编织的实验验证尚未完成，早期相关声明确有被质疑或撤回的先例。
- 本仓库仅为开放命题占位，不含任何可运行的理论计算或证明。

## 5. 关键资料 / References

1. Xiao-Gang Wen, MIT 物理系主页（奖项与简介）：https://physics.mit.edu/faculty/xiao-gang-wen/
2. Xiao-Gang Wen, Biosketch（拓扑序 1989、量子序 2002、Z2 自旋液体、非阿贝尔拓扑序）：https://xgwen.mit.edu/biosketch/
3. Perimeter Institute, 2018 Dirac Medal 公告（Sachdev / Son / Wen）：https://perimeterinstitute.ca/news/dirac-medal-winners-share-close-ties-perimeter
4. M. A. Levin & X.-G. Wen, "String-net condensation: A physical mechanism for topological phases," Phys. Rev. B 71, 045110 (2005), arXiv:cond-mat/0404617：https://arxiv.org/pdf/cond-mat/0404617
5. X.-G. Wen, "Topological orders in rigid states," IJMPB 4, 239 (1990)，作者存档 PDF：https://xgwen.mit.edu/sites/default/files/documents/topo.pdf
6. X.-G. Wen, "Non-Abelian statistics in the fractional quantum Hall states," Phys. Rev. Lett. 66, 802–805 (1991), DOI: 10.1103/PhysRevLett.66.802：https://doi.org/10.1103/PhysRevLett.66.802
7. 文小刚《月新年异的量子拓扑物态》科普（澎湃新闻，2021）：https://m.thepaper.cn/baijiahao_15002775

## 6. 仓库结构 / Repository Structure

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 对齐英文版
├── Topic.lean       # Lean 4 开放命题占位（sorry，未证明）
├── lakefile.toml    # Lake 构建配置（lean_lib 名 NobelDaily）
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 7. 许可 / License

Apache-2.0。本仓库内容为诺奖候选课题的公开资料整理与形式化占位，不代表奖项立场。
