# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

**Announcement: [Mathcomp sharing days](https://github.com/math-comp/math-comp/wiki/MathcompSharingDays) on September 25th 2024.**

### 2024-09-04 meeting:

- *Chair*: Cyril (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- [#1127](https://github.com/math-comp/math-comp/issues/1127): The starting point of the issue is the incoherence of the implicit status of lemmas. `Set Maximal Implicit Insertion` makes the maximal implicit default. However, it makes the binders hidden behind some constants like `cancel` and `antisymmetric` maximally inserted too, which is too aggressive since it makes it difficult to pass such a lemma to another lemma such as `canLR`. Therefore, we probably need a new flag or option that makes an implicit argument maximally inserted iff the corresponding binder is visible in the type of the constant without any reduction.
- Release?
- (Thomas Lamiaux) disccus the documentation of ssreflect and mathcomp linked to the Platform Docs project
- PR [#1256](https://github.com/math-comp/math-comp/pull/1256)
    - [#1256](https://github.com/math-comp/math-comp/pull/1256#discussion_r1734782122) : Uniformize `natmul` and `expgn`.
    - [#1256](https://github.com/math-comp/math-comp/pull/1256#discussion_r1736094750) : Mixin names, algebra notations and group/ring/extended... scopes.
    - [#1256](https://github.com/math-comp/math-comp/pull/1256#discussion_r1734785355) : algebraic structures, `choiceType` and function types.
    - [#1256](https://github.com/math-comp/math-comp/pull/1256#issuecomment-2317236762) : may we remove the GRing module in `ssralg.v`.