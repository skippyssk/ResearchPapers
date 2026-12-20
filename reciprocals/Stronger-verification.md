# Erdős 319 • Stronger remainder, Lean 4

[Download the verified project](Erdos319-Stronger-Lean.zip) · [Manuscript](Erdos319-SecondTerm.pdf)

Archive SHA-256 **34453197a166cb7963673f015f593f6666ecd0fb4106b0717741be85b89a3769**

For the largest primitive signed reciprocal support $c(N)$ in $[N]$, set $\lambda=\log\log N$ and $\mu=\log\lambda$. For some absolute $C>0$ and all sufficiently large $N$ the formalization proves

$$
\left|e^\gamma\lambda\frac{N-c(N)}N-\mu-(1+\gamma)\right|
\le C\frac{\mu^3}{\lambda^{1/25}} .
$$

No numerical constant or starting value of $N$ is supplied. The earlier $4\lambda^{-1/40}$ bound is included. The new scale divided by the old one without its factor of 4 is $\mu^3\lambda^{-3/200}$, which tends to zero.

## Statement and proof

Start with `CheckStronger319.lean` (in the project ZIP). Its theorem `erdos319_original_with_stronger_error` defines the maximum by `IsGreatest` over all supports and signings, with the same signs on each tested subsum. It includes the expansion, the limit and the two-sided bound. It uses [Challenge.lean](https://github.com/Ghuffy1/erdos319-sharp-deficit/blob/43f24b821a8cb8052707fcadc9adcc2cd1678c13/Challenge.lean) to identify the maximum.

`Stronger319.lean` (in the project ZIP) imports `SecondTerm.lean` (in the project ZIP), which imports the upstream `Solution`. The earlier extension supplies the weighted count, the bound on the smaller sign class and the passage from the known leading theorem to a dense class. The main steps are listed below.

| Name | Result |
| --- | --- |
| `Erdos319Sharp.rate_upper25` | Construction with a shrinking residual |
| `Erdos319Sharp.sharp_dyadic25_density` | Cleaning on a full dyadic interval |
| `Erdos319Sharp.inverse_rate25` and `control25` | Modular harmonic bound and uniformity over the modulus |
| `Erdos319Sharp.rate_lower25` | Converse for the unrestricted maximum |
| `Erdos319Jsp.stronger_error_bound` | Normalized absolute error |
| `Erdos319Jsp.stronger_deficit_expansion` | Expansion using Mathlib's `Asymptotics.IsBigO` |

## Reproduce

From the extracted folder containing `lakefile.toml` with Git and Elan installed, run the following commands. A first build requires network access for the pinned toolchain, Mathlib and its dependencies. A short directory name helps on Windows. The upstream Lake targets do not build the extension automatically.

```sh
lake exe cache get
lake build Challenge
lake env lean -DwarningAsError=true -o .lake/build/lib/lean/SecondTerm.olean SecondTerm.lean
lake env lean -DwarningAsError=true -o .lake/build/lib/lean/Check319.olean Check319.lean
lake env lean -DwarningAsError=true -o .lake/build/lib/lean/Stronger319.olean Stronger319.lean
lake env lean -DwarningAsError=true -o .lake/build/lib/lean/CheckStronger319.olean CheckStronger319.lean
lake env lean --run scripts/Replay.lean SecondTerm
lake env lean --run scripts/Replay.lean Check319
lake env lean --run scripts/Replay.lean Stronger319
lake env lean --run scripts/Replay.lean CheckStronger319
```

## Provenance and verification

The source base is [Howe, Huffman, Kohlmeyer and Kruer, 43f24b8](https://github.com/Ghuffy1/erdos319-sharp-deficit/tree/43f24b821a8cb8052707fcadc9adcc2cd1678c13), using [Mathlib 0653561](https://github.com/leanprover-community/mathlib4/tree/065356127b1dc0016f66b7283ce0ce2c4055aa55). See [NOTICE](https://github.com/Ghuffy1/erdos319-sharp-deficit/blob/43f24b821a8cb8052707fcadc9adcc2cd1678c13/NOTICE), [LICENSE](https://github.com/Ghuffy1/erdos319-sharp-deficit/blob/43f24b821a8cb8052707fcadc9adcc2cd1678c13/LICENSE), [third-party notices](https://github.com/Ghuffy1/erdos319-sharp-deficit/blob/43f24b821a8cb8052707fcadc9adcc2cd1678c13/THIRD_PARTY_NOTICES.md) and [PRIOR_WORK.md](https://github.com/Ghuffy1/erdos319-sharp-deficit/blob/43f24b821a8cb8052707fcadc9adcc2cd1678c13/PRIOR_WORK.md). Upstream project metadata and AI records concern the upstream work. OpenAI Codex generated the four extension modules, with adaptations identified in the proof headers. The logical result does not adjudicate priority or peer review.

Checked on 20 December 2026 with Lean 4.35.0-rc2 (`11acb17ec6b07a8f9e9173e6845197929540936b`) on Windows x86-64. The local build used cached Mathlib, the 186-module local dependency closure of `Solution` compiled in dependency order, and `Challenge`. The four extension modules passed compilation with warnings as errors and exact-module kernel replay against their imported environments. The transitive axiom reports contain only `propext`, `Classical.choice` and `Quot.sound`. No separate replay of every upstream dependency was performed. The documented Lake setup is for a fresh installation. The verification used the pinned local build.

### Reports for the sharper theorem

```text
'Erdos319Sharp.rate_upper25' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos319Sharp.inverse_rate25' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos319Sharp.rate_lower25' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos319Jsp.stronger_error_bound' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos319Jsp.stronger_deficit_expansion' depends on axioms: [propext, Classical.choice, Quot.sound]
'erdos319_original_with_stronger_error' depends on axioms: [propext, Classical.choice, Quot.sound]
replaying Stronger319 (exact module)
replaying CheckStronger319 (exact module)
```

### SHA-256 of extension files

```text
82d6412bf746c485d614da7adb5368a75e6ee52a062fc2b8defd3eb8f985d1bf  SecondTerm.lean
5c1ca427b2dbd9a6eaffcbe6f420548607a49b750dafc9b439e0a5a914b81f47  Check319.lean
43cc6b4f443edef2679339b872d3faaa801e4310a6211bdf30e2c45b62ea5cbf  Stronger319.lean
246c901abd46134fead48ce65ba682dacb23ec8e1d3fff9643c332cf52505ba1  CheckStronger319.lean
```
