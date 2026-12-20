# Paper III · Verification and scope

[Read the paper](Repair-obstructions.pdf) · [Download the Lean sources and checks](Repair-obstructions-Lean.zip) · [Series index](../README.md)

The finite construction, the mixed-pair exclusion, the identity repair and the general correction-space bound are formal. The passage to powers, Section 4 (including the factor-of-two estimate) and the final filtering comparison are paper arguments. See src/PairShield.lean, src/Robust.lean and src/ShieldResults.lean.

| Check | Recorded outcome |
|---|---|
| Fresh compilation and individual kernel replay | 3 modules passed, including the index |
| Axiom reports | 68 declarations, at most the three standard axioms |
| Earlier export validation | NanoDa, Lean4Lean, Lean kernel and con-ron in verified mode accepted |
| Example scripts | ShieldCheck.py, RobustCheck.py reproduced the recorded results |

No earlier project modules were needed. Alternatively pass a built mathlib4 checkout at the pinned revision directly. The distributed run used Mathlib via the pinned abc-lean workspace.

The [archive](Repair-obstructions-Lean.zip) contains a README with commands, a source manifest, the printed statements, original verification transcript and the new build log. Use Lean 4.36.0 with [Mathlib](https://github.com/leanprover-community/mathlib4/tree/fc4f59e577feb1a4956671bc04ac18aaaf8cd842) and the environment specified inside. The export checks were recorded during the original research. The packaging check repeated compilation and Lean kernel replay for the new sources. Independent mathematical review remains open.

## Typesetting

Download [the LaTeX source](Repair-obstructions.tex) and [series.tex](series.tex) to one directory. Run \`tectonic Repair-obstructions.tex\` there. Rebuilt PDF metadata may differ.

## Archive digest

SHA-256 \`7ffaff8e6fc5ac849b127d050f6fa0cb1a0ac18f76ef5a99d67378de84e909db\`
