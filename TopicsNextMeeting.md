# **France shifted to summertime, check your clock for 13:00 CEST**

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#minutes-of-the-regular-mathcomp-dev-meeting-]]

The topics of the next MathComp meeting are taken from this list. Please append your topic:

- The names of subdirectories, e.g., `alg(_theory)/` and `num(_theory)/`, and their re-exportation files, i.e., `all_<name_of_directory>.v`:
  + https://github.com/math-comp/math-comp/issues/1557
    * observation: `algebra/{alg,num}` are short, more informative names may help navigation
    * observation: `algebra/alg/algebra.v` is hardly readable for a beginner
    * observation: `alg` is to remember that we split `ssralg.v`
    * NB: `ring_quotient.v`, `countalg.v`, `finalg.v` to `alg/`
    * NB: `archimedean.v` not to be moved (why?)
    * propositions:
      - `num` -> `numerics`?
      - `alg` -> `alg_hierarchy`, `alg_structures`?
      - `alg` -> `algebraic_structures`? `num` -> `numeric_structures`?
      - `algebra.v` -> `ring.v`? (modulo conflict with algebra tactics)
    * observation: with `all_directoryname.v` files, an end-user application will start with
      `Require Import all_abc all_cde etc.`; wouldn't `Require Import informativename1 informativename2` be better?
      `all_` look superfluous
      - proposition: what about using the `algebra/algebra.v` convention so that we can do `Require Import algebra`?
      - NB: in MCA, this is `dir_theory/dir.v` in `theories` and `all_file.v` are used at the opam package level
  + https://github.com/math-comp/math-comp/pull/1547 (alg -> alg_hierarchy, num_theory -> num_hierarchy)
  + https://github.com/math-comp/math-comp/issues/1505 (naming of reexportation files)

- PR triage (30 minutes)
  + `and3` projections : https://github.com/math-comp/math-comp/pull/1552
  + closure of an open interval:
    * https://github.com/math-comp/analysis/pull/1910
``` Lemma closure_itvoo (R : realFieldType) (a b : R) : a < b -> closure `]a, b[%classic = `[a, b]%classic. ```

    * generalized by https://github.com/math-comp/analysis/pull/1848
`is_endless_porderType`, etc.
  + Documentation on the necessity to use an explicit scalar law `s` in `{linear _ -> _ | s}`, see https://github.com/math-comp/analysis/pull/1913
  + Revising the deprecation protocol: https://github.com/math-comp/math-comp/pull/1563
    * When we deprecate internal definitions or lemmas, do we need to deprecate them?
    * `Fact` vs. `_subproof` vs. `#[local]`
  + generalize RHS and LHS: https://github.com/math-comp/math-comp/issues/1555
  + `to_real`, `to_nneg`, and Archimedean lemmas: https://github.com/math-comp/math-comp/pull/1510
  + deprecating the old `addr_closed`: https://github.com/math-comp/math-comp/pull/1551


- Recruiting:
  + Wanted: someone to do the frequent backports from `mathcomp-analysis` / `unstable.v`
  + Reviewer/co-maintainer of [the `lra`/`nra`/`psatz`/`ring`/`field` tactics](https://github.com/math-comp/math-comp/pull/1456): https://github.com/math-comp/math-comp/pull/1456#issuecomment-3355704106

- bullet, indentation, controlling number of resulting goals... (again)

- postponed:
  + exp -> pow: https://github.com/math-comp/math-comp/pull/1544

~~- any sensible way to introduce a disjoint union "operator"? (Re: https://github.com/math-comp/analysis/issues/1914)~~

- Add new topic here

## How to join

https://rendez-vous.renater.fr/zw4q6-f243e-tsmlq
~~https ://webinaire.numerique.gouv.fr/meeting/signin/invite/74330/creator/23124/hash/390ff5dc3d08630a3a56d9d890075e2f666b202c~~

(if the meeting has not started yet, please wait a few minutes)

~~[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]~~ (old instructions?)

### 2026-03-18 meeting (at *1PM* CEST = UTC+2)

- *Chair*: Cyril (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: Reynald (taking notes, can be decided at the beginning of the meeting)
