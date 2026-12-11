# Topological Order, Long-Range Entanglement and String-Net Condensation (Xiao-Gang Wen)

- **Date:** 2026-12-12 00:15 (Asia/Shanghai)
- **Field:** Physics (Physics track)
- **Status:** Open — formal statement, NOT proved
- **License:** Apache-2.0

> Honesty boundary: this repository treats "promising to win the Nobel Prize" as a
> **topic-selection judgment based on public research visibility and influence**.
> It is **not a prize prediction** and does not represent any original research;
> the cloud runtime has no Lean toolchain or Mathlib cache, `lake build` is not
> guaranteed to pass, and `sorry` does not mean the proof is complete.

## 1. Background

Traditional condensed-matter physics describes phases of matter with Landau
symmetry breaking and local order parameters: solid, liquid, gas, ferromagnet
and ferroelectric phases are distinguished by which continuous symmetry is
spontaneously broken. The quantum Hall effects of the 1980s broke this
framework — integer and fractional quantum Hall states share the same symmetry
yet cannot be told apart by any local order parameter.

In 1989, while studying the chiral spin state, Xiao-Gang Wen (Cecil and Ida
Green Professor of Physics, MIT) introduced the notion of **topological order**:
a new class of quantum states of matter not captured by symmetry breaking but
determined by the **long-range entanglement pattern** of the many-body system
(Wen, Phys. Rev. B 40, 7387 (1989); extended version IJMPB 4, 239 (1990),
"Topological orders in rigid states"). Topologically ordered states exhibit:

- Ground-state degeneracy on a closed genus-g surface (e.g. \(2k^{2}\) for the
  chiral spin state), stable against local perturbations;
- Fractionalized excitations carrying fractional charge and fractional spin;
- Fractional statistics, including **non-Abelian statistics**, where exchanging
  quasiparticles changes the quantum state within the degenerate ground-space.

In 1991, Wen and Moore–Read independently proposed non-Abelian topological
order in fractional quantum Hall systems (Wen, Phys. Rev. Lett. 66, 802–805
(1991)). To give a microscopic physical picture, Levin and Wen proposed
**string-net condensation** in 2005: local degrees of freedom organize at low
energy into extended string-net structures whose condensation naturally yields
gauge interactions and fermion ends (Levin & Wen, Phys. Rev. B 71, 045110
(2005)). Chen, Gu and Wen (2010) further defined topological order
quantitatively as a class of long-range-entangled (LRE) structures, distinct
from the short-range-entangled, symmetry-protected topological insulators (SPT).

**Recognition (non-Nobel):** 2017 American Physical Society Oliver E. Buckley
Condensed Matter Prize ("for theories of topological order and its consequences");
2018 ICTP Dirac Medal (shared with Subir Sachdev and Dam Thanh Son, for
independent contributions to novel phases of strongly interacting many-body
systems); elected to the US National Academy of Sciences (2018) and the American
Academy of Arts and Sciences (2024).

**Distinction from covered/awarded topics:** topological insulators (a separate
repository) are symmetry-protected short-range-entangled SPT states without
topological order; this topic concerns long-range-entangled states with
fractionalized excitations and fractional statistics. It avoids the 2016
Thouless/Haldane/Kosterlitz prize (topological phase transitions), the 1998
Laughlin/Störmer/Tsui prize (fractional quantum Hall), the 1985 von Klitzing
prize (integer quantum Hall), the 2025 superconducting-circuit prize, and the
2022 entangled-photon prize.

## 2. Open Problem

- Complete classification of 2+1D (and higher) topological orders: given a
  long-range-entanglement pattern, systematically enumerate all topological
  orders together with their fusion rules, quantum dimensions and chiral
  central charge.
- Microscopic string-net/lattice realization of chiral topological phases (such
  as fractional quantum Hall states) and the origin of their gapless edge theory.
- Experimental realization of the controllable braiding of fractionalized,
  non-Abelian quasiparticles for fault-tolerant topological quantum computing.
- The unified relation among long-range entanglement, topological order, and the
  emergence of gauge interactions and fermions.

## 3. Expected Contribution

- Provides an entanglement-based language for classifying condensed-matter
  phases beyond Landau symmetry breaking, connecting strongly correlated
  electrons, the quantum Hall effect and topological quantum computation.
- Offers a theoretical framework for braiding non-Abelian anyons and designing
  fault-tolerant qubits.
- Offers an emergence perspective on the origin of gauge fields and fermions from
  many-body entanglement (string-net condensation).

## 4. Limitations & Risks

- Purely theoretical; a conflict-free lattice construction of chiral topological
  phases and their observable experimental signatures remain incomplete.
- The topic sits near the 2016 topological-phase-transition prize and the
  1998/1985 quantum-Hall prizes; reviewers may regard it as an extension of the
  same topological-matter lineage.
- Experimental verification of non-Abelian braiding is not complete, and earlier
  related claims have faced challenge or retraction.
- This repository is only an open-problem placeholder and contains no runnable
  theoretical calculation or proof.

## 5. References

1. Xiao-Gang Wen, MIT Physics faculty page (awards and overview): https://physics.mit.edu/faculty/xiao-gang-wen/
2. Xiao-Gang Wen, Biosketch (topological order 1989, quantum order 2002, Z2 spin liquid, non-Abelian topological order): https://xgwen.mit.edu/biosketch/
3. Perimeter Institute, 2018 Dirac Medal announcement (Sachdev / Son / Wen): https://perimeterinstitute.ca/news/dirac-medal-winners-share-close-ties-perimeter
4. M. A. Levin & X.-G. Wen, "String-net condensation: A physical mechanism for topological phases," Phys. Rev. B 71, 045110 (2005), arXiv:cond-mat/0404617: https://arxiv.org/pdf/cond-mat/0404617
5. X.-G. Wen, "Topological orders in rigid states," IJMPB 4, 239 (1990), author archive PDF: https://xgwen.mit.edu/sites/default/files/documents/topo.pdf
6. X.-G. Wen, "Non-Abelian statistics in the fractional quantum Hall states," Phys. Rev. Lett. 66, 802–805 (1991), DOI: 10.1103/PhysRevLett.66.802: https://doi.org/10.1103/PhysRevLett.66.802
7. 文小刚《月新年异的量子拓扑物态》popular science (The Paper, 2021, Chinese): https://m.thepaper.cn/baijiahao_15002775

## 6. Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # Aligned English version (this file)
├── Topic.lean       # Lean 4 open-problem stub (sorry, not proved)
├── lakefile.toml    # Lake build config (lean_lib name NobelDaily)
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry (bilingual)
```

## 7. License

Apache-2.0. The repository collects public material on a Nobel-candidate topic
and provides a formalization placeholder; it does not take any prize stance.
