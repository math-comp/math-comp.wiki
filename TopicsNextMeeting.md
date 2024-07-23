# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

**Announcement: [Mathcomp sharing days](https://github.com/math-comp/math-comp/wiki/MathcompSharingDays) on July 31th 2024.**

### 2024-07-24 meeting:

- *Chair*: Cyril (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- release?
- Issue [#1208](https://github.com/math-comp/math-comp/issues/1208): `FalgType` has been renamed to `falgType` since MathComp 2.0, but there might be a reason that it was capitalized. Should we revert this renaming?
- semi-modules, semi-algebras, semilinear functions ([#1125](https://github.com/math-comp/math-comp/pull/1125)), and forms ([#207](https://github.com/math-comp/math-comp/pull/207))
  + PR #1125 is almost done. However, the author (Kazuhiko) could not find a way to adapt Analysis to PR #1125 since Analysis directly uses `Scale.law` in several places, including `forms.v`.