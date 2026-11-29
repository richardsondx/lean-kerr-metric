# Verdict v01: stage2-kerr-lorentzian-metric-2026-11-25-01, map-only v02

- Judge: fresh judge, not the generator and not the verifier.
- Date: 26 Nov 2026.
- Predicate: pred-kerr-lorentzian-metric-v02.
- Map judged: map-v02.md.
- Final report judged: final-report.md.
- Verdict: DONE.

## P1 to P5

- P1, definitions with sources and dates: PASS. Map section 1 names the Lorentzian metric, signature (-, +, +, +), and the Ricci operator, sourced to Franzke notes citing Wald 1984 and to Benroummane arXiv:2204.02144 dated 5 Apr 2022.
- P2, proved cases with author, year, and what was proved: PASS. Map section 3 lists 9 entries, each with author, year, source link, and what was proved, from Kerr 1963 to the Lean elementary algebra entry.
- P3, open cases with what stays open and why: PASS. Map section 4 lists 4 open cases, full subextremal, extremal, superextremal, and Lean formalisation, each with what stays open and why.
- P4, open steps hardest first with the bottleneck named: PASS. Map section 5 opens with global nonlinear energy and decay estimates at fixed |a| < M and names the bottleneck as nonlinear dispersive PDE estimates, energy and decay bounds.
- P5, final report claims no proof unless it touches the bottleneck: PASS. Final report Result says the map does not prove anything and does not advance the open problem, and it names the first missing formal step while saying that step does not move the analytic bottleneck.

## Sources spot-checked by the judge

- arXiv:2104.11857: PASS. Title Kerr stability for small angular momentum, authors Klainerman and Szeftel, submitted 24 Apr 2021. Matches map-v02.md.
- arXiv:2606.28253: PASS. Title Nonlinear stability of subextremal Kerr black holes, author Peter Hintz, submitted 26 Jun 2026, revised 3 Aug 2026, no journal reference shown. Matches map-v02.md.
- arXiv:2609.40068: PASS. Title Kerr stability in the full subextremal range, author Jeremie Szeftel, submitted 30 Sep 2026, revised 5 Nov 2026, no journal reference shown. Matches map-v02.md. The opened page shows no comments line and no page count.
- arXiv:2205.12336: PASS on arXiv facts. Title Construction of GCM hypersurfaces in perturbations of Kerr, author Dawei Shen, submitted 20 May 2022, revised 7 May 2023. Matches map-v02.md. The 2023 journal publication was verified by the spot checker on the Springer page, not re-opened by this judge.

## Final report order and readability

- Order check: PASS. Final report sections run Result, Evidence, Units, Kit, Gaps, Cost and envelope, Next step, in that exact order.
- Kit check: PASS. The Kit section names the Research brief kit, draft, workspace/handover-v1/kits/research-brief/, and it sits before the Gaps section.
- Readability check: PASS. No readability break found in final-report.md. Short bullets throughout, no dense paragraph, no unexplained internal label.
- Em dash check: PASS. Grep count is 0 in map-v02.md and 0 in final-report.md, and 0 across the run folder.

## Map only, no proof, no preprint as peer reviewed

- Lean file check: PASS. No .lean file exists in the run folder. Find returned nothing.
- Lean code check: PASS. Map-v02.md holds no Lean code. It mentions Lean only as description and scope.
- Proof claim check: PASS. No proof of Kerr stability is claimed anywhere. Map section 6 says it proves nothing about Kerr stability.
- Preprint check: PASS. Hintz 2026 and Szeftel 2026 are both labelled preprint, explicitly not counted as proved, with no journal reference shown.
- Motte-and-bailey check: PASS. Proved, claimed, and open cases stay in separate sections.
- Counts check: PASS. Final report says 9 proved cases and 4 open cases. Map-v02.md section 3 holds 9 entries and section 4 holds 4 open cases.
- Diff check: PASS. Diff of map.md against map-v02.md shows only the three corrections from check-log.md, Szeftel page count removed, Teukolsky citation fixed, Shen published 2023, plus the header and source check lines that record them.

## Gaps, by name

- Szeftel 2026 page count unconfirmed from opened pages. Map-v02.md already states this plainly. Final report Gaps records it too.
- Klainerman-Szeftel 2021 and Giorgi 2022 journal status unconfirmed. Map-v02.md does not call them peer reviewed. Final report Gaps records it too.
- nLab revision 26 date not stated in map-v02.md. The definitions still carry dated sources, Wald 1984 and Benroummane 2022, so this does not fail P1.
- Lean lake build claim not re-run. The checker read it from the file header and counted 8 theorem declarations. This judge did not re-run it either.
- Wall time per unit not recorded. Budget ledger and final report say so plainly and fill in no guessed total.

## Cost and envelope

- Cost cap: $4 hard cap. Cost spent: $0 reported. No breach.
- Fix attempts used: 1 of 5.
- No push, no post, no email, no deploy, no repo edit.

## Why DONE, not NOT DONE

- Every predicate check P1 to P5 passes on the artifacts and on the judge spot checks.
- The gaps listed above are recorded openly in the map and the final report. None of them is a predicate failure. No gap was turned into a pass.
- The open problem stays open, and the verdict is about the map only, not about Kerr stability.
