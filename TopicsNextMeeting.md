# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

**Announcement: [Mathcomp sharing days](https://github.com/math-comp/math-comp/wiki/MathcompSharingDays) on November 27th 2024.**

### 2024-11-13 meeting:

- *Chair*: Cyril (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- News from the next release.
- There is an annoying inconsistency between the `semi_additive` and `multiplicative` axioms (ie. neutral first or last):
```
Definition semi_additive (U V : nmodType) (f : U -> V) : Prop :=
  (f 0 = 0) * {morph f : x y / x + y}.

Definition multiplicative (R S : semiRingType) (f : R -> S) : Prop :=
  {morph f : x y / x * y}%R * (f 1 = 1).
```
Should it be fixed or not ? if yes, how to take care of backward compat. See
https://coq.zulipchat.com/#narrow/stream/237665-math-comp-devs/topic/Additive.20.2F.20Multiplicative.20mixins.20consistency

### for the next meeting

* We have the rule that deprecated names disappear after two releases.
  At the current rhythm it means about one year. One year looks right,
  I personally think that two releases is too short, in particular,
  if the rhythm accelerates.
  Could we make the following clearer?
  - Do we want the disappearance to be set in terms of time or releases?
  - Will deprecated names necessarily disappear or is it just a possibility?
  - Shouldn't we advertise this policy a bit more clearly? (where?)

* github rights / teams ( https://github.com/orgs/math-comp/teams )
 
### Feedback on experiments with category for multivariate polynomials

* Future of #1125, #1169 and #1256
* Best name for non-trivial rings
* Dependent `eq_fun`

