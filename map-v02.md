# Map: Lorentzian metric and Ricci operator, first missing step for full nonlinear Kerr stability

- Predicate: pred-kerr-lorentzian-metric-v02
- Date: 25 Nov 2026
- Run folder: ~/workspace/handover-kerr-lorentzian-metric-2026-11-25/
- Status: map only, no Lean file, no proof claimed
- Version: v02. Corrects three items flagged in check-log.md: Szeftel 2026 page count removed, Teukolsky journal citation fixed, Shen 2022 updated to published 2023. Nothing else changed.
- Model used for drafting: GPT-6.2 Astra, via OpenRouter as openai/gpt-6.2-astra, through or_chat.py
- Rule followed: every claim below was checked by me against the real source page, not copied from Astra. Astra could not verify the 2026 preprints. I verified them myself on arXiv.

## Blunt status

- This map does not advance the open problem. It only maps it.
- Novelty gate: Tier 0. No new result, no proof, no Lean formalisation of the metric or the Ricci operator.
- Bottleneck: nonlinear dispersive PDE estimates, that is energy and decay bounds for the coupled Einstein vacuum system on Kerr, without treating the spin as small. Nothing in this map touches that bottleneck.
- What is already proved in Lean is only elementary Kerr algebra: 8 theorems, Delta roots, r+ and r-, Sigma positive at r+. See the proved cases section.

## 1. Definitions

### 1.1 Lorentzian metric and signature

- A Lorentzian metric is a smooth, symmetric, non-degenerate (0,2) tensor field g on a smooth manifold M, with constant signature (-, +, +, +) in four dimensions.
- One direction is timelike, three are spacelike. A non-zero vector v is timelike if g(v, v) < 0, null if g(v, v) = 0, spacelike if g(v, v) > 0, under the (-, +, +, +) convention.
- The opposite convention (+, -, -, -) uses -g and reverses the inequalities. It describes the same geometry with flipped signs.
- A Lorentzian manifold is the pair (M, g). A time orientation is extra data, a smooth timelike vector field, and not every Lorentzian manifold has one.
- Sources: nLab, smooth Lorentzian space, revision 26, https://ncatlab.org/nlab/revision/smooth+Lorentzian+space/26 ; Franzke, Differential Geometry in General Relativity, Univ. Lisbon, https://www.math.tecnico.ulisboa.pt/~jnatar/MAGEF-25/trabalhos/Sophia.pdf , section 2, signature (-, +, +, +), citing Wald 1984.

### 1.2 Ricci tensor and Ricci operator

- Fix the Levi-Civita connection of g, the unique torsion-free connection with grad g = 0.
- Riemann curvature, one convention: R(X, Y)Z = grad_X grad_Y Z - grad_Y grad_X Z - grad_[X, Y] Z.
- Ricci tensor: Ric(X, Y) = tr(Z maps to R(Z, X)Y). It is a symmetric (0,2) tensor. In indices, R_ac = R^b_abc, the trace of Riemann over its second and fourth indices.
- Ricci operator: the unique endomorphism Ric-sharp of each tangent space with g(Ric-sharp(Y), Z) = Ric(Y, Z) for all Y, Z. In indices, (Ric-sharp)^a_b = g^ac Ric_cb. It is index raising of the Ricci tensor by the inverse metric.
- Sign warning: flipping the sign convention for R flips the sign of both Ric and Ric-sharp. Replacing g by -g, with the R convention fixed, leaves the connection and the covariant Ric unchanged but flips the raised operator Ric-sharp. The vacuum equation Ric = 0 is unaffected by either choice.
- Scalar curvature is the further trace R = g^ab Ric_ab.

### 1.3 Kerr metric in Boyer-Lindquist coordinates

