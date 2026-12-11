# Changelog

All notable changes to this repository are documented here.
所有重大变更记录于此。格式遵循 [Keep a Changelog](https://keepachangelog.com/)，版本号采用 SemVer。

## [0.1.0] - 2026-12-12

### Added / 新增
- 初始公开仓库，收录诺奖候选课题：文小刚（Xiao-Gang Wen）拓扑序、长程纠缠与弦网凝聚。
  Initial public repository for the Nobel-candidate topic: Xiao-Gang Wen's
  topological order, long-range entanglement and string-net condensation.
- 中文摘要 `README.md` 与对齐英文版 `README.en.md`。
  Chinese abstract `README.md` with a line-aligned English version `README.en.md`.
- Lean 4 开放命题占位 `Topic.lean`（`sorry` 为未完成证明的开放目标）。
  Lean 4 open-problem stub `Topic.lean` (`sorry` marks an unfinished open goal).
- 工具链配置 `lakefile.toml`、`lean-toolchain`（leanprover/lean4:v4.37.0-rc1）、`.gitignore`。
  Toolchain config `lakefile.toml`, `lean-toolchain` (leanprover/lean4:v4.37.0-rc1), `.gitignore`.

### Notes / 说明
- 「有望获奖」是基于公开研究热度与影响力的选题判断，不构成获奖预测，也不代表原创科研成果。
  "Promising to win" is a topic-selection judgment based on public visibility and
  influence; it is not a prize prediction and does not represent original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
  The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not
  guaranteed to pass, and `sorry` does not mean the proof is complete.
