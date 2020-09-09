# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topics.
- Discuss Cyril's syntax proposal adding ssreflect default ltac in view notations for rewriting (essentially for lemmas such as `inE`, `mxE`) and other old requests (cf [#501](https://github.com/math-comp/math-comp/pull/501) for 1.12 (hence dropping support for Coq < 8.10)
- I (Kazuhiko) would like to transfer the [mczify](https://github.com/pi8027/mczify) repository to the math-comp organization. Does anybody have an idea of better naming (e.g., ssrzify, ssromega, ssrmicromega)? Also, I would like to have help with CI setup and opam packaging.
- Kazuhiko detected a coercion ambiguous path in mathcomp-analysis that he traced back to mathcomp choices of base classes for some structures. There is an ad-hoc fix [#546](https://github.com/math-comp/math-comp/pull/546) but Kazuhiko and Cyril recommend switching all classes in mathcomp to primitive records all class coercion paths convertible thanks to eta for (primitive) records.
  + Incidentally, since the `fieldExtType` structure have no extra mixin, the `[fieldExtType F of L for K]` notation does not seem to be needed. PR [#546](https://github.com/math-comp/math-comp/pull/546) also manages to remove it. (Kazuhiko)
- About a systematic use of high-order predicate in mathcomp [#548](https://github.com/math-comp/math-comp/pull/548): I (Cyril) think it should go hand in hand with an improvement of Coq `Search` command to index some delta expansions.
- Discuss spacing convention about `thm //` (space or no space), cf [#580](https://github.com/math-comp/math-comp/pull/580)
- Discuss naming convention of `matrix` lemmas, cf [#581](https://github.com/math-comp/math-comp/pull/581)
- Should we give permission to edit PR/issue metadata (label, milestone, etc.) to regular contributors as in the Coq organization?