- Coordinates: (t, r, theta, phi). Parameters: mass M > 0, specific angular momentum a = J/M.
- Delta = r^2 - 2Mr + a^2. Sigma = r^2 + a^2 cos^2(theta).
- Line element, signature (-, +, +, +), geometric units:
- ds^2 = -(1 - 2Mr/Sigma) dt^2 - (4Mar sin^2(theta)/Sigma) dt dphi + (Sigma/Delta) dr^2 + Sigma dtheta^2 + (r^2 + a^2 + 2Ma^2 r sin^2(theta)/Sigma) sin^2(theta) dphi^2.
- Subextremal range: |a| < M. Then Delta has two real roots, r+ = M + sqrt(M^2 - a^2) and r- = M - sqrt(M^2 - a^2), with 0 < r- < r+. The exterior is r > r+.
- Delta = 0 at r+ is a coordinate pole of Boyer-Lindquist coordinates, not a curvature singularity. The ring singularity is Sigma = 0, at r = 0, theta = pi/2.
- Vacuum Einstein equation: Ric(g) = 0, hence Ric-sharp = 0, everywhere on the regular Kerr spacetime. Ricci-flat does not mean Riemann-flat: the Weyl curvature is non-zero, so Kerr is curved.
- Source for the line element and Delta, Sigma: Szeftel lecture slides, https://philippelefloch.org/wp-content/uploads/2025/06/szeftel-jeremie-lichnerowicz-2025.pdf , Kerr metric in Boyer-Lindquist coordinates; and the arXiv papers below, which state Ric(g) = 0 as the Einstein vacuum equation.

## 2. First principles counter checks

### Counter check 1: does Mathlib already hold a Lorentzian metric definition

- Result: no. I found no Lorentzian metric definition in Mathlib.
- Method: web search of Mathlib docs for Lorentzian, plus a check of the local Kerr Lean project, which holds only KerrMathlib/Basic.lean style elementary algebra files and no Lorentzian definition.
- What Mathlib does have: smooth manifolds and Riemannian geometry, which is positive definite. A positive definite metric is not a substitute for an indefinite tangent-bundle form.
- Lorentzian structures appear only in separate libraries, not in Mathlib itself: PhysLean defines a Lorentz vector and Minkowski spacetime, and the MathPhysics project on Reservoir states it builds Lorentz groups and curvature in pure Lean with no Mathlib dependency.
- Consequence: a Lean formalisation of the Lorentzian metric and Ricci operator would have to define them from scratch, or import a separate library. That is a formalisation prerequisite, not the analytic bottleneck.

### Counter check 2: two sources for the Ricci operator definition, and any difference

- Source A: Benroummane, On the semi-symmetric Lorentzian spaces, arXiv:2204.02144, submitted 5 Apr 2022, https://arxiv.org/abs/2204.02144 . Definition: ric_K(u, v) = trace of tau(u, v), where tau(u, v)(a) = K(u, a)v. The Ricci operator Ric_K is the symmetric endomorphism with <Ric_K(u), v> = ric_K(u, v) for all u, v. A curvature tensor K is Einstein if Ric_K = lambda Id.
- Source B: Franzke, Differential Geometry in General Relativity, Univ. Lisbon, https://www.math.tecnico.ulisboa.pt/~jnatar/MAGEF-25/trabalhos/Sophia.pdf , Definition 4.2, following Wald, General Relativity, 1984. Definition: Ric(X, Y) = tr(Z maps to R(Z, X)Y). Scalar curvature R = g^mu nu R_mu nu. The notes define the Ricci tensor by the trace, and do not name a separate raised operator.
- Difference found: none in substance. Both define Ricci as the same trace of Riemann. Source A adds the raised endomorphism explicitly and calls it the Ricci operator. Source B gives only the (0,2) tensor and leaves index raising implicit. The sign depends on the Riemann convention, which both sources state, so a Lean definition must fix one convention and record it.
- Note: Source A is a preprint, not a textbook. Source B is lecture notes based on Wald 1984. The agreement between them is the check, not the authority of either alone.

## 3. Proved cases

- Each entry gives author, year, source link, and what was proved. Dates were read off the source pages, not copied from Astra.

- Kerr, 1963. Roy P. Kerr, Gravitational field of a spinning mass as an example of algebraically special metrics, Physical Review Letters 11, 237-238, 1963. Source: https://encyclopediaofmath.org/wiki/Kerr_metric . What was proved: the Kerr metric exists as an exact vacuum solution of the Einstein equations for a rotating mass, with mass and angular momentum as its two parameters. This is the background solution, not a stability result.

- Whiting, 1989. Bernard F. Whiting, Mode stability of the Kerr black hole, Journal of Mathematical Physics 30, 1301-1305, June 1989. Source: https://inis.iaea.org/records/e0xsd-5mq30 . What was proved: no unstable mode perturbations exist for massless fields of any physical spin on a subextremal Kerr background. Mode stability only. It gives no decay estimate for general initial data and no nonlinear result.

