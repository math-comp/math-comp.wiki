# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

### 2024-03-20 meeting:

- *Chair*:  Cyril Cohen (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- information for Georges (wanter Coq features)
  + FYI: https://github.com/coq/coq/pull/18705 merged, fixing the excess reversible coercions
  + FYI: https://github.com/coq/coq/pull/18712 merged

- News from the finmap coding sprint:
  + we reached `finset.v` where the interesting stuff is
  + however many parameters are becoming explicit and this is painful
    * see the FIXMEs in `bigop.v` and `fingraph.v`
    * question: when we use `{finpred T}` we are now forced to use `\in`, is this unavoidable?
      (Georges?)

- Pierre and Reynald looked at issue 1170 (https://github.com/math-comp/math-comp/pull/1179)
  but no solution yet

- splitting order.v into subfiles / its own mathcomp-order package?
