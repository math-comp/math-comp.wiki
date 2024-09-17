# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

**Announcement: [Mathcomp sharing days](https://github.com/math-comp/math-comp/wiki/MathcompSharingDays) on September 25th 2024.**

### 2024-09-18 meeting:

- *Chair*: Cyril (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- Release?
- (Thomas Lamiaux) disccus the documentation of ssreflect and mathcomp linked to the Platform Docs project
  (sorry for missing it las time, I have confused the date of the meetings with the one of the mathcomp day)
- (Kazuhiko) [PR #1125](https://github.com/math-comp/math-comp/pull/1125) is ready and looking reviewers.
  + This PR makes the compilation of MathComp [4% slower](https://github.com/math-comp/math-comp/pull/1125#issuecomment-2334399015) than before. Notably, `rewrite linearB` and `rewrite linearN` are sometimes very slow (see, e.g., `mxrepresentation.v`, no solution found yet).
  + The addition of new parameters (e.g., ring morphism) to the `Linear` structure seems unnecessary: https://github.com/math-comp/math-comp/pull/1125#discussion_r1752177930

    So I removed them: https://github.com/math-comp/math-comp/pull/1125/commits/c326bc2c54ab959ed4c3f0519b715967643f99bf
- (Kazuhiko) Declaring the join instances for morphism structures in both directions seems super useful and may allow us to remove the duplications of morphism lemmas, e.g., `rmorphD := raddfD`. Should we consider doing it automatically in HB? https://github.com/math-comp/math-comp/pull/1256#discussion_r1763317402 https://github.com/math-comp/math-comp/pull/1125#discussion_r1761203652