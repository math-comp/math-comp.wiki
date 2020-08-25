# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topics.
- Nix shell for math-comp and some math-comp add-ons (https://github.com/math-comp/math-comp/wiki/Using-nix)
- Feedback on nix+opam packaging for Coq call?
- During the release process for 1.11.0+beta, we have identified a number of issues and PRs that could be addressed (we think) easily and we propose to provide this short list for discussion
  + PRs postponed to 1.12
    * [#316](https://github.com/math-comp/math-comp/pull/316)
      agreed by ejgallego
    * [#433](https://github.com/math-comp/math-comp/pull/433)
      gares doesn't mind
    * [#357](https://github.com/math-comp/math-comp/pull/357)
  + Issues postponed to 1.12:
    * [#310](https://github.com/math-comp/math-comp/issues/310)
    * [#311](https://github.com/math-comp/math-comp/issues/311)
    * ~[#327](https://github.com/math-comp/math-comp/issues/327)~
    * [#349](https://github.com/math-comp/math-comp/issues/349)
  + Other (easy?) issues:
    * [#480](https://github.com/math-comp/math-comp/issues/480)
    * [#500](https://github.com/math-comp/math-comp/issues/500)
    * [#508](https://github.com/math-comp/math-comp/issues/508)
  + (some were discussed in previous meetings, see https://github.com/math-comp/math-comp/wiki/Minutes-May-4-2020)
- Discuss Cyril's syntax proposal adding ssreflect default ltac in view notations for rewriting (essentially for lemmas such as `inE`, `mxE`) and other old requests (cf [#501](https://github.com/math-comp/math-comp/pull/501) and [#502](https://github.com/math-comp/math-comp/pull/502)) for 1.12 (hence dropping support for Coq < 8.10)
- How to deal with `coqbot` tagging pull requests as "needs: rebase" and refusing to run CI when the conflict affects only `CHANGELOG_UNRELEASED.md` (e.g, because another PR was merged). Those conflicts are mostly trivial and could be resolved during merging. (CD)
- I (Kazuhiko) would like to transfer the [mczify](https://github.com/pi8027/mczify) repository to the math-comp organization. Does anybody have an idea of better naming (e.g., ssrzify, ssromega, ssrmicromega)? Also, I would like to have help with CI setup and opam packaging.
- Kazuhiko detected a coercion ambiguous path in mathcomp-analysis that he traced back to mathcomp choices of base classes for some structures. There is an ad-hoc fix [#546](https://github.com/math-comp/math-comp/pull/546) but Kazuhiko and Cyril recommend switching all classes in mathcomp to primitive records all class coercion paths convertible thanks to eta for (primitive) records.
  + Incidentally, since the `fieldExtType` structure have no extra mixin, the `[fieldExtType F of L for K]` notation does not seem to be needed. PR [#546](https://github.com/math-comp/math-comp/pull/546) also manages to remove it. (Kazuhiko)
- Systematic use of high-order predicate in mathcomp [#548](https://github.com/math-comp/math-comp/pull/548). I (Cyril) think it should go hand in hand with an improvement of Coq `Search` command to index some delta expansions.