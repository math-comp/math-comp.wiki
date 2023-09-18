To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

Topics for 2023/09/20:

* followup of previous meeting: should we release on a periodic schedule?

* do we want a 2.1 release (for coq 8.18 and the upcoming platform)?

* Pending PRs:
  - [#1052](https://github.com/math-comp/math-comp/pull/1052) Parse negative number constants in ssralg  
    ready, could be merged?  
    but maybe parsing constants to `intmul` (`%:~R`) rather than `3%:R` and `- (3%:R)` in `ssrint` was a bad idea after all

  - [#1062](https://github.com/math-comp/math-comp/pull/1062) Adding ltn_min  
    + discussion on lemmas already there but not intuitive to find (ex `ltn_min` useless because of `leq_min` or `ltn_leq_trans` useless because of `leq_trans`)

  - [#1070](https://github.com/math-comp/math-comp/pull/1070) Remove "x : p" notation

  - [#1068](https://github.com/math-comp/math-comp/pull/1068) Remove infer HB attribute