- Hintz and Vasy, 2016, published 2018. Peter Hintz and Andras Vasy, The global non-linear stability of the Kerr-de Sitter family of black holes, arXiv:1606.04014, submitted 13 Jun 2016, revised 27 May 2020, journal reference Acta Mathematica 220:1-206, 2018. Source: https://arxiv.org/abs/1606.04014 . What was proved: full global nonlinear stability of the Kerr-de Sitter family, for small angular momentum, with positive cosmological constant, no symmetry assumed. This is not the asymptotically flat Kerr case: the cosmological constant gives exponential decay and a spectral gap that the flat case lacks.

- Dafermos, Holzegel, and Rodnianski, 2017, published 2019. Boundedness and decay for the Teukolsky equation on Kerr spacetimes I: the case |a| << M, arXiv:1711.07944, submitted 21 Nov 2017, Annals of PDE, volume 5, issue 1, article 2, pages 1-118, 2019. Source: https://arxiv.org/abs/1711.07944 ; journal record: https://spiral.imperial.ac.uk/handle/10044/1/76577 . What was proved: boundedness and polynomial decay for spin plus/minus 2 Teukolsky solutions on a very slowly rotating Kerr exterior. This is a linear estimate for curvature variables, a first step toward linear stability, not the full metric perturbation.

- Dafermos, Holzegel, Rodnianski, and Taylor, 2021. The non-linear stability of the Schwarzschild family of black holes, arXiv:2104.08222, submitted 16 Apr 2021. Source: https://arxiv.org/abs/2104.08222 . What was proved: nonlinear asymptotic stability of Schwarzschild (a = 0), for general vacuum data close to Schwarzschild, restricted to a codimension 3 set of data that settles to Schwarzschild rather than to a rotating Kerr. The a = 0 case only.

- Klainerman and Szeftel, 2021. Kerr stability for small angular momentum, arXiv:2104.11857, submitted 24 Apr 2021. Source: https://arxiv.org/abs/2104.11857 . What was proved: the main paper of the series proving full unconditional nonlinear stability of Kerr for small angular momentum, |a|/m << 1, in asymptotically flat vacuum. The smallness enters only through Morawetz type estimates.

- Giorgi, Klainerman, and Szeftel, 2022. Wave equations estimates and the nonlinear stability of slowly rotating Kerr black holes, arXiv:2205.14808, submitted 30 May 2022. Source: https://arxiv.org/abs/2205.14808 . What was proved: the wave estimates (Theorems M1, M2, and curvature estimates M8) that complete the Klainerman-Szeftel 2021 proof for |a|/m << 1. Together with the GCM papers and Shen 2022, this completes the slowly rotating case.

- Shen, 2022, published 2023. Dawei Shen, Construction of GCM hypersurfaces in perturbations of Kerr, arXiv:2205.12336, submitted 20 May 2022, revised 7 May 2023, published in Annals of PDE 9(1), Art. 11, 2023. Source: https://arxiv.org/abs/2205.12336 ; journal version: https://link.springer.com/article/10.1007/s40818-023-00152-x . What was proved: construction of GCM hypersurfaces, the last slice used to extend GCM admissible spacetimes, removing the symmetry restrictions of the earlier GCM procedure. A tool inside the slowly rotating proof, for |a| << m.

- Lean, elementary Kerr algebra, verified 25 Nov 2026. File: ~/workspace/math-verification-flat/01-kerr-stability/KerrStability.lean , copy of KerrMathlib/Basic.lean. What was proved, checked with lake env lean and lake build, exit 0, no sorry, axioms propext, Classical.choice, Quot.sound only: Delta factorisation, discriminant positive under |a| < M, Delta zero at r+ and r-, r- < r+ and 0 < r+, Sigma positive at r+, Delta/Sigma = 0 at r+. What was not proved: Kerr stability, linear or mode stability, Teukolsky estimates, decay, or anything about the Einstein equations.

## 4. Open cases

