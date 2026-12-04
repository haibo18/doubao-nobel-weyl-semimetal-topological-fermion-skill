# Weyl semimetals and condensed-matter Weyl fermions: chiral momentum-space nodes, Fermi-arc surface states and topological electronic materials

- Date: 2026-12-05 04:08 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

In 1929, Hermann Weyl derived a class of massless, chiral fermions (Weyl fermions) from the Dirac equation. As fundamental particles in vacuum, Weyl fermions have never been directly confirmed. Condensed-matter physics offers an alternative route: in suitable crystals, low-energy electrons can behave as emergent quasiparticles with the same behavior as Weyl fermions.

In a Weyl semimetal, two non-degenerate conduction and valence bands cross near the Fermi level in three-dimensional momentum space, forming pairs of Weyl nodes with opposite chirality. Near the nodes the bands disperse linearly along all three momentum directions, and the low-energy excitations are described by the Weyl equation. Each Weyl node acts as a magnetic monopole of the Berry curvature in momentum space, and on the material surface the nodes are connected by open Fermi arcs, one of the most directly observable topological signatures of Weyl semimetals.

On the theory side, Weng, Fang, Fang, Bernevig and Dai predicted in Phys. Rev. X 5, 011029 (2015) that noncentrosymmetric transition-metal monophosphides and monoarsenides such as TaAs, TaP, NbAs and NbP are natural Weyl semimetals, each carrying 12 pairs of Weyl points; Huang et al. gave a parallel prediction for the same material family in Nat. Commun. 6, 7373 (2015). On the experimental side, in July 2015 several international teams used angle-resolved photoemission spectroscopy (ARPES) to observe bulk Weyl cones and surface Fermi arcs in TaAs single crystals; PRX 5, 031013 (2015) and Nature Physics nphys3426 reported direct observations of Weyl nodes and Fermi arcs, with parallel work by Princeton University and the Chinese Academy of Sciences Institute of Physics, and collaborations involving the Max Planck Institute for Chemical Physics of Solids and the University of Oxford.

The field has since expanded to chiral-anomaly-induced negative magnetoresistance, Weyl orbits, Weyl-semimetal thin films and film growth, and Weyl superconductors with Majorana zero modes. In 2025 the Future Science Prize in Physical Science was awarded to Zhong Fang, Xi Dai and Hong Ding for pioneering contributions to the prediction, discovery and experimental verification of topological electronic materials (this is a regional science honor outside the Nobel system, not a Nobel Prize).

## Proposition

The core open questions are: under which crystal symmetries, spin-orbit coupling and band-inversion conditions does a material stably form Weyl nodes; how are the chirality, number and surface Fermi arcs of these nodes determined by band-topology invariants; and can transport signatures such as the chiral anomaly and Weyl orbits be reproduced quantitatively in controlled devices.

The formal statement is held as an open-proposition stub in `Topic.lean`: `candidateStatement` is the target, currently marked with `sorry`, which does not represent a completed proof.

## Expected Contribution

A more complete theoretical and experimental understanding of the topological classification, node stability and transport mechanisms of Weyl semimetals could provide materials and physical foundations for low-dissipation electronic devices, chiral electronics, and candidate platforms toward topological quantum computing. These are potential application directions; this repository does not claim that any device has been realized or commercialized.

## Limits and Risks

- This repository is a review of public material and does not represent original research conclusions. Different teams published in parallel on priority; this text does not rank or adjudicate priority.
- Identifying Weyl nodes relies on mutual corroboration among ARPES, transport and theoretical calculation. Node type (type-I/type-II), strong-correlation effects and impurity influences in some materials remain under study.
- This topic is distinct from the 2016 Nobel Prize in Physics (Thouless, Haldane, Kosterlitz, for theoretical discoveries of topological phase transitions and topological phases of matter): the 2016 work laid the basis for classifying topological phases, whereas Weyl semimetals are a later realization of Weyl quasiparticles in topological metals and semimetals.
- Application prospects (low-dissipation devices, topological quantum computing) remain at the research stage, with engineering difficulties in material stability, sample quality and integrability.

## References

- Experimental Discovery of Weyl Semimetal TaAs, Phys. Rev. X 5, 031013 (2015): https://journals.aps.org/prx/abstract/10.1103/PhysRevX.5.031013
- Observation of Weyl nodes in TaAs, Nature Physics: https://www.nature.com/articles/nphys3426
- Cycling Fermi arc electrons with Weyl orbits, Nature Reviews Physics: https://www.nature.com/articles/s42254-021-00344-z
- Discovery of a Weyl Semimetal in non-Centrosymmetric Compound TaAs, arXiv: https://arxiv.org/html/1507.00521v2
- Max Planck Institute press release: Discovery of an exotic fundamental particle could speed up your smart phone: https://www.cpfs.mpg.de/2532697/20150825
- Institute of Physics, Chinese Academy of Sciences: Weyl Semimetal Phase in Noncentrosymmetric Transition-Metal Monophosphides (Weng et al., PRX 5, 011029): https://www.iop.cas.cn/xwzx/kydt/201504/P020150407551193763769.pdf

## Repository Structure

- `README.md`: Chinese abstract (this repository's Chinese file).
- `README.en.md`: English abstract, aligned section by section with the Chinese file.
- `Topic.lean`: Lean 4 open-proposition stub (`namespace NobelDaily`, `sorry` marks the open goal).
- `lakefile.toml`: Lake build configuration; `defaultTargets` and `lean_lib` are named `NobelDaily`.
- `lean-toolchain`: pinned Lean 4 toolchain version.
- `.gitignore`: ignores `.lake`, build artifacts and `lake-manifest.json`.
- `CHANGELOG.md`: version changelog (bilingual).

## Honesty Boundary

- Being a Nobel-track candidate is a selection judgment based on public research heat, influence and existing scientific honors; it is not a prediction of winning, and this repository does not claim original research results.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not represent a completed proof.
- This repository does not store or write any access token, password or credential.

## License

Apache-2.0.
