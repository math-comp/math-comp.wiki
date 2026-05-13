# **France shifted to summertime, check your clock for 13:00 CEST**

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#minutes-of-the-regular-mathcomp-dev-meeting-]]

The topics of the next MathComp meeting are taken from this list. Please append your topic:

- MathComp sharing days:
  + May 27th: https://github.com/math-comp/math-comp/wiki/MathcompSharingDays#16th-ed-2026-05-27
  + probably no sharing day in June (because of a workshop)
  + July 29th is the last day of ITP'26. Can we exceptionally schedule one earlier in July (8th or 15th)?
- PR/issue triaging:
  + issue #1959, norms should be valued in a realtype to formalise analysis https://github.com/math-comp/analysis/issues/1959
  + generalization of closure of an open interval (https://github.com/math-comp/analysis/pull/1910)
    * by PR https://github.com/math-comp/analysis/pull/1848 and https://github.com/math-comp/math-comp/pull/1597
    * `is_endless_porderType`, etc.
  + tensor: https://github.com/math-comp/math-comp/pull/1535
  + generalize RHS and LHS: https://github.com/math-comp/math-comp/issues/1555
  + Split `order.v`: https://github.com/math-comp/math-comp/pull/1580
    * Name conflicts of `ltEprod` and `lt_pair`
    * Remove the suborder instances on `sub_type`? They look like a compat layer with MC1 introduced during the HB port. https://github.com/math-comp/math-comp/issues/1583 https://github.com/math-comp/math-comp/pull/1584
    * Introduce sub-semilattice structures and further split `lattice.v`? (MC 2.7)
  + Archimedean lemmas: https://github.com/math-comp/math-comp/pull/1510
    * find a new name for the old Archimedean mixin (now a factory) `NumDomain_hasFloorCeilTruncn`
    * find a new name for `truncnD` so that we can add the symmetric one
  + Documentation on the necessity to use an explicit scalar law `s` in `{linear _ -> _ | s}`
    https://github.com/math-comp/analysis/blob/af08f5e9a149993baf055b8577020fef56f001ce/theories/normedtype_theory/tvs.v#L687
    https://github.com/math-comp/math-comp/issues/1536
- Recruiting:
  + Wanted: someone to do the frequent backports from `mathcomp-analysis` / `unstable.v`

- bullet, indentation, controlling number of resulting goals... (again)

~~- any sensible way to introduce a disjoint union "operator"? (Re: https://github.com/math-comp/analysis/issues/1914)~~

## How to join

https://rendez-vous.renater.fr/zw4q6-f243e-tsmlq
~~https ://webinaire.numerique.gouv.fr/meeting/signin/invite/74330/creator/23124/hash/390ff5dc3d08630a3a56d9d890075e2f666b202c~~

(if the meeting has not started yet, please wait a few minutes)

~~[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]~~ (old instructions?)

### 2026-04-29 meeting (at *1PM* CEST = UTC+2)

- *Chair*: Cyril (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: Reynald (taking notes, can be decided at the beginning of the meeting)
