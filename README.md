# lean-kerr-metric

Part of **Physics in Lean**, a series of Mathlib libraries for physics. The program hub is [physics-in-lean](https://github.com/richardsondx/physics-in-lean) (private).

## Scope, stated plainly

This repo is a **map only**, Tier 0. It proves nothing.

It lists what Lean needs to build the Kerr metric in Lorentzian signature: the Lorentzian metric, the signature, the Levi-Civita connection, the Ricci tensor, and the Ricci operator. The map lists 9 proved cases and 4 open cases.

The first missing formal step is to define the Lorentzian metric, Levi-Civita connection, Ricci tensor, and Ricci operator in Lean, then prove Ric = 0 for Kerr.

## What it does not do

- It does not advance the open problem. It only maps it.
- It does not prove Kerr stability, linear or nonlinear.
- It holds no Lean file.
- It claims no open problem as proved.

Those items stay open. See [map-v02.md](map-v02.md).

## Files

- `map-v02.md`: the map, v02. It supersedes the earlier map.
- `final-report.md`: the run report, 25 Nov 2026.
- `check-log.md`: the checker re-opened 15 sources.
- `check-log-v02.md`: the spot checker re-opened 3 correction sources.
- `verdict-v01.md`: judge verdict, DONE, on pred-kerr-lorentzian-metric-v02.

## How to check it

There is no Lean file to run. Read the map and follow its source links.
