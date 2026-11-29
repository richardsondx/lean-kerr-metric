# Check log v02: map-v02.md spot check

- Date: 25 Nov 2026 (checked 26 Nov 2026, 01:11 UTC)
- Verifier: fresh verifier, not the author of map.md or map-v02.md
- Files checked: map.md, map-v02.md, check-log.md
- Scope: only the three fix cycle 1 corrections and the diff. P1-P4 were already PASS on map.md and were not rechecked.
- Verdict: PASS. map-v02.md is correct on all three corrections.

## Diff result

- I ran diff -u map.md map-v02.md myself.
- Only five hunks changed: one header line, the Teukolsky line, the Shen line, the Szeftel line, and three source check lines.
- Nothing else changed. No other claim, date, or link was touched.

## Correction 1: Szeftel 2026 page count removed: PASS

- map.md said "a 166 page paper". map-v02.md says "Page count not confirmed in the sources opened" and drops the number in both places it appeared.
- I opened https://arxiv.org/abs/2609.40068 myself. The opened page has no comments line and no page count anywhere in its 211 lines. Title, author, submitted 30 Sep 2026, revised 5 Nov 2026 (v2) all match.
- The removal is correct: the number was not verifiable from the opened page.

## Correction 2: Teukolsky citation fixed: PASS

- map.md said "Annals of PDE 5:2, 2019". map-v02.md says "Annals of PDE, volume 5, issue 1, article 2, pages 1-118, 2019" and adds the Imperial record link.
- I opened https://spiral.imperial.ac.uk/handle/10044/1/76577 myself. It lists: "Annals of PDE, 2019, 5 (1), pp.1-118", "Volume, 5, Issue, 1", "Start Page, 1, End Page, 118", "Article Number, 2", "Date Issued, 2019-06-01".
- Every element of the corrected citation matches the Imperial record exactly.

## Correction 3: Shen published 2023: PASS

- map.md said "accepted in Annals of PDE per the arXiv comment". map-v02.md says "published in Annals of PDE 9(1), Art. 11, 2023" and adds the Springer link.
- I opened https://link.springer.com/article/10.1007/s40818-023-00152-x myself. Its citation line reads: "Shen, D. Construction of GCM Hypersurfaces in Perturbations of Kerr. Ann. PDE 9, 11 (2023)." It also lists "Published: 30 May 2023".
- Volume 9, article 11, 2023 matches the corrected citation.

## The Szeftel 166 pages claim: checked, not confirmed from the opened page

- The task noted a deviation: a browser.search snippet showed a comments line reading "166 pages, 2 figures", but the opened arXiv page contained no 166. I reproduced both halves myself.
- browser.open on https://arxiv.org/abs/2609.40068 (crawled 26 Nov 2026, 01:06 UTC): no comments line, no "166" in the full 211 line text. FAIL to confirm from the opened page.
- browser.search for the same arXiv ID: result 0 shows "| Comments: | 166 pages, 2 figures. v2: fixed typos and updated introduction |". The snippet DOES show 166.
- Finding: the two sources disagree in what they display. The search index carries the arXiv comments metadata, the live page fetch does not show it. So 166 is plausibly real arXiv metadata, but it is not confirmed by the opened page.
- map-v02.md handles this correctly. It says "Page count not confirmed in the sources opened", which is true of the opened sources, and it no longer asserts the number. No change to map-v02.md is needed on this point. If a later check confirms 166 from the PDF or the arXiv API, the number could be restored with that source named.

## Format checks

- No em dash in map-v02.md. Checked with grep, zero matches.
- No Lean code in map-v02.md. No code fences, no .lean file created. Mentions of Lean are descriptive only: the existing elementary Kerr algebra verification and the scope statement that the map "contains no Lean code and no .lean file".
- No proof claim. Header says "Status: map only, no Lean file, no proof claimed". Both 2026 preprints are stated as "not counted as proved here".

## Gaps

- None that affect the verdict. The Szeftel page count stays unconfirmed from opened pages, which map-v02.md already states plainly.
- P1-P4 were not rechecked here, per scope. They were already PASS on map.md and the diff shows no change to the lines they cover.
