# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

**Announcement: [Mathcomp sharing days](https://github.com/math-comp/math-comp/wiki/MathcompSharingDays) on June 26th 2024.**

### 2024-07-10 meeting:

- *Chair*: Cyril (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

* report on the HB sprint
* report on the last mathcomp sharing days
* [PR #1237](https://github.com/math-comp/math-comp/pull/1237) (Move the definitions of archimedean structures from ssrnum.v to archimedean.v) is almost ready.
  * Nix CI is still broken in the overlay for Abel.
  * Since archimedean.v depends on ssrint.v, we can consider changing the archimedean mixin to include the `floor` function instead of the `trunc` function.
* Should `null_fun` and `in_alg` always be qualified with the `GRing` module (should they be removed from `GRing.Theory`)? https://github.com/math-comp/math-comp/pull/1225#discussion_r1650945032 https://github.com/math-comp/math-comp/blob/16b042200e9e32cbd7f4eaf566dae92b8b220ea2/mathcomp/algebra/ssralg.v#L5948-L5949