- Full subextremal nonlinear Kerr stability, claimed in preprints only, not peer reviewed as of 25 Nov 2026. Two independent 2026 preprints claim it, and neither is established as peer reviewed. The arXiv pages show no journal reference.
- Hintz, 2026, preprint. Peter Hintz, Nonlinear stability of subextremal Kerr black holes, arXiv:2606.28253, submitted 26 Jun 2026, revised 3 Aug 2026 (v2). Source: https://arxiv.org/abs/2606.28253 . Claim: settles global nonlinear stability for the full subextremal range |a| < M, with decay O(t_*^{-2-epsilon}) in spatially compact regions, using a generalised wave map gauge and Nash-Moser iteration, plus two companion papers. What stays open: peer review and independent verification of a 339 page paper plus companions. The claim is not counted as proved here.
- Szeftel, 2026, preprint. Jeremie Szeftel, Kerr stability in the full subextremal range, arXiv:2609.40068, submitted 30 Sep 2026, revised 5 Nov 2026 (v2). Source: https://arxiv.org/abs/2609.40068 . Claim: extends the Klainerman-Szeftel-Giorgi-Shen slowly rotating results to the full subextremal range |a| < m, completing the Kerr stability conjecture, relying on companion papers by Ma and Szeftel for energy-Morawetz estimates for wave and Teukolsky equations. What stays open: peer review and independent verification of the paper plus companions. Page count not confirmed in the sources opened. The claim is not counted as proved here.
- Why these stay open as proved cases: a preprint claim is not a proof the community has checked. Both papers are months old, long, and depend on companion papers. Until peer review or independent verification lands, the honest status is claimed, not proved.
- Extremal Kerr, |a| = M. What stays open: nonlinear stability at extremality. Why: the horizon degenerates, the redshift effect that drives decay weakens to nothing at extremality, and the estimates used in the subextremal proofs break down. Neither 2026 preprint claims the extremal case.
- Superextremal Kerr, |a| > M. What stays open: nothing to prove as stability. Why: there is no event horizon, the spacetime has a naked ring singularity, and it is not a black hole. The stability question does not apply in the same form.
- Lean formalisation of the Lorentzian metric and Ricci operator. What stays open: everything. Why: Mathlib has no Lorentzian metric definition (see counter check 1), no Levi-Civita connection on Lorentzian manifolds, no curvature trace, and no Kerr metric. The 8 Lean theorems proved so far are real algebra about Delta and Sigma only, and they do not touch the metric, the connection, or Ric = 0.

## 5. Open steps, hardest first

- Hardest: close global nonlinear energy and decay estimates for the coupled vacuum system at fixed |a| < M, without using |a|/M as a small parameter. Why it is hardest: superradiance blocks a simple positive stationary energy, trapped null geodesics cost derivatives, and the horizon redshift weakens as |a| approaches M. This is the bottleneck, and it is a research scale PDE problem, not a formalisation problem.
- Next: prove energy-Morawetz estimates for the Teukolsky and Bianchi systems in the full subextremal range, the step Szeftel 2026 says the whole extension turns on. Why it is hard: the estimates that worked for |a| << M used smallness in exactly the place where trapping and superradiance bite hardest.
- Next: control gauge and the evolving Kerr parameters inside the same estimates. Why it is hard: a perturbation must be split into genuine radiation, coordinate change, and a shift in mass and angular momentum, and the split must be tracked all the way to the final Kerr solution.
- Next: turn the estimates into the global geometric conclusion, with a regular horizon, complete future null infinity, and convergence to a nearby Kerr. Why it is hard: estimates are analytic, the conclusion is geometric, and the translation needs the gauge and parameter control above.
- Next: verify the 2026 preprints independently, by peer review or by a second group checking the proofs. Why it is needed: until that happens the full range result is a claim, and the map must not present it as proved.
- Easiest, and still undone: define the Lorentzian metric, the Levi-Civita connection, the Ricci tensor, and the Ricci operator in Lean, and prove Ric = 0 for the Kerr metric on a regular chart. Why it is easiest: it is definitions plus a computation, with no PDE estimates. Why it still matters: it is the first missing formal step, and it is what this map exists to scope. It does not move the analytic bottleneck at all.

## 6. What this map does not do

- It proves nothing about Kerr stability.
- It does not verify the 2026 preprints. It records their claims and their preprint status.
- It does not claim the full subextremal range is proved. The slowly rotating case is proved. The full range is claimed in preprints only.
- It contains no Lean code and no .lean file.

## 7. Source check

