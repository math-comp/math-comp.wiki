# **France shifted to summertime, check your clock for 13:00 CEST**

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#minutes-of-the-regular-mathcomp-dev-meeting-]]

The topics of the next MathComp meeting are taken from this list. Please append your topic:

- lra/nra/psatz/ring/field without Stdlib ( https://github.com/math-comp/math-comp/pull/1456/ )
- indentation checking ( https://github.com/rocq-prover/rfcs/pull/108 )
- 2.6.0 release status
- PR triaging:
  + exp -> pow: https://github.com/math-comp/math-comp/pull/1544
  + closure of an open interval:
    * https://github.com/math-comp/analysis/pull/1910
``` Lemma closure_itvoo (R : realFieldType) (a b : R) : a < b -> closure `]a, b[%classic = `[a, b]%classic. ```

    * generalized by https://github.com/math-comp/analysis/pull/1848
`is_endless_porderType`, etc.
  + Documentation on the necessity to use an explicit scalar law `s` in `{linear _ -> _ | s}`, see https://github.com/math-comp/analysis/pull/1913
  + generalize RHS and LHS: https://github.com/math-comp/math-comp/issues/1555
  + deprecating the old `addr_closed`: https://github.com/math-comp/math-comp/pull/1551
  + tensor PR: https://github.com/math-comp/math-comp/pull/1535
  + addition of sub-structures to MathComp-Analysis:
    we have a use case with Hahn-Banach (https://github.com/math-comp/analysis/pull/1889),
    we would like to merge it quickly to MathComp-Analysis to go on working on functional analysis,
    however some intermediate structures about numerics belong to MathComp,
    can we discuss how to proceed? (retrofitting to MathComp while experimenting in MathComp-Analysis without
    being blocked)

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
