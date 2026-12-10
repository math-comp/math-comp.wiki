# Topics for the next meeting

<img width="270" height="216" alt="rocqy-chocolat" src="https://github.com/user-attachments/assets/cec36ce0-afb4-42f1-ab06-530176238426" />

## Time:

- France CET(UTC + 1) 14:00
- Japan JST 22:00 (when winter time in France)

## How to join

- **Web link:** https://visio.numerique.gouv.fr/rdv-math-cmp
- **Sip terminal:** sip:3.1846496065@rdv.visio.renater.fr


(if the meeting has not started yet, please wait a few minutes)

## 2026-12-07 meeting

- *Chair*: leading the meeting, to be decided at each meeting for the next one, should send the reminder or cancel if no topics
  + by default: Cyril
- *Secretary*: taking notes, alternative secretary can be decided at the beginning of the meeting
  + by default: Reynald

# Topics

The topics of the next MathComp meeting are taken from this list. Please append your topic:

- pick a secretary
- PR triage
  + [#1627](https://github.com/math-comp/math-comp/pull/1627)
    * provided Florent attends
  + [#1623](https://github.com/math-comp/math-comp/pull/1623) and [#1616](https://github.com/math-comp/math-comp/pull/1616)
  + "That's enough! The end is near." ^_^ [#1656](https://github.com/math-comp/math-comp/pull/1656) (start port of `near` to MathComp)
    * real-closed PR: [#93](https://github.com/math-comp/real-closed/pull/93)
    * related MathComp issue: [#1655](https://github.com/math-comp/math-comp/issues/1655)
  + [analysis#1720](https://github.com/math-comp/analysis/pull/1720) (Mertens theorems)
    * related to [analysis#2163](https://github.com/math-comp/analysis/pull/2163) (`number_theory` subdir)
  + [#1689](https://github.com/math-comp/math-comp/pull/1689) Cleanup `numeric_hierarchy/`
  + [#1705](https://github.com/math-comp/math-comp/pull/1705) Generalise `BSide_min` and `BSide_max` to `preorderType`
  + [#1679](https://github.com/math-comp/math-comp/pull/1679) Replace `Fact` with `Local Fact` (for internal lemmas) or `Definition` (for `key`, `lock`, `display`, etc.)
    * [Replacing them with `Let`](https://github.com/math-comp/math-comp/pull/1677) was not very successful.
    * `Local Fact` seems good enough for preventing users from accidentally using internal lemmas; they would no longer appear in `Search` (not tested), and their names become longer, e.g., `fracqMM` becomes `rat.fracqMM`.
  + [#1697](https://github.com/math-comp/math-comp/pull/1697) Sub commutative (semi)algebras (`subComSemiAlgType`, `subComNzSemiAlgType`, `subComAlgType`, and `subComNzAlgType`)
  + [#1693](https://github.com/math-comp/math-comp/pull/1693) Unit semiring, semi-integral domain, and semifield
    * This PR breaks Algebra Tactics and `algebra/*_tactic.v` and may make Apery more difficult to port.
    * [#1697](https://github.com/math-comp/math-comp/pull/1697) is needed for completing the sub (semi)algebra hierarchy.
  + [#1696](https://github.com/math-comp/math-comp/pull/1696) Add missing quotient (semi)ring and (semi)module structures
    * The construction in `Module Quotient` seems to be specific to the case where we have `-%R`. Is there any "semi" equivalent of the construction?
    * [#1693](https://github.com/math-comp/math-comp/pull/1693) is needed for adding `unitSemiRingQuotType`, `semiIdomainQuotType`, and `semiFieldQuotType`.
  + [multinomials#145](https://github.com/math-comp/multinomials/pull/145) Structures of scale functions and more general evaluation function
    * It introduces new structures of scale functions of type `U -> V -> V` (like `GRing.Scale.law`), and uses them to redefine `mmap` (the evaluation function of multinomials) in a more general way.
    * These structures should be moved to `rings_modules_and_algebras.v`. However, it's unclear whether we should keep the existing `preLaw`, `semiLaw`, and `law` or not.
  + [multinomials#116](https://github.com/math-comp/multinomials/pull/116) Replace the infrastructure of `mpoly` with `monalg`
    * There are still some rough edges, but it's done, and it compiles. `freeg.v` is no longer needed.
    * It also eliminates the dependency on Bigenough, although the proofs are no longer written in the spirit of Bigenough. A smarter bigop mechanism that automatically infers the range from the body could further improve the situation.
    * The [porting of CoqEAL](https://github.com/rocq-community/coqeal/pull/128) is in progress.
- bullet, indentation, controlling number of resulting goals... (again)
- rewrite syntax for goal selection? (rewrite only main goal, all but main goal,...)
- change the link for the visio (renater's service being discontinued next December)
- pick a chair for next meeting

~~- any sensible way to introduce a disjoint union "operator"? (Re: https://github.com/math-comp/analysis/issues/1914)~~