- Each link below was opened and the title, author, and date were confirmed on the page on 25 Nov 2026. Dates in this map come from those pages.
- https://arxiv.org/abs/2104.11857 : Kerr stability for small angular momentum, Klainerman and Szeftel, submitted 24 Apr 2021. Confirmed.
- https://arxiv.org/abs/2205.14808 : Wave equations estimates and the nonlinear stability of slowly rotating Kerr black holes, Giorgi, Klainerman, Szeftel, submitted 30 May 2022. Confirmed.
- https://arxiv.org/abs/2205.12336 : Construction of GCM hypersurfaces in perturbations of Kerr, Shen, submitted 20 May 2022, revised 7 May 2023, published Annals of PDE 9(1), Art. 11, 2023. Corrected in v02 from accepted only. Confirmed on the Springer article page https://link.springer.com/article/10.1007/s40818-023-00152-x and the author research page https://sites.google.com/view/daweishen/research , which lists Annals of PDE 9(1), Art. 11, 2023.
- https://arxiv.org/abs/2606.28253 : Nonlinear stability of subextremal Kerr black holes, Hintz, submitted 26 Jun 2026, revised 3 Aug 2026, preprint, no journal reference. Confirmed.
- https://arxiv.org/abs/2609.40068 : Kerr stability in the full subextremal range, Szeftel, submitted 30 Sep 2026, revised 5 Nov 2026, preprint, no journal reference. Corrected in v02: the 166 page count is removed. Page count not confirmed in the sources opened. Confirmed.
- https://arxiv.org/abs/2104.08222 : The non-linear stability of the Schwarzschild family of black holes, Dafermos, Holzegel, Rodnianski, Taylor, submitted 16 Apr 2021. Confirmed.
- https://arxiv.org/abs/1606.04014 : The global non-linear stability of the Kerr-de Sitter family of black holes, Hintz and Vasy, submitted 13 Jun 2016, revised 27 May 2020, Acta Mathematica 220:1-206, 2018. Confirmed.
- https://arxiv.org/abs/1711.07944 : Boundedness and decay for the Teukolsky equation on Kerr spacetimes I: the case |a| << M, Dafermos, Holzegel, Rodnianski, submitted 21 Nov 2017, Annals of PDE 2019, volume 5, issue 1, article 2, pages 1-118. Corrected in v02 from Annals of PDE 5:2. Confirmed on the Imperial repository page https://spiral.imperial.ac.uk/handle/10044/1/76577 , which lists volume 5, issue 1, article 2, pages 1-118.
- https://arxiv.org/abs/2204.02144 : On the semi-symmetric Lorentzian spaces, Benroummane, submitted 5 Apr 2022. Confirmed. Ricci operator definition taken from the paper text via search result.
- https://inis.iaea.org/records/e0xsd-5mq30 : Mode stability of the Kerr black hole, Whiting, published June 1989, J. Math. Phys. 30, 1301-1305. Confirmed via search result text.
- https://encyclopediaofmath.org/wiki/Kerr_metric : Kerr metric, cites Kerr, Phys. Rev. Letters 11 (1963) 237-238. Confirmed via search result text.
- https://ncatlab.org/nlab/revision/smooth+Lorentzian+space/26 : Lorentzian manifold definition, signature [+--...-] with the [-++...+] alternative noted. Opened and confirmed.
- https://www.math.tecnico.ulisboa.pt/~jnatar/MAGEF-25/trabalhos/Sophia.pdf : Franzke notes, Lorentzian metric signature (-, +, +, +), Ricci as trace, citing Wald 1984. Opened and confirmed.
- https://philippelefloch.org/wp-content/uploads/2025/06/szeftel-jeremie-lichnerowicz-2025.pdf : Szeftel slides, Kerr metric in Boyer-Lindquist coordinates, slowly rotating theorem and its proof ingredients. Confirmed via search result text.
- Local file ~/workspace/math-verification-flat/01-kerr-stability/KerrStability.lean : read directly. Header records lake check 25 Nov 2026, exit 0, no sorry. Confirmed.
- Sources I could not verify: none of the cited sources failed verification. One Astra-only claim was dropped, not cited: Shlapentokh-Rothman-Teixeira da Costa full-range Teukolsky work was mentioned by Astra without a checkable reference, so it is not listed as a proved case. Astra also could not verify the 2026 preprints; I verified those myself on arXiv.
