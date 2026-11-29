# Check log: map.md vs pred-kerr-lorentzian-metric-v02

- Verifier: independent checker, not the map author
- Date: 25 Nov 2026
- Map checked: ~/workspace/handover-kerr-lorentzian-metric-2026-11-25/map.md
- Predicate: pred-kerr-lorentzian-metric-v02
- Rule: map only, no Lean file, no proof claimed
- Method: I re-opened the cited source links myself. I did not take the map section 7 list on trust.

## Verdicts

- P1, definitions with sources and dates: PASS. Evidence: section 1 names the Lorentzian metric, signature (-, +, +, +), and the Ricci operator, sourced to nLab rev 26, Franzke notes citing Wald 1984, and Benroummane arXiv:2204.02144 dated 5 Apr 2022. Note: nLab rev 26 carries no date in the map, and the Franzke notes carry no standalone date, only the Wald 1984 citation.
- P2, proved cases with author, year, and what was proved: PASS. Evidence: 9 entries in section 3, each with author, year, source link, and what was proved. I confirmed the title, author, and date of each arXiv entry I opened.
- P3, open cases with what stays open and why: PASS. Evidence: section 4 lists full subextremal (Hintz and Szeftel 2026 preprints), extremal, superextremal, and Lean formalisation, each with what stays open and why.
- P4, open steps hardest first with the bottleneck named: PASS. Evidence: section 5 orders steps from hardest to easiest, opens with global nonlinear energy and decay estimates at fixed |a| < M, and names the bottleneck as nonlinear dispersive PDE estimates, energy and decay bounds for Kerr stability.
- P5: not judged here. The coordinator writes the final report.

## Counter checks in map section 2

- Counter check 1, Mathlib has no Lorentzian metric: CONFIRMED. My own searches found no Lorentzian definition in Mathlib docs or in the mathlib4 repo. Search results showed only metric spaces and Riemannian vector bundles. PhysLean defines Lorentz.Vector and SpaceTime separately, which supports the map claim that Lorentzian structures live in separate libraries, not in Mathlib. Limit: a web search cannot prove a negative exhaustively, but two independent searches returned no Mathlib hit.
- Counter check 2, the two Ricci sources agree in substance: CONFIRMED. I opened the Benroummane PDF and read the formula verbatim: ric_K(u, v) = trace of tau(u, v), tau(u, v)(a) = K(u, a)v, and Ric_K is the symmetric endomorphism with <Ric_K(u), v> = ric_K(u, v). I opened the Franzke PDF and read Definition 4.2 verbatim: Ric(X, Y) = tr(Z maps to R(Z, X)Y). Both define Ricci as the same trace of Riemann. Benroummane adds the raised operator explicitly. Franzke gives only the (0,2) tensor. No difference in substance.

## Sources I re-opened myself

