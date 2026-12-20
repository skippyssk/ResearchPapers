# Research papers

**David Gehring · Project lead**  
Working papers and research notes · 20 December 2026

These nine papers are open for scrutiny. They have not completed independent peer review. Each PDF retains its own byline or anonymous format. Project leadership describes the direction of the research and coordination of this collection. It does not assign authorship of every paper.

OpenAI Codex, including the Astra research sessions, contributed substantially to the research. Across the projects this included mathematical arguments, Lean formalization, experiments, analysis, literature searches and writing. Individual papers and archives describe their methods and upstream contributions. Formal checks concern the encoded statements. Priority and mathematical interpretation remain open to review.

## Contents

1. [Optimal tetrahedral sampling in a cap of the three-sphere](geometry/Tetrahedral-sampling.pdf)

2. [A second term for the deficit in Erdős problem 319](reciprocals/Erdos319-SecondTerm.pdf)

3. [How response order changes errors in missing-cell verification](verification/Table-Verification-Revised.pdf)

4. [Modular and blocked comparison of rational tensors](blocked/Modular-and-blocked-comparison.pdf)

5. [Rational Tensor Restrictions](restrictions/README.md) · Three papers on Eto’s Question 4.7

6. [Three observers on spherical space forms](observers/Three-observers-v0.3.pdf)

7. [Exterior counts from restricted Sorkin–Johnston correlations](exterior/Exterior-count-paper.pdf)

## Optimal tetrahedral sampling in a cap of the three-sphere

How should four measurements be placed when the frame is unknown? For caps of radius 0 < r ≤ π/8 on the unit three-sphere, the paper identifies the regular tetrahedron on the boundary as the unique optimum up to symmetry. The supplementary material gives another proof and further calculations.

[Paper (PDF)](geometry/Tetrahedral-sampling.pdf) · [Tetrahedral-sampling-anonymous.zip](geometry/Tetrahedral-sampling-anonymous.zip) · [Tetrahedral-supplement.pdf](geometry/Tetrahedral-supplement.pdf)

## A second term for the deficit in Erdős problem 319

The deficit measures how many denominators must be omitted from a primitive signed reciprocal relation. Building on Howe, Huffman, Kohlmeyer and Kruer, this paper derives the second-term constant 1 + γ and a quantitative remainder. Each subsum uses the original signs. The estimate is asymptotic, with no explicit cutoff.

[Paper (PDF)](reciprocals/Erdos319-SecondTerm.pdf) · [Erdos319-SecondTerm.tex](reciprocals/Erdos319-SecondTerm.tex) · [Erdos319-Stronger-Lean.zip](reciprocals/Erdos319-Stronger-Lean.zip) · [Stronger-verification.md](reciprocals/Stronger-verification.md)

## How response order changes errors in missing-cell verification

In one Qwen3 experiment, asking for a note before a verdict reduced total errors while increasing approvals of unsupported values. The effect varied with model and format. The archive contains the study protocols, responses, scoring programs and checks.

[Paper (PDF)](verification/Table-Verification-Revised.pdf) · [Table-Verification-Revised-Source.zip](verification/Table-Verification-Revised-Source.zip) · [Table-Verification-Revised-Supplement.zip](verification/Table-Verification-Revised-Supplement.zip)

**Scoring sensitivity.** In schedule B, table-239, one verdict-first Qwen response contains DISPUTE followed by CONFIRM. Scoring the last label changes the increase in false approvals from 8.72 to 8.59 percentage points. Both are errors for a missing value. The total error counts remain 346 and 162 out of 768 per order.

## Modular and blocked comparison of rational tensors

The paper studies the converse in Appendix B.2 of Eto’s work, using a common coarsening across summands. This is the seven-page paper from [release v1.0.0](https://github.com/skippyssk/BlockedTensorComparison/releases/tag/v1.0.0). See the [proof repository](https://github.com/skippyssk/BlockedTensorComparison) for the formal statement and reproduction instructions.

[Paper (PDF)](blocked/Modular-and-blocked-comparison.pdf)

## Rational Tensor Restrictions

[Three-paper series on Eto’s Question 4.7](restrictions/README.md) · The general question remains open.

- **I.** [Two cases of Eto’s Question 4.7](restrictions/Two-cases-of-Question-4.7.pdf) gives two three-site results. [Reading extracts](restrictions/Reading-extracts.zip) omit earlier dependencies.
- **II.** [Rank tests with Boolean matrices for modular and asymptotic tensor restriction](restrictions/II/Rank-tests.pdf) reduces the question to a sparsity condition on tests of rational rank. [Proof and verification](restrictions/II/Verification.md)
- **III.** [Exponential obstructions to repairing approximate tensor restrictions](restrictions/III/Repair-obstructions.pdf) shows that retaining two prescribed local maps per term can require exponentially large correction spaces even when an unrestricted solution takes one term. [Proof and verification](restrictions/III/Verification.md)

## Three observers on spherical space forms

On two spherical spaces each pair of observations can agree separately while no placement matches all three pairs at once. The quantitative test assumes the specified field model, marked lens and 10,000 independent preparations. The numerical examples use simulated data.

[Paper (PDF)](observers/Three-observers-v0.3.pdf) · [Three-observers-v0.3-source.zip](observers/Three-observers-v0.3-source.zip)

## Exterior counts from restricted Sorkin–Johnston correlations

For finite causal orders, two probes can have identical field distributions and identical global commutator spectra even when the number of exterior events differs. The growing discrepancy construction uses more probes. The source package includes the finite-order manuscript and computational witnesses.

[Paper (PDF)](exterior/Exterior-count-paper.pdf) · [Exterior-sources.zip](exterior/Exterior-sources.zip)

## Review and reproducibility

Please use [Issues](https://github.com/skippyssk/ResearchPapers/issues) for corrections, prior references and reproducibility questions. Identify the paper, revision, page or theorem, and the step you would like checked. Please keep personal information out of public reports.

Download the archives before unpacking them. [SHA256SUMS](SHA256SUMS) records the file digests for this snapshot. The original licenses and attribution notices in individual archives apply to their respective materials.
