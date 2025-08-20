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


### 2025-08-20 meeting:

- *Chair*: Pierre (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- appoint secretary for this meeting
- releasing?
- HB.about broken with elpi 3? (c.f. [HB#552](https://github.com/math-comp/hierarchy-builder/issues/552) )
- `lra` without Stdlib [#1448](https://github.com/math-comp/math-comp/pull/1448)
- REX on use of `Elpi derive.param2`
  * nice, possible improvements:
  * no need for mutual inductives in Elpi, only mutual fixpoints
  * need for `Elpi derive.param2 rec foo.` (probably rather easy)
  * could we automatically derive all the `foo_Rxx` and `foo_Req`?
  * maybe `foo_R` could even just be `eq` if `foo` is a simple inductive without parameters?
  * same question for `foo_R_map` (e.g., `list_R_map : forall A B (RAB : A -> B -> Type) (f : A -> B), (forall a, RAB a (f a)) -> forall l : seq A, list_R RAB l (map f l).`)
  * could we do something for `Prop`?
- ssreflect: having an intro pattern syntax `=> [ip1 | ip2.. | ip3]` as syntactic sugar for `=> [ip1 | ip2 | ip2 | ip2 | ip3]` (a bit like the current `tac; [tac1 | tac2.. | tac3]` ltac syntax) could be nice?
- ssreflect: having a rewrite syntax `rewrite [pat1][pat2]rule` to act as syntactic sugar for `rewrite [pat1]rule [pat2]rule` could be nice (for instance `rewrite [LHS][RHS]rule`)
- what about having `rw` a shorter alias for `rewrite`?
- bullet, indentation, controling number of resulting goals... (again)
- guidelines for docstring annotations
- PR 1439
- add topics here
- PR triage
- rocqnavi for mathcomp?
- pick a chair for next meeting
