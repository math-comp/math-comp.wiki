# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

~~[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]~~

This time: https://inria.webex.com/inria-en/j.php?MTID=m4eb3e8ccf90feb51900d889e329f1862

```
Mathcomp fortnightly meeting
Hosted by Cyril Cohen

https://inria.webex.com/inria-en/j.php?MTID=m4eb3e8ccf90feb51900d889e329f1862
mercredi 14 mai 2025 10:00 | 1 hour | (UTC+02:00) Brussels, Copenhagen, Madrid, Paris
Occurs every 2 week(s) on Wednesday effective 14/05/2025 from 10:00 to 11:00, (UTC+02:00) Brussels, Copenhagen, Madrid, Paris
Meeting number: 2740 250 4030
Password: 43YGx2ZaARB

Join by video system
Dial 27402504030@inria.webex.com
You can also dial 62.109.219.4 and enter your meeting number.

Join by phone
+33-1-8514-8835 France Toll 2

Access code: 274 025 04030
```


### 2025-09-03 meeting:

- *Chair*: Pierre (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- appoint secretary for this meeting
- version in next Rocq Platform [#1458](https://github.com/math-comp/math-comp/issues/1458)
- ssreflect: having an intro pattern syntax `=> [ip1 | ip2.. | ip3]` as syntactic sugar for `=> [ip1 | ip2 | ip2 | ip2 | ip3]` (a bit like the current `tac; [tac1 | tac2.. | tac3]` ltac syntax) could be nice?
- ssreflect: having a rewrite syntax `rewrite [pat1][pat2]rule` to act as syntactic sugar for `rewrite [pat1]rule [pat2]rule` could be nice (for instance `rewrite [LHS][RHS]rule`)
- what about having `rw` a shorter alias for `rewrite`?
- bullet, indentation, controling number of resulting goals... (again)
- guidelines for docstring annotations
- make `zmodType` coerce to `groupType`
- rename `natexp` to `natpow`
- build a corpus mathcomp++ vs mathlib-- for LLM training
- lra [#1448](https://github.com/math-comp/math-comp/pull/1448) and ring/field [#1456](https://github.com/math-comp/math-comp/pull/1456)
- add topics here
- PR triage
- pick a chair for next meeting
