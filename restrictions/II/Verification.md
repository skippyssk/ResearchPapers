# Paper II · Verification and scope

[Read the paper](Rank-tests.pdf) · [Download the Lean sources and checks](Rank-tests-Lean.zip) · [Series index](../README.md)

The rank, sparsity and rigidity results and the finite shared-digit estimate are formal. The prose application to growing parameters is separate. See src/NoSparse.lean, src/BooleanGap.lean and src/CarryGrowth.lean, then src/ProbeResults.lean. The earlier permutation results are in src/WindowFront.lean and src/BandTheorem.lean. Question 4.7 is reduced to a new implication and remains open.

| Check | Recorded outcome |
|---|---|
| Fresh compilation and individual kernel replay | 8 modules passed, including the index |
| Axiom reports | 126 declarations, at most the three standard axioms |
| Earlier export validation | NanoDa, Lean4Lean, Lean kernel and con-ron in verified mode accepted |
| Example scripts | test_grid.py reproduced the recorded results |

The run reused 432 previously built modules after matching their Lean source digests. Their sources are included. The default command rebuilds all 440 modules. We tested the reusing route, not a clean 440-module rebuild. The optional --reuse flag accepts a text file listing trusted build directories in Lean search order with matching .lean files beside their .olean files. Leave it off to build from source.

The [archive](Rank-tests-Lean.zip) contains a README with commands, a source manifest, the printed statements, original verification transcript and the new build log. Use Lean 4.36.0 with [Mathlib](https://github.com/leanprover-community/mathlib4/tree/fc4f59e577feb1a4956671bc04ac18aaaf8cd842) and the environment specified inside. The export checks were recorded during the original research. The packaging check repeated compilation and Lean kernel replay for the new sources. Independent mathematical review remains open.

## Typesetting

Download [the LaTeX source](Rank-tests.tex) and [series.tex](series.tex) to one directory. Run \`tectonic Rank-tests.tex\` there. Rebuilt PDF metadata may differ.

## Archive digest

SHA-256 \`b86142dc0193bc1841e2a73d9d872e4570918c4187ecc3032ed97ce2fdd48711\`
