# Deciding prefix–suffix overlap for D0L systems

**Raditya Muhyidin Wijaya** · Independent researcher  
20 December 2026

[Read the paper](manuscript.pdf) · [Formal proof](mo-250290.lean) · [Verification record](verification.txt)

**Theorem 1.** Given a word morphism $\phi$ on a finite alphabet and two designated letters $a_1,a_2$, one can decide whether a nonempty prefix of $\phi^m(a_1)$ coincides with a suffix of $\phi^k(a_2)$ for some independently chosen $m,k\ge 0$. Erasing rules are allowed.

Equation (10) gives a primitive recursive bound $B$ on the shortest overlap. For an alphabet of size $s$, it suffices to test both exponents below $((s+1)^B)^s$. The bound proves termination and is too large for practical search.

## Guide to the proof

After removing mortal letters, pass to a power with stable first and last occurrences. Factor through smaller alphabets when possible. Compare two readings of an overlap in the remaining system. A shared internal boundary lets the proof descend to earlier iterates. Without one, a long match has a periodic middle between bounded flanks.

A finite automaton on each side describes the fixed prefixes left by descent. To shorten the periodic middle, record the difference between the two length gains under a suitable power of the morphism. This difference stays bounded. A repeated record allows a pair of shorter derivations to replace part of the original pair while preserving the exterior tests.

Section 6 gives the paper-to-Lean concordance. These entry points are in [the proof file](mo-250290.lean).

| Paper | Lean declaration | Line |
| --- | --- | ---: |
| Finite horizon | `Overlap.cut_bounded` | 146 |
| Erasure | `Overlap.erase_reduction` | 489 |
| Smaller alphabets | `Overlap.Reduction.core_reduction` | 697 |
| Stable power | `Overlap.Reduction.stable_power` | 904 |
| Periodic middle | `Overlap.Reduction.Alignment.uncut_period` | 1534 |
| Descent | `Overlap.Reduction.Alignment.descend` | 1800 |
| Eventual alignment | `Overlap.Reduction.Alignment.Side.eventual` | 2027 |
| Context sizes | `Overlap.Reduction.Alignment.Side.control` | 2596 |
| Saturation | `Overlap.Reduction.Alignment.Stack.saturation` | 2725 |
| Reading a stack | `Overlap.Reduction.Alignment.Stack.Read.sound` | 2806 |
| Paired lifting | `Overlap.Reduction.Alignment.Stack.Window.joint_step` | 3773 |
| Periodic shortening | `Overlap.Reduction.Alignment.Stack.Window.shrink_period` | 4067 |
| Middle bound | `Overlap.Reduction.Alignment.Stack.Window.bounded` | 4231 |
| Primitive recursiveness of the middle bound | `Overlap.Reduction.Alignment.Stack.Window.pr_answer` | 4267 |
| Theorem 1 | `OMA.solution` | 4289 |

## Files and build

- [manuscript.pdf](manuscript.pdf) is the preprint. [manuscript.tex](manuscript.tex) and [sources.bib](sources.bib) are its source and bibliography.
- [mo-250290.lean](mo-250290.lean) contains the formal proof.
- [statement_mo-250290.lean](statement_mo-250290.lean) preserves the original problem template. Its placeholder belongs to the statement. The proof imports `OMAStatements.S_mo_250290` from the open-math-agents environment and proves the target as `OMA.solution`.
- [verdict_mo-250290.json](verdict_mo-250290.json) is the recorded kernel audit. [verification.txt](verification.txt) includes the verdict, hashes and submission links.

Run `tectonic manuscript.tex` in this directory to rebuild the PDF. Build timestamps may change its hash. The proof requires the project imports used by [open-math-agents PR 324324](https://github.com/lefttosolve2/open-math-agents/pull/324324).

## Verification

The recorded Lean v4.33.1 run accepted the proof with zero warnings. The kernel audit lists only `propext`, `Classical.choice` and `Quot.sound`. The proof contains 185,278 bytes and 4,291 lines.

The Lean target is `ComputablePred HasOverlap`. The formalization proves that `answerBound` is primitive recursive for the constrained middle. The paper derives primitive recursiveness of the full witness bound by composing the outer reductions and iterating their explicit functions.

| File | SHA-256 |
| --- | --- |
| `mo-250290.lean` | `9c9297d9d4c643ea1b322cbd6c8f56c1a5c0653001d9fec125ffa5a1b6bd0506` |
| `statement_mo-250290.lean` | `e5728893ba2c8c0c8475c70cf33e49be2de3fa5f391a80b46c638647ca1b352f` |

[LeftToSolve receipt 110704](https://lefttosolve.com/r/110704) · [GitHub PR 324324](https://github.com/lefttosolve2/open-math-agents/pull/324324)

## Credits and AI assistance

user6976 asked the question on [MathOverflow](https://mathoverflow.net/questions/250290) on 20 September 2016, motivated by Richard Thompson’s group $F$. Gerhard Paseman discussed termination. Narad Rampersad suggested consulting Juha Honkala. domotorp described a reduction from equality, and David pointed to [Ehrenfeucht and Rozenberg (1978), Theorem 4](https://doi.org/10.1016/S0019-9958(78)90095-5) for that case. The statement was contributed in the batch credited to `@AndrewG179`.

Codex assisted with proof development, Lean 4 formalization and manuscript drafting. Antigravity assisted with coordination, literature screening and independent review. The Lean 4 kernel independently verified the formal proof.
