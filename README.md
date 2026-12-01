# lean-kerr-metric

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


This repo maps the first missing formal step for the Kerr metric in Lean. It lists what Lean needs before the Kerr metric can be built. It proves nothing.

## Part of Physics in Lean

This project is part of [Physics in Lean](https://github.com/richardsondx/physics-in-lean). Physics in Lean builds the Lean libraries that physics needs. Lean checks every definition in the program.

## Where it sits

| **UPSTREAM** · [Mathlib](https://github.com/leanprover-community/mathlib4) ↑ |
| --- |
| Mathlib gives the base: manifolds, analysis, and algebra. This project builds on that base. |
| **THIS PROJECT** |
| A map. It lists what the floor must provide before the Kerr metric can be built. |
| **ADJACENT** · [Physlib](https://github.com/leanprover-community/physlib) → · [CSLib](https://github.com/leanprover/cslib) → |
| Physlib is the community physics library in Lean. CSLib is the community computer science library in Lean. This project is separate from both. |

## Status

Map done. The map is [map-v02.md](map-v02.md), dated 25 Nov 2026. Judge verdict v01 says DONE on pred-kerr-lorentzian-metric-v02. See [verdict-v01.md](verdict-v01.md).

## What Lean has checked

Nothing. This repo holds no Lean file. The map lists proved cases from the literature. Lean has not checked those proofs. They live in papers.

## What the map lists

### Proved cases

- Kerr, 1963. The Kerr metric exists as an exact vacuum solution.
- Whiting, 1989. No unstable modes exist for massless fields on subextremal Kerr.
- Hintz and Vasy, 2016. Full nonlinear stability holds for Kerr-de Sitter with small spin.
- Dafermos, Holzegel, and Rodnianski, 2017. Teukolsky decay holds for very slow rotation.
- Dafermos, Holzegel, Rodnianski, and Taylor, 2021. Nonlinear stability holds for Schwarzschild.
- Klainerman and Szeftel, 2021. Nonlinear stability holds for slow rotation.
- Giorgi, Klainerman, and Szeftel, 2022. Wave estimates complete the slow rotation proof.
- Shen, 2022, published 2023. GCM hypersurfaces close the last slice in the slow rotation proof.
- Lean, 25 Nov 2026. Eight theorems of elementary Kerr algebra check with exit 0.

### Open cases

- Full subextremal stability. Two 2026 preprints claim it. Neither is peer reviewed yet.
- Extremal Kerr, |a| = M. Nonlinear stability stays open.
- Superextremal Kerr, |a| > M. No horizon exists. The stability question does not apply in the same form.
- Lean formalisation. The Lorentzian metric and Ricci operator stay unbuilt.

### First missing formal step

Define the Lorentzian metric, the Levi-Civita connection, the Ricci tensor, and the Ricci operator in Lean. Then prove Ric = 0 for Kerr.

## What this project covers

- It covers the Lorentzian metric, the signature, the Levi-Civita connection, the Ricci tensor, and the Ricci operator.
- It lists 9 proved cases and 4 open cases, each with a source and a date.
- It names the first missing formal step.

## What this project does not claim

- It does not advance the open problem. It only maps it.
- It does not prove Kerr stability, linear or nonlinear.
- It holds no Lean file.
- It claims no open problem as proved.

## How to build and check it

There is no Lean file to run. Read the map and follow its source links.

## Files

- [map-v02.md](map-v02.md): the map, v02. It supersedes the earlier map.
- [final-report.md](final-report.md): the run report, 25 Nov 2026.
- [check-log.md](check-log.md): the checker re-opened 15 sources.
- [check-log-v02.md](check-log-v02.md): the spot checker re-opened 3 correction sources.
- [verdict-v01.md](verdict-v01.md): judge verdict, DONE, on pred-kerr-lorentzian-metric-v02.

## The rules

- Every item needs Lean exit 0, no sorry, and only three axioms: propext, Classical.choice, Quot.sound.
- A definition with no theorem is a definition. We label a theorem about algebra as algebra.
- We claim no proof unless Lean checks it. Each gap file lists every hypothesis with no Lean proof. For each one, it names the paper and theorem that prove it in mathematics. If no paper proves it, the file says `open`.
- AI tools draft the Lean code. Lean checks every claim. An independent judge pass checks each claim against the files. A human approves each push.

## How it relates to the other projects

This project is a map for the floor. It lists what [lean-geometry-pde](https://github.com/richardsondx/lean-geometry-pde) must provide before the Kerr metric can be built.

## Prior work

Mathlib has smooth manifolds and Riemannian geometry. It has no Lorentzian metric definition. PhysLean defines a Lorentz vector and Minkowski spacetime. MathPhysics states it builds Lorentz groups and curvature in pure Lean. This project adds the map of the first missing step.

## References

- Kerr, 1963. Gravitational field of a spinning mass as an example of algebraically special metrics. Physical Review Letters 11, 237-238.
- Whiting, 1989. Mode stability of the Kerr black hole. Journal of Mathematical Physics 30, 1301-1305.
- Klainerman and Szeftel, 2021. Kerr stability for small angular momentum. arXiv:2104.11857.
- Giorgi, Klainerman, and Szeftel, 2022. Wave equations estimates and the nonlinear stability of slowly rotating Kerr black holes. arXiv:2205.14808.
- Hintz, 2026. Nonlinear stability of subextremal Kerr black holes. arXiv:2606.28253. Preprint.
- Szeftel, 2026. Kerr stability in the full subextremal range. arXiv:2609.40068. Preprint.
- Full detail sits in [map-v02.md](map-v02.md).

## Citing the project

To cite this library, use:

```bibtex
@misc{lean-kerr-metric,
  author = {Dackam, Richardson and the Physics in Lean community},
  title = {lean-kerr-metric: The Kerr Metric in Lean},
  year = {2026},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/richardsondx/lean-kerr-metric}},
}
```

Cite the hub for the program as a whole. Cite this repo for this library only.

## Author

Richardson Dackam, independent researcher, Toronto, Canada.
LinkedIn: https://linkedin.com/in/richardsondx
X: https://x.com/RichardsonDx

## License

MIT. See LICENSE.