- arXiv 2104.11857: PASS. Title Kerr stability for small angular momentum, Klainerman and Szeftel, submitted 24 Apr 2021. Abstract matches the map: small angular momentum enters only through Morawetz type estimates.
- arXiv 2205.14808: PASS. Title Wave equations estimates and the nonlinear stability of slowly rotating Kerr black holes, Giorgi, Klainerman, Szeftel, submitted 30 May 2022. Abstract confirms Theorems M1, M2, and M8.
- arXiv 2606.28253: PASS. Title Nonlinear stability of subextremal Kerr black holes, Hintz, submitted 26 Jun 2026, revised 3 Aug 2026 (v2). No journal reference shown. Abstract matches the map: full subextremal range, decay O(t_*^{-2-epsilon}), wave map gauge, Nash-Moser, two companion papers.
- arXiv 2609.40068: PASS. Title Kerr stability in the full subextremal range, Szeftel, submitted 30 Sep 2026, revised 5 Nov 2026 (v2). No journal reference shown. Abstract matches the map: extends the slowly rotating results to |a| < m, relies on Ma and Szeftel companion papers for energy-Morawetz estimates.
- arXiv 2204.02144: PASS. Title On the semi-symmetric Lorentzian spaces, Benroummane, submitted 5 Apr 2022. I opened the PDF text and confirmed the Ricci operator definition verbatim, which is stronger than the map section 7 note that it came via search result.
- arXiv 2104.08222: PASS. Title The non-linear stability of the Schwarzschild family of black holes, Dafermos, Holzegel, Rodnianski, Taylor, submitted 16 Apr 2021. Abstract confirms the codimension 3 restriction.
- arXiv 1711.07944: PASS. Title Boundedness and decay for the Teukolsky equation on Kerr spacetimes I, Dafermos, Holzegel, Rodnianski, submitted 21 Nov 2017. The map section 7 said this abstract page was not opened separately. I opened it, so that note is now out of date, not wrong.
- arXiv 1606.04014: PASS. Title The global non-linear stability of the Kerr-de Sitter family of black holes, Hintz and Vasy, submitted 13 Jun 2016, revised 27 May 2020. Journal reference Acta Mathematica 220:1-206, 2018, confirmed by search.
- arXiv 2205.12336: PASS. Title Construction of GCM hypersurfaces in perturbations of Kerr, Shen, submitted 20 May 2022, revised 7 May 2023. Published in Annals of PDE 9(1), Art. 11, 2023, confirmed by search. The map says only accepted, which understates it. No error.
- nLab smooth Lorentzian space rev 26: PASS. Definition, signature [+--...-] with [-++...+] noted as the alternative, and the time orientation note. Matches map section 1.1.
- Franzke PDF, Differential Geometry in General Relativity: PASS. Definition 2.1 and 2.2 give the Lorentzian metric with signature (-, +, +, +). Definition 4.2 gives Ricci as the trace. Cites Wald 1984.
- Szeftel slides PDF: PASS. Kerr metric in Boyer-Lindquist coordinates, Delta and Sigma, Ric = 0 as the vacuum equation, slowly rotating theorem and its proof ingredients, outlook naming the full subextremal range and the extremal case as open.
- Encyclopedia of Mathematics, Kerr metric: PASS. Cites Kerr, Phys. Rev. Letters 11 (1963) 237-238.
- Whiting 1989: PASS by search, not by opening the INIS page itself. University of Florida, OUCI, and INSPIRE all confirm Mode stability of the Kerr black hole, J. Math. Phys. 30, 1301-1305, 1989, with no unstable modes for massless fields. The INIS link itself was not re-opened.
- Local Lean file ~/workspace/math-verification-flat/01-kerr-stability/KerrStability.lean: PASS on existence and contents. File exists, header records the 25 Nov 2026 lake check, exit 0, no sorry. I counted 8 theorem declarations, matching the map. The grep count of 1 for sorry is the header comment saying no sorry, not a sorry in code. I did not re-run lake build, so the build claim is read from the header, not re-proved by me.
- PhysLean: PASS by search. SpaceTime d is an abbreviation for Lorentz.Vector d, with Minkowski spacetime. Supports the map counter check 1 note.

## Gaps and flags

- Szeftel 2026 page count NOT CONFIRMED. The map says a 166 page paper. I found no page count for arXiv:2609.40068 in the pages I opened. Hintz 339 pages IS confirmed, from the arXiv comments line, 339 pages, 21 figures.
- Teukolsky journal citation is ambiguous, not wrong. The map says Annals of PDE 5:2, 2019. The Imperial repository says volume 5, issue 1, article 2, pages 1-118. The 2 reads as the article number, so the map is consistent if 5:2 means article 2.
- Klainerman-Szeftel 2021 and Giorgi-Klainerman-Szeftel 2022 are listed as proved cases citing arXiv only, with no journal reference in the map. The map does not call them peer reviewed, so this is not a misrepresentation. Their publication status was not confirmed by me. An April 2023 AMS Notices piece said they were under peer review at that time.
- No preprint is presented as peer reviewed. Hintz 2026 and Szeftel 2026 are both labelled preprint and explicitly not counted as proved.
- No proof claim about Kerr stability anywhere in the map. The blunt status says the map does not advance the open problem. The only proved items are literature results and 8 elementary Lean algebra theorems, scoped as Delta and Sigma algebra only.
- No em dash in map.md. Grep count is 0.
- No Lean code in map.md. The map mentions .lean file paths as citations and states in section 6 that it contains no Lean code and no .lean file. That statement holds for code content.
- No motte-and-bailey framing found. The map keeps proved, claimed, and open cases in separate sections.
- The map dropped the Shlapentokh-Rothman-Teixeira da Costa full-range Teukolsky work for lack of a checkable reference. The Szeftel slides I opened do cite that line of work, so the map choice is conservative, not an error.

## Bottom line

- P1 PASS, P2 PASS, P3 PASS, P4 PASS.
- Both counter checks confirmed with my own searches and page reads.
- 15 sources re-checked by me. 13 pass by direct page open, Whiting passes by search, the Lean file passes by direct read.
- Open items for the coordinator: the Szeftel 166 page count is unconfirmed, and the lake build claim was read from the file header, not re-run.
