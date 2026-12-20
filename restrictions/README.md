# Rational Tensor Restrictions

**David Gehring · Project lead**

Three working papers · 20 December 2026 · Independent review pending

[Eto’s Question 4.7](https://hexagonmath.org/pdf/2612.04265v1#page=18) asks whether modular comparison gives exactly the same order as ordinary asymptotic restriction for rational tensors on three or more sites. The modular test allows two specified kinds of error. Ordinary restriction requires exact equality. **The unrestricted implication remains open in this series.**

| Paper | Main question | Proof materials |
| --- | --- | --- |
| I · [Two cases of Eto’s Question 4.7](Two-cases-of-Question-4.7.pdf) · 2 pp. | When do we know the two orders agree? | [Lean reading extracts](Reading-extracts.zip) |
| II · [Rank tests with Boolean matrices for modular and asymptotic tensor restriction](II/Rank-tests.pdf) · 6 pp. | Can we detect the same rank gap using fewer ones? | [Verification](II/Verification.md) · [Lean ZIP](II/Rank-tests-Lean.zip) · [TeX](II/Rank-tests.tex) |
| III · [Exponential obstructions to repairing approximate tensor restrictions](III/Repair-obstructions.pdf) · 5 pp. | What does it cost to keep two of the old local maps? | [Verification](III/Verification.md) · [Lean ZIP](III/Repair-obstructions-Lean.zip) · [TeX](III/Repair-obstructions.tex) |

## Where to start

**For the original problem**, start with Paper I. Its first case assumes every singleton flattening rank is at most two on one side. Its second case treats a positive diagonal target and a rational supply with tight support. Both are three-site results. The original PDF and extracts are unchanged. The extracts omit earlier imports. The [earlier research release](https://github.com/skippyssk/RationalTensorRestrictions/releases/tag/v0.1.0) predates both cases.

**For the reduction**, start with the table in Paper II, Section 3. All ranks are ordinary rational ranks. A Boolean matrix has only zero and one entries. A test can use matrices of any size under a bound on their combined number of ones per output coordinate. The missing step is to show that a persistent unrestricted split for a fixed pair can always be replaced by one meeting the budget, or give a pair for which it cannot.

**For a self-contained obstruction**, start with Paper III. A diagonal tensor is compared with itself. One identity term solves the problem, yet a particular accurate approximation forces exponentially large common correction spaces when two local maps must be retained in each term. This limits a repair procedure. The example does not separate the two orders. The sharper factor-of-two estimate in Section 4 is a written argument.

## Reproduction and credit

Papers II and III each have their own downloadable source archive and verification guide. To typeset a paper, download its TeX file and the matching series.tex from the same directory. The Lean archives include source manifests, checker transcripts and finite examples. See the guides for the distinction between formal results, written deductions and numerical checks.

David Gehring directed the project. OpenAI Codex, including the Astra session and collaborating agents, developed the arguments, formalization, checks and manuscripts. The archives give upstream credits and source pins. No independent endorsement or claim of priority is implied.

[Collection](../README.md) · [Send a mathematical correction](https://github.com/skippyssk/ResearchPapers/